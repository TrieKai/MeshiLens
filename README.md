<p align="center">
  <img src="extension/icons/icon-128.png" alt="" width="88" height="88">
</p>

<h1 align="center">MeshiLens</h1>

<p align="center"><strong>在 Google Maps 查看 Tabelog 日本語版評分、百名店與 Michelin Guide 日本入選資訊。</strong></p>

<p align="center">
  比較同一餐的候選店，選好首選與備案後分享給同行者。
</p>

<p align="center">
  <a href="#快速開始">快速開始</a> ·
  <a href="#這一餐吃哪家">這一餐吃哪家</a> ·
  <a href="#android-原型">Android 原型</a> ·
  <a href="#隱私與限制">隱私與限制</a> ·
  <a href="CHANGELOG.md">更新紀錄</a>
</p>

## 你可以用它做什麼

| 你想做的事 | 在 Google Maps 裡怎麼看 |
| --- | --- |
| **看看這家店值不值得去** | 店家卡顯示 Tabelog 評分、評論數、午晚餐價位、最近車站、營業資訊、付款方式與訂位連結。 |
| **查百名店與 Michelin** | 店家時間線整理歷年入選百名店的紀錄與目前 Michelin 狀態，包含一至三星、必比登及指南入選。搜尋清單也會顯示已配對的 Michelin 徽章。 |
| **找附近的同類餐廳** | 從店家卡瀏覽相似店家，依推薦度、Tabelog 評分或評論數排序。部分店家會顯示同區的預訂或瀏覽人氣標籤。 |
| **和同行者決定這一餐** | 將候選店加到側欄一起比較，選好首選與備案，再分享連結或讓同行者掃描 QR Code。 |

## 快速開始

需要 **Chrome／Edge 116 以上**。擴充功能預設使用 MeshiLens 雲端服務，直接載入即可開始。

1. 在 GitHub 點 **Code → Download ZIP** 下載並解壓縮，或使用 `git clone https://github.com/TrieKai/MeshiLens.git`。
2. 在 Chrome 開啟 `chrome://extensions`（Edge 為 `edge://extensions`），打開「開發人員模式」，載入專案內的 `extension/` 資料夾。
3. 點工具列的 MeshiLens 圖示，確認顯示「MeshiLens 服務運作中」。接著開啟 Google Maps 的日本餐廳頁，店家資訊旁會自動出現 MeshiLens 卡片。安裝前已開啟的 Maps 分頁可以重新載入一次。

工具列選單也能切換主題色、暫停查詢，或開啟「這一餐吃哪家」側欄。卡片出現「待確認」時，可以用地址核對候選店，並手動切換配對。

<details>
<summary>改用本機 Python 服務</summary>

