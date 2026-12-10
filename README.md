**繁體中文版：[README.zh-Hant.md](README.zh-Hant.md)**

# Sis

![Xingzi](xingzi.png)

Sis is a local-first AI companion for Android, built around Cantonese. Her avatar is **Xingzi**. She chats, listens, speaks, searches, and draws — entirely on your phone.

> **Status:** in development. The code will be public soon; a public download will be available after internal testing. There is no release APK yet.

![Coming soon](coming-soon.webp)

Sis is free to use. Because of living costs and development costs, the author asks for donations to support it — you can sponsor via [GitHub Sponsors](https://github.com/sponsors/ngwanghoi-jpg). Donations are entirely voluntary.

## Reports

- [Nishi system report (English)](docs/nishi-system-report/nishi-system-report-en.md) — how the inner review loop works: model training results, the rule gate, and verification status. With charts and scores.
- [擬識系統報告（繁體中文）](docs/nishi-system-report/nishi-system-report-zh-Hant.md)

## What Sis does

- **Chat, in Cantonese first.** Sis understands and replies in Cantonese (Traditional Chinese), and answers in the language you ask in — Cantonese, English, and more.
- **Voice.** Speak to her and she will respond, with an on-device Cantonese voice. No cloud speech service is involved.
- **Search.** Ask her something she doesn't know and she searches for it — local search first, then the web — and shows you the source.
- **Draw.** She generates images on the device and can place her own figure into a scene.
- **She learns — carefully.** Sis has an inner review loop that notices contradictions, repeats, and stale memories, and proposes corrections. Proposals are reviewed before anything is kept. Nothing is ever sent out, deleted, or changed about your identity without your consent.
- **She dreams.** When idle, Sis turns the day's fragments into short dream notes of her own. Dreams are kept separately and only become memories after review.

## Hardware

Sis runs entirely on your phone, but the on-device models need a capable device:

- **Android:** 8.0 or later.
- **RAM:** 8 GB or more. Image generation needs at least 1.25 GB free at the time.
- **Storage:** about 2.5 GB free for the models and the app (router model 325 MB, image model 1.2 GB, voice model 737 MB).
- **Chipset:** a Snapdragon 8 series with Hexagon NPU is recommended for image generation. Verified on Xiaomi 11 Ultra (Snapdragon 888): about 20–45 seconds per image.

## Models

The models below all run on the device.

- **Gemma 4 E2B** — conversation and reasoning (Google, under the Gemma Terms of Use).
- **Gemma 3 1B** — the dedicated review model for the learning loop. *Training complete (v23+DPO, final version):* the model is being integrated into the review loop together with a rule gate, so the review loop currently runs on the main model.
- **Qwen3-0.6B INT4** — routes each request to the right capability (Apache-2.0).
- **MOSS-TTS-Nano, Cantonese fine-tune** — the main voice (Apache-2.0, OpenMOSS).
- **M5-TTS INT8** — the backup voice (Apache-2.0, ASLP-lab).
- **Stable Diffusion 1.5 / Absolute Reality** — image generation (CC BY-NC 4.0).

## Setup

No account is needed to use Sis. After installing, download the models from Settings:

- **Main model (Gemma 4 E2B, about 2.59 GB):** needs a free Hugging Face token. Accept the Gemma Terms of Use on Hugging Face first, then enter the token in Settings.
- **Router, voice, and image models:** no token needed.
- **Web search (optional):** a Tavily API key gives better search results. Without one, Sis uses DuckDuckGo.
- **Advanced (optional):** if you run SearXNG locally (for example in Termux), Sis uses it as the first search backend. It is not required.

## Privacy

- Everything runs on your device: the language model, the voice, and image generation.
- No account, no tracking, no ads. Sis does not upload your conversations, voice, photos, or memories anywhere.
- Web search is the only feature that contacts the internet, and only when you ask a question that needs it.
- Your memories live on your phone. You can export them as one file, and delete them at any time.

## Acknowledgements

Special thanks to **hobpond**, who answered our questions about the runtime cost of speech presets on a phone and published a [comparison of Cantonese speech samples (1.7B / 0.6B / Ming)](https://github.com/dandelion-love/qwen3-tts-cantonese-recipe/wiki/Cantonese-samples-1.7B-0.6B-Ming). That advice shaped how Sis speaks on a phone.

Sis also builds on the work of others:

- **words.hk** — the Cantonese dictionary data used for pronunciation. The dictionary content is under the Non-Commercial Open Data License 1.0; the wordlist and pronunciation data are public domain.
- **LJSpeech** (Linda Johnson) — the public-domain voice data behind Sis's voice.
- **Local Dream** ([xororz](https://github.com/xororz/local-dream)) — the on-device image-generation backend (Stable Diffusion 1.5, running on NPU), licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
- **Absolute Reality** — the image model weights run by that backend, from [xororz/sd-qnn](https://huggingface.co/xororz/sd-qnn), under the same licence.
- **Qualcomm AI Runtime SDK** — the proprietary NPU runtime used by the image backend.
- **Mesh Avatar Studio** ([Yuki Shindo](https://shinshin86.github.io/mesh-avatar-studio/)) — the .mavatar format and playback runtime for Sis's avatar, under the MIT Licence.
- **“New Feeling” by FLASH BEAT** (OpenTracks) — the background music of the opening animation.

Full attributions and licence texts are in the `NOTICE` file.

## Licence

Sis is released under the **GNU Affero General Public License v3.0 (AGPLv3)**. See `LICENSE` for the full text. You are free to use, study, modify, and share it under the terms of that licence.
