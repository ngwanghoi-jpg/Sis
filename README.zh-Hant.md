**English version: [README.md](README.md)**

# Sis

![杏子](xingzi.png)

Sis 是一款以廣東話為中心的本地優先 Android AI 助手。她的形象是**杏子（Xingzi）**。她可以對話、聆聽、發聲、搜尋與繪畫——全部在本機完成。

> **狀態：** 開發中。程式碼即將公開；公開下載將於內部測試完成後提供。目前尚未提供正式安裝包。

![Coming soon](coming-soon.webp)

Sis 免費使用。由於生活壓力及開發成本，作者請求捐款支持——可以經 [GitHub Sponsors](https://github.com/sponsors/ngwanghoi-jpg) 贊助。捐款全屬自願。

## 報告

- [擬識系統報告（繁體中文）](docs/nishi-system-report/nishi-system-report-zh-Hant.md)——內在覆核機制的運作方式：模型訓練成績、規則閘與驗證狀態。附圖表及分數。
- [Nishi system report (English)](docs/nishi-system-report/nishi-system-report-en.md)

## Sis 的功能

- **對話，以廣東話為先。** Sis 能夠以廣東話（繁體中文）理解與回答，並會以提問所使用的語言回覆——廣東話、英文及其他語言皆可。
- **語音。** 與她對話，她會以裝置內的廣東話語音回應，無需使用雲端語音服務。
- **搜尋。** 遇到她不知道的問題，她會進行搜尋——先使用本地搜尋，再連接網絡——並提供資料來源。
- **繪畫。** 她可以在裝置內生成圖像，並將自身的形象置入場景之中。
- **學習——並且十分謹慎。** Sis 設有內在覆核機制，能夠察覺矛盾、重複及過時的記憶，並提出修正建議。所有建議均須經過覆核方可保留。未經使用者同意，她不會將任何內容傳送至外界、刪除內容，或更改使用者的身份設定。
- **做夢。** 閒暇時，Sis 會將當日的片段轉化為簡短的夢境筆記。夢境會另行存放，僅在覆核之後方可成為記憶。

## 硬件

Sis 全部在本機運行，但裝置內的模型對硬件有一定要求：

- **Android：** 8.0 或以上。
- **記憶體：** 8 GB 或以上。生成圖像時至少需要 1.25 GB 可用記憶體。
- **儲存空間：** 模型連應用程式約需 2.5 GB 可用空間（路由模型 325 MB、圖像模型 1.2 GB、語音模型 737 MB）。
- **晶片：** 建議使用配備 Hexagon NPU 的 Snapdragon 8 系列晶片以生成圖像。已在 Xiaomi 11 Ultra（Snapdragon 888）上驗證：每張圖像約需 20 至 45 秒。

## 模型

以下模型全部在本機運行。

- **Gemma 4 E2B**——對話與推理（Google，遵循 Gemma 使用條款）。
- **Gemma 3 1B**——學習循環專用的覆核模型。*訓練已完成（v23+DPO，最終版本）：* 模型現正連同規則閘接入覆核循環，現時覆核循環由主模型執行。
- **Qwen3-0.6B INT4**——將每項請求路由至相應功能（Apache-2.0）。
- **MOSS-TTS-Nano 廣東話微調版**——主語音（Apache-2.0，OpenMOSS）。
- **M5-TTS INT8**——後備語音（Apache-2.0，ASLP-lab）。
- **Stable Diffusion 1.5／Absolute Reality**——圖像生成（CC BY-NC 4.0）。

## 設定

使用 Sis 無需開設帳戶。安裝後，請在設定頁下載模型：

- **主模型（Gemma 4 E2B，約 2.59 GB）：** 需要免費的 Hugging Face token。請先在 Hugging Face 接受 Gemma 使用條款，再於設定頁輸入 token。
- **路由、語音及圖像模型：** 無需 token。
- **網上搜尋（可選）：** Tavily API key 可提升搜尋結果質素。如未輸入，Sis 會使用 DuckDuckGo。
- **進階（可選）：** 如使用者在本機運行 SearXNG（例如在 Termux 內），Sis 會以其作為首選搜尋後端。此項並非必需。

## 私隱

- 所有功能均在本機運行：語言模型、語音及圖像生成。
- 無需開設帳戶，沒有追蹤，沒有廣告。Sis 不會將使用者的對話、語音、照片或記憶上傳至任何地方。
- 只有網上搜尋會連接互聯網，且僅在使用者提出需要搜尋的問題時才會進行。
- 使用者的記憶存放於本機。使用者可以將記憶匯出為單一檔案，亦可隨時刪除。

## 鳴謝

特別鳴謝 **hobpond**，他解答了我們關於語音預設在手機上運行成本的問題，並發表了一份[廣東話語音樣本比較（1.7B／0.6B／Ming）](https://github.com/dandelion-love/qwen3-tts-cantonese-recipe/wiki/Cantonese-samples-1.7B-0.6B-Ming)。這些意見直接影響了 Sis 在手機上的語音表現。

Sis 亦建基於以下各方的工作：

- **words.hk**——用於發音的廣東話詞典數據。詞典內容採用非商業開放數據授權 1.0 版；詞表及發音數據屬於公共領域。
- **LJSpeech**（Linda Johnson）——Sis 語音背後的公共領域語音數據。
- **Local Dream**（[xororz](https://github.com/xororz/local-dream)）——裝置內圖像生成後端（Stable Diffusion 1.5，NPU 運行），採用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 授權。
- **Absolute Reality**——該後端所使用的圖像模型權重，來自 [xororz/sd-qnn](https://huggingface.co/xororz/sd-qnn)，適用同一授權。
- **Qualcomm AI Runtime SDK**——圖像後端所使用的專有 NPU 運行環境。
- **Mesh Avatar Studio**（[Yuki Shindo](https://shinshin86.github.io/mesh-avatar-studio/)）——Sis 頭像所用的 .mavatar 格式及播放運行環境，採用 MIT 授權。
- **〈New Feeling〉（FLASH BEAT，OpenTracks）**——開場動畫的背景音樂。

完整的致謝及授權文字請見 `NOTICE` 檔案。

## 授權

Sis 採用 **GNU Affero 通用公共授權 3.0 版（AGPLv3）**發佈。全文請見 `LICENSE`。使用者可按照該授權的條款自由使用、研究、修改及分享。
