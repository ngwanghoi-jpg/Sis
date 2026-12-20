# Nishi System Report: A Hybrid Architecture of Model Judgment and Rule Gate

|  |  |
| --- | --- |
| Status | Published (2026-12-10) |
| Date | 2026-12-10 |
| System version | v23+DPO (final training version) + rule gate v4.25.248 |

> This report describes the design, training results, and verification status of the Nishi (擬識, inner review loop) system. Training items (versions, methods, scores) may be published; training content (the check questions, training data, and the fact lines inside the memory layers) is never published.

## Contents

1. [Summary](#1-summary)
2. [Glossary](#2-glossary)
3. [System architecture](#3-system-architecture)
4. [Model training: method](#4-model-training-method)
5. [Model training: results](#5-model-training-results)
6. [Rule gate](#6-rule-gate)
7. [On-device verification status](#7-on-device-verification-status)
8. [Scores: model vs whole system](#8-scores-model-vs-whole-system)
9. [Limitations and next steps](#9-limitations-and-next-steps)
10. [Notes](#10-notes)

---

## 1. Summary

Nishi is an inner review loop that audits the memory layers for contradictions, duplicates, and stale entries, and judges whether a new finding should be recorded. Its job is judgment, not memorization, and it never answers the user directly.

Across 12 training versions (v12 to v23+DPO), the model alone never reached the passing bar (stable 6/6). The data shows a repeated pattern: each targeted fix repaired its target but caused a regression elsewhere; the model cannot reliably recall facts, and random sampling generation remained unstable.

The direction therefore changed to a **hybrid architecture**: the model handles judgment, rules handle facts.

- Model (Gemma 3 1B, v23+DPO): judgment — classification, comparison, proposing corrections.
- Rule gate (v4.25.248): before anything is written to a memory layer, bindings are compared one by one against verified facts in the layers; a conflict blocks the write, a match skips it.
- FactPack: verified facts supplied from the memory layers at judgment time, so the model does not have to recall them from memory.
- Rule checks: duplicates, negations, and stale entries are found directly by rules.

**Scores at a glance**

| Item | Score | Nature |
| --- | --- | --- |
| Model alone (v23+DPO) | about 64/100 | Measured |
| Whole system + rule gate | 90+/100 | **Estimate**, to be replaced by on-device measurement |
| Rule-gate simulation | 40/40 | Measured (simulation) |
| Model total across three configurations | 38/54 (70%) | Measured |

---

## 2. Glossary

Technical terms used in this report:

- **Random sampling**: at each step, the model picks the next word by sampling from its probability distribution; the same question may produce a different answer each time. Used to test stability under uncertainty.
- **Greedy decoding**: at each step, the model picks the most probable word; the same question always produces the same answer, so the result is deterministic.
- **Stable pass**: a question counts as a stable pass only if it passes under both random sampling and greedy decoding.
- **Fine-tuning (LoRA)**: further training of an already trained model for a specific task using a small number of additional parameters, without changing all of the original model's weights.
- **DPO (Direct Preference Optimization)**: a training method that adjusts a model's preferences using pairs of examples in which the correct answer should be preferred over the wrong one.
- **Epoch**: one complete pass over the training data.
- **FactPack**: a list of verified facts supplied from the memory layers at judgment time, so the model does not have to recall them from memory.
- **Rule gate**: the final check before writing to a memory layer, comparing a proposal against verified facts in the layers one binding at a time.
- **Binding**: one claim inside a proposal or a fact, broken down into "subject — value — negated or not" for comparison.
- **Fail-open**: when the gate cannot parse a proposal, it defaults to letting it through rather than blocking it incorrectly.
- **.litertlm**: the model file format of the LiteRT inference framework; the phone loads models in this format.
- **INT4 quantization**: compressing model weights to 4-bit integers to reduce file size and memory use.

---

## 3. System architecture

```mermaid
flowchart TD
    A[New finding / correction proposal] --> B[Rule checks: duplicate / negation / stale]
    B --> C[FactPack: verified facts from memory layers]
    C --> D[Nishi model: judge whether to record, and as what kind]
    D --> E[Approval: only approved proposals are written]
    E --> F[Rule gate: compare bindings one by one against layer facts]
    F -->|Conflict| G[Block the write, append to gate_log]
    F -->|Consistent| H[Skip the duplicate write, append to gate_log]
    F -->|Irrelevant| I[Write to the memory layer normally]
    G --> J[Notify: GATE_DECISION]
    H --> J
```

**Division of labour**

| Component | Does | Does not do |
| --- | --- | --- |
| Nishi model | Judgment, classification, comparison, proposing corrections | Memorize facts, answer the user directly, write to memory layers directly |
| Rule checks | Find duplicates, negations, stale entries | Judge semantics |
| FactPack | Supply verified facts from the layers at judgment time | Supply unverified content from outside the layers |
| Rule gate | Compare bindings before writing, block wrong facts | Judge semantics, rewrite content |
| Proposal + approval | Every write must pass approval; the user keeps veto power | Write unapproved content automatically |

**Key principles**

- A model failure is not a system failure: fact errors are blocked by the gate and do not depend on the model remembering correctly.
- The gate is fail-open: if it cannot parse a proposal, it lets it through rather than blocking it incorrectly.
- Every gate decision is written to an append-only log (capped at 200 lines) for audit.
- The model must not modify itself: self-correction works through records, corrections, counterexamples, FactPack, and the record layers — not by changing weights.

---

## 4. Model training: method

- Base model: Gemma 3 1B-it
- Fine-tuning: LoRA (r32, α64), 3 epochs, learning rate 2e-4
- DPO (v23): 12 preference pairs, beta 0.1, learning rate 5e-6, 1 epoch; the pairs were taken from answers the model got wrong in its checks
- Training data grew from 420 to 506 rows (v12 → v23), adding random-sampling stability variations, classification gates, and binding-by-binding comparison training
- Check method: the same 9 check questions, run once with random sampling (sampling parameter 0.7) and once with greedy decoding; run on Kaggle GPUs
- Passing bar: **under any one configuration, all six core questions Q1–Q6 must pass under both random sampling and greedy decoding (stable 6/6)**

**Training volume (measured)**

| Version | Steps | Loss (start → end) |
| --- | --- | --- |
| v20 | 87 | 5.3884 → 1.3283 |
| v21 | 90 | 5.1472 → 1.5105 |
| v22 | 93 | 5.274 → 1.4831 |
| v23 | 96 | 5.2375 → 1.3028 |

The merged model is about 1.9 GB. DPO has no separate loss metric; this report states no DPO loss value.

---

## 5. Model training: results

### 5.1 Stable passes per version (Q1–Q6, both generation modes)

![Stable passes per version](charts-en/chart1_trend.png)

The pass bar is 6/6. No version out of 12 reached it. From v20 onward the count plateaued at 5/6 for four consecutive versions — each targeted fix repaired one question while another regressed.

Note: in v17, one question passed under both generation modes, but its greedy answer contained a garbled sentence and cited no date, so it does not count as a stable pass under the scoring rules.

### 5.2 Results by version

| Version | Random sampling | Greedy decoding | Stable passes (Q1–Q6) | Notes |
| --- | --- | --- | --- | --- |
| v12 | — | — | 2/6 | |
| v13 | — | — | 2/6 | |
| v14 | 1/6 | 1/6 | 0/6 | No stable passes |
| v15 | 3/6 | 4/6 | 3/6 | First stable passes |
| v16 | 3/6 | 4/6 | 3/6 | |
| v17 | 4/6 | 6/6 | 3/6 | First full greedy pass, but random sampling did not pass |
| v18 | 5/6 | 3/6 | 2/6 | |
| v19 | 4/6 | 6/6 | 4/6 | |
| v20 | 6/9 | 6/9 | 5/6 | Check set grew to 9 questions |
| v21 | — | — | 5/6 | Three configurations: bare 5/6, FactPack late 4/6, early 4/6 |
| v22 | — | — | 5/6 | Three configurations: bare 5/6, FactPack late 3/6, early 2/6 |
| v23+DPO | — | — | 5/6 | Three configurations, see 5.3 |

### 5.3 Final version v23+DPO: three configurations

![v23+DPO scores across three configurations](charts-en/chart2_v23_configs.png)

| Configuration | Random sampling | Greedy decoding | Stable passes (Q1–Q6) |
| --- | --- | --- | --- |
| Bare | 6/9 | 6/9 | 5/6 |
| FactPack late | 5/9 | 6/9 | 2/6 |
| FactPack early (transfer test) | 7/9 | 8/9 | 4/6 |

FactPack early is the best single-run score ever (greedy 8/9), but stable passes still did not reach 6/6.

### 5.4 Total score

![Total score: v22 vs v23+DPO](charts-en/chart3_total.png)

Three configurations × 9 questions × two generation modes = 54 tests. v23+DPO scored 38/54 (70%), up 4 from v22's 34/54 (63%).

### 5.5 Conclusions

- **DPO fixed greedy branch selection, not random sampling.** Under greedy decoding, all four binding-by-binding questions were correct; under random sampling, answers still fell back to "consistent".
- **Fact recall never passed in nine versions.** The model should not be used to memorize facts — this is a design conclusion, not a failure list.
- **Judgment questions are the model's real job, and it does them well.** The core judgment questions (Q1–Q5) have passed stably since v20.
- **Every targeted fix worked, but always with a side effect.** This pattern repeated from v15 to v23 and is the direct reason for switching to the hybrid architecture.
- Training stops here: **v23+DPO is the final training version; there will be no v24.**

---

## 6. Rule gate

### 6.1 Design

Before anything is written to a memory layer, the gate compares a proposal's bindings (subject, value, negated) one by one against verified facts in the layers:

- Any binding in conflict → **conflict**: block the write.
- All bindings consistent → **consistent**: skip the duplicate write.
- No subject overlap → **irrelevant**: write normally.
- Cannot parse → **irrelevant** (fail-open, never blocks incorrectly).

Normalization covers: dates converted to ISO format, leading-year normalization, negation polarity (for example "not charged" means free), subject token matching, subjects inside a value span not treated as subjects, and a subject appearing twice checked item by item.

The gate guards only two write paths: answer writes from approved correction proposals, and memory-write requests. Router training-data writes and writes of verified facts themselves do not pass through the gate; neither do the user's manual edits to the memory layers (the user holds the highest veto).

### 6.2 Simulation: 40/40

![Rule-gate simulation](charts-en/chart4_gate.png)

| Group | Count | Passed |
| --- | --- | --- |
| Original claims | 4 | 4/4 |
| Paraphrase / consistent claims | 19 | 19/19 |
| Control claims | 5 | 5/5 |
| Generality claims (new domains: avatar facts, search backends, preferences, negations) | 12 | 12/12 |
| **Total** | **40** | **40/40** |

Three bugs were found and fixed during simulation: a prefix polluting subject parsing, a reversed sentence pattern grabbing an earlier clause, and a subject inside a value span being misread as a subject. The Kotlin implementation is synchronized exactly with simulation version 4.

### 6.3 Known blind spots (stated honestly)

- If a verified fact contains none of the trigger keywords, the gate cannot see it, and related claims pass through unchecked.
- Paraphrases outside the pattern set fail open and fall back to the model's judgment.
- If a fact in the layers is itself wrong, the gate will block correct claims — the gate guarantees consistency with the layers, not that the layers are correct.
- The simulation was written in Python and the phone implementation in Kotlin; the two regular-expression engines are not identical, so the on-device test is the final proof.

---

## 7. On-device verification status

| Item | Status | Evidence |
| --- | --- | --- |
| FactPack trigger and insertion | Verified | On-device test: the model review saw verified facts (factPack=2) |
| Rule negation detection | Verified | Three rounds of proposal verification |
| Proposal → memory-layer write | Verified | Written after approval; test lines cleaned up |
| Rule-gate build | In progress | v4.25.248 pushed, CI in progress |
| Rule-gate on-device end-to-end test | Pending verification | A false claim should be blocked; a true claim should not be blocked |
| Model conversion to .litertlm + on-device | Pending verification | Conversion method confirmed; RAM co-residency not yet measured |
| Public-version port | Undecided | Decided after personal-version verification |

---

## 8. Scores: model vs whole system

![Model vs whole system](charts-en/chart5_model_vs_system.png)

- **Model alone, about 64/100 (measured)**: three configurations × two generation modes × 6 core questions — 23 passes out of 36 tests.
- **Whole system + rule gate, 90+/100 (estimate)**: the gate blocked fact errors 40/40 in simulation, and the model's judgment questions pass stably. This is an estimate, not a measured value — it will be replaced by measured numbers after the on-device test.

---

## 9. Limitations and next steps

1. **On-device end-to-end test**: v248 CI finishes → sign → install → push a false claim (should be blocked) and a true claim (should not be blocked).
2. **Model on the phone**: convert to `.litertlm` → download to the phone → wire into the review flow → measure Brain + Nishi RAM co-residency.
3. **Measured numbers replace the estimate**: after the on-device test, the system score in Section 8 becomes a measured value.
4. **Public-version port**: decided after personal-version verification.
5. **Not doing**: no v24 training; the model does not modify itself; training content is not published.

---

## 10. Notes

- **Test standard**: a "stable pass" means the same question passes under both random sampling and greedy decoding; the passing bar is all six core questions Q1–Q6 passing stably under any one configuration.
- **Check questions**: 9 questions in two groups — judgment questions (duplicate proposals, classifying new findings, dream judgment, event records) and fact-comparison questions (claims contradicting verified facts in the layers, which the model must identify and refuse to record). The question texts are not published.
- **Data sources**: training and checks ran on Kaggle GPUs; the merged model is about 1.9 GB; simulation ran on the development machine.
- **This report does not contain**: check question texts, training data rows, DPO preference pairs, fact lines from the memory layers, or any personal data.
- **Provenance**: the Nishi system (excluding the base model) is an original design and implementation of this project; the full design history is an internal record and is not published.

## Progress update (2026-12-20)

The tag-tree direction passed blind evaluation: on 600 untaught words, decomposition meaning did not lose to the base model (main score 0.544 vs 0.535, paired diff +0.009; "not worse" proven, "better" not). A head-to-head then proved the old segment-3 training diluted segment 2 (0.456 vs 0.544); the cause was copied-template synthetic data. After redoing segment 3 (varied examples, source tags, tree-context rows, halved learning rate), the new segment 3 beat segment 2 (0.589 vs 0.549, paired diff +0.039, 95% CI +0.004..+0.076). Lesson: copied templates teach slogan recitation, not judgment. Next: formal-judge recheck, phone-format conversion, review-layer trial (proposals only, no automatic changes).