需要 Python 3.12 以上及 [uv](https://docs.astral.sh/uv/)。在專案根目錄安裝相依套件並啟動服務。

```bash
uv sync
uv run meshilens-server
```

接著在擴充功能設定中將服務網址改為 `http://127.0.0.1:18765`，儲存並確認服務狀態。使用期間請保持伺服器執行。

</details>

## 這一餐吃哪家

1. **建立行程。** 從工具列開啟「這一餐吃哪家」，新增行程後會自動建立第一餐。你可以在餐次設定把它改名為「銀座週六晚餐」。
2. **加入同一餐的候選。** 在 Maps 搜尋清單或店家卡按「加入這一餐」。每餐最多比較 5 家。
3. **按你的優先順序比較。** 選擇「最值得專程去」、「附近快速吃」或「控制預算」，對照評分、價位、獎項與到集合點的直線距離。排序可離線使用已取得的資料，缺少的欄位會標示為未知，指定用餐日期或餐期時會提醒你確認營業時間。
4. **選定首選與備案。** 產生分享連結或 QR Code。同行者在手機上可以直接查看各餐選定的店家與 Maps 連結。

行程和比較條件保存在原本的瀏覽器。分享頁會列出各餐已選的首選、備案與 Maps 連結，任何持有完整網址的人都能查看分享內容。

## Android 原型

支援 **Android 8.0 以上**，搭配 Google 地圖 App 查看 Tabelog 評分、百名店與 Michelin。選店側欄和 AI 功能目前提供於瀏覽器擴充功能。

| 使用方式 | 在 Google 地圖裡怎麼操作 |
| --- | --- |
| **浮動卡片** | 在 Android 設定中啟用「MeshiLens 浮動卡片」無障礙服務，再開啟日本餐廳的頁面，捲到「關於」讓 App 讀到電話或地址。點小膠囊可展開卡片，離開 Google 地圖時會自動隱藏。 |
| **分享模式** | 點「分享」並選擇 MeshiLens。此模式可直接使用，無需啟用無障礙服務。分享資訊較少，若顯示「待確認」，請比對候選店家的地址。 |

<details>
<summary>建置並安裝 APK</summary>

準備 JDK 17 以上與 Android SDK Platform 36。在環境變數 `ANDROID_HOME` 或 `android/local.properties` 的 `sdk.dir` 指定 SDK 路徑。

```bash
cd android
./gradlew testDebugUnitTest assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Android 13 以上若以瀏覽器或檔案管理員安裝 APK，可能需要在應用程式資訊頁右上角選單允許「受限制的設定」，才能啟用浮動卡片。若 Android 進階保護限制無障礙服務，仍可使用分享模式。

</details>

## 隱私與限制

- **Google Maps 資料。** 擴充功能只向設定的 MeshiLens API 傳送用於配對的店家資料。搜尋清單可查詢 Michelin 快照，只有你點選某家店的「加入這一餐」才會對該店查詢 Tabelog。擴充功能與 Android App 均不讀取 Maps 星等或評論。
- **分享資料。** 行程留在瀏覽器本機，QR Code 也由瀏覽器產生。分享內容位於網址的 `#` 片段，伺服器不會收到這段內容。
- **AI 用餐建議。** 服務啟用 Groq 後，只會送出評分、評論數、價位與訂位等結構化店家資料來產生用餐建議。
- **公開評論實驗摘要。** 只有你點「分析公開評論」時，後端才低頻讀取該店一頁公開 Tabelog 評論，最多約 20 則。整理後的文字會暫存於記憶體並送往 Groq 產生主題摘要，隨即丟棄，只快取摘要約 7 天。畫面不顯示作者、頭像或逐字引言。
- **Android 無障礙服務。** 只監聽 Google 地圖 App，讀取店家面板的名稱、類別、地址、電話和官網。離開地圖時只辨識前景 App 以隱藏卡片。
- **資料新鮮度。** Michelin 以快照為主，Tabelog 網頁也可能暫時無法查詢。訂位前請從卡片開啟店家原始頁面，確認最新的營業時間與預約資訊。
- **來源與使用。** MeshiLens 與 Google、Tabelog 和 Michelin 無隸屬關係，商標及資料屬各權利人。請維持低頻使用，遵守 Tabelog 的使用條款與 robots 政策。Michelin 功能限個人及非商業用途。

## 維護與部署

<details>
<summary>Vercel 後端、選用功能與快取</summary>

- **部署。** 專案以 [Vercel 設定](vercel.json) 在東京（`hnd1`）執行單一 Python Function。可透過 `GET /api/health` 檢查服務。預設客戶端使用 `https://meshilens.vercel.app/api`。擴充功能允許預設雲端網址或本機 HTTP，Android 原型固定使用預設雲端網址。
- **來源限制。** `MESHI_ALLOWED_ORIGIN` 可限制單一來源，例如 `chrome-extension://<extension-id>`。啟用後會拒絕未帶該來源的 Android 請求。公開部署可另外在入口層設置身分驗證與限流。
- **AI。** 在伺服器設定 `GROQ_API_KEY` 可啟用用餐建議、相似店家語意排序及公開評論實驗摘要。金鑰留在伺服器端。可用 `GROQ_MODEL` 覆寫模型，或用 `GROQ_SIMILAR_MODEL` 單獨覆寫排序模型。金鑰未設定或排序失敗時，相似店家仍可使用規則排序。
- **快取。** 預設使用記憶體加本機暫存檔，可用 `MESHI_CACHE_DIR` 調整目錄。Vercel 可連結同區（`ap-northeast-1`）的 Upstash Redis。使用一般 Redis URL 時，先執行 `uv sync --extra redis`。環境變數見 [設定範例](.env.example)。

</details>

<details>
<summary>更新 Michelin 日本快照</summary>

```bash
uv run python scripts/update_michelin.py
```

預設更新日本全地區的清單，核對官方筆數並保留已補齊的電話與官網。使用 `--include-details` 可補查缺少的詳情，加上 `--refresh-details` 可重新讀取已有詳情。

</details>

<details>
<summary>執行測試</summary>

先在專案根目錄執行 `uv sync`。單元測試使用本機測試資料，不需連線至 Tabelog 或 Michelin。

```bash
PYTHONPATH=src uv run python -m unittest discover -s tests -v
node --check extension/background.js
node --check extension/content.js
node --check extension/popup.js
node --test tests/test_*.js
(cd android && ./gradlew testDebugUnitTest assembleDebug)
```

也可以查看 [GitHub Actions 流程](.github/workflows/ci.yml)。

</details>

[產品介紹頁原始檔](public/landing/index.html) ·
[AI 協作指引](AGENTS.md) ·
[第三方授權聲明](THIRD_PARTY_NOTICES.md)
