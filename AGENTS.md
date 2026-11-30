# MeshiLens 代理指引

MeshiLens 在 Google Maps 的日本餐廳頁顯示 Tabelog 日本語版評分與 Michelin Guide 日本入選資訊。使用、安裝、部署與測試指令見 [README](README.md)。

## 依變更範圍讀取

| 變更 | 入口 |
| --- | --- |
| 瀏覽器擴充功能 | [Manifest V3](extension/manifest.json)、[content.js](extension/content.js)、[background.js](extension/background.js)、[popup.js](extension/popup.js) |
| Android 浮動卡片或分享 | [AndroidManifest.xml](android/app/src/main/AndroidManifest.xml)、[Kotlin 原始碼](android/app/src/main/java/com/meshilens/android) |
| 選店側欄或手機分享 | [planner.js](extension/planner.js)、[planner_store.js](extension/planner_store.js)、[planner_ui.js](extension/planner_ui.js)、[planner_share.js](extension/planner_share.js)、[手機分享頁](public/landing/share.html) |
| 本機或 Vercel API | [server.py](src/meshi_lens/server.py)、[api/index.py](api/index.py)、共用的 [http_api.py](src/meshi_lens/http_api.py) 與 [service.py](src/meshi_lens/service.py) |
| Tabelog 探索、解析或評分 | [provider.py](src/meshi_lens/provider.py)、[tabelog_discovery.py](src/meshi_lens/tabelog_discovery.py)、[tabelog_parse.py](src/meshi_lens/tabelog_parse.py)、[fetch.py](src/meshi_lens/fetch.py)、[matching.py](src/meshi_lens/matching.py) |
| Michelin 配對或快照 | [michelin.py](src/meshi_lens/michelin.py)、[update_michelin.py](scripts/update_michelin.py) |
| AI 功能 | [advice.py](src/meshi_lens/advice.py)、[similar_ai.py](src/meshi_lens/similar_ai.py)、[review_insights.py](src/meshi_lens/review_insights.py) |

## 實作與交付

- UI 文案與 README 使用繁體中文，程式識別子用英文。擴充功能 UI 同步更新 `extension/content.css` 或對應 popup 樣式。兩個平台維持暖色卡片與赤紅預設，避免紫系或暗黑預設。Android 配色見 `android/app/src/main/res/values/colors.xml`。
- 擴充功能的可測邏輯放入 `extension/*.js` 模組，掛在 `globalThis.MeshiLens*` 並用 `node --test` 覆蓋，避免封在 `content.js` 的閉包。Android 的可測邏輯放入不依賴 `android.*` 的 Kotlin 類別（例如 `MapsPlaceReader`、`PlaceTracker`、`CardText`），以 `./gradlew testDebugUnitTest` 覆蓋。
- 依 [CI 流程](.github/workflows/ci.yml) 驗證受影響的平台。單元測試使用本機測試資料，請維持離線可執行。
- 影響功能行為、安全、向下相容性、UX 或依賴的實作變更，同一回合升 patch 版號。同步 `extension/manifest.json`、`pyproject.toml`、`src/meshi_lens/__init__.py`、`uv.lock` 的 `meshilens` 套件版本，以及 `android/app/build.gradle.kts` 的 `versionName` 與 `versionCode`。更新依賴版號字串的測試，執行 [版本一致性測試](tests/test_version.py)。把變更寫進 [CHANGELOG](CHANGELOG.md) 的新版號，保留空白的 `Unreleased`。
- 只有使用者要求時才 commit、push 或開 PR。

## 資料存取與配對

- **Google Maps**。用店名（含當地語言名稱）、電話、地址、店家座標與官網配對。餐飲類別、菜單、價格與內用標示只用於辨識餐廳。網址含多組 `!3d...!4d...` 時取最後一組店家座標。Android 無障礙服務只監聽 Google 地圖 App，只讀店家識別欄位及類別，前景視窗檢查僅用於隱藏卡片。兩個平台皆禁止讀取 Maps 星等或評論。
- **Tabelog 請求**。後端一律經 `ThrottledFetcher.fetch()`，沿用每主機 0.8 秒節流、逾時、狀態碼處理和 `/match` 的 25 秒總時限。gurume 只解析 HTML，私有解析器集中在 `tabelog_parse.py`。保持低頻、不大量爬取 Tabelog 或 Michelin，也不撰寫 exploit。資料使用限制見 [README 的隱私與限制](README.md#隱私與限制)。
- **Tabelog 探索**。優先用 Maps 提供的正式 Tabelog 連結。其他候選由自動完成、Tabelog 搜尋及公開搜尋索引備援取得，必要時從地圖頁補座標。提前確認店家身分一律由 `tabelog_discovery.settles_identity` 判斷，沿用 `score_candidate` 的高信心門檻並排除「移轉前」頁面。到達總時限就使用已取得的候選。自動完成停用時沿用一小時的跳過機制。門檻、地址正規化與重複店家取捨見 `matching.py`。以 Tabelog 明確提供的新店連結處理搬遷。
- **Michelin**。初查與 `/match` 並行，初查未命中且 Tabelog 已選定店家時，可用 Tabelog 識別再補配一次。優先使用後端 SSR 快照與已補齊的電話、官網。只有跨語言比對需要且快照缺少詳情時，才低頻補查鄰近詳情頁並快取一天。瀏覽器只呼叫設定的 MeshiLens API。店家時間線限已取得的歷年百名店紀錄與目前 Michelin 狀態。
- **搜尋清單**。只從畫面可見的卡片讀取名稱、地址與連結以批次查 Michelin 快照。只有使用者按下某一店的「加入這一餐」才執行該店的單筆配對。
- **相似店家**。以已配對 Tabelog 店家專屬的附近頁為範圍。最多讀取 3 個已知料理分類頁，每頁處理前 20 筆，合併去重後最多留 30 家候選。料理未知時最多讀取泛附近頁與一個對應分類頁，缺地點欄位時只接受同一精確區域。只在使用者點擊推薦卡時讀取該店地圖地址並快取。禁止翻頁、抓推薦店詳情或評論、擴大重試或改用外部搜尋。料理標籤使用 [繁中對照表](src/meshi_lens/data/tabelog-genres-zh-hant.json)，未知標籤保留原文。
- **人氣標籤**。已完成精確配對後才查同區三張公開排行頁，每張只解析前 20 個店家 URL。以精確 Tabelog URL 比對，顯示 TOP 5／10／20 與排行頁連結。以區域快取約 24 小時，不讀或推算原始預訂／瀏覽數，也不翻頁或對 Maps 清單批量查詢。

## 選店與分享

- 以同一餐的店家為比較單位，每餐最多 5 家。行程、餐次與候選店只寫入 `chrome.storage.local`。
- 三種選店意圖一律以既有結構化欄位排序。缺少資料標示未知，日期或餐期只用來提醒確認營業時間。
- 手機分享只輸出各餐首選、備案與 Maps 連結。資料放在網址片段，QR Code 由瀏覽器本機產生。分享流程不寫入後端。

## AI 資料邊界

- **用餐建議**（`/advice`）只接受結構化 `facts` 或相容的 place／candidate。禁止傳入評論原文或 Maps DOM。與公開評論實驗摘要維持獨立。
- **相似店家排序**（`/similar`）可用一次 Groq 請求為最多 30 家結構化候選排序。只接受既有候選 ID，驗證後最多顯示 6 家。未設定、逾時或驗證失敗時使用規則排序。
- **公開評論實驗摘要**（`POST /review-insights`）只在使用者主動點擊後觸發。擴充功能傳已配對的 Tabelog URL 與店名，後端依既有節流讀一頁公開評論（最多約 20 則，保留總字數上限）。移除作者、照片與連結後在記憶體暫存文字，送 Groq 產生主題摘要後丟棄。快取只保存摘要約 7 天，日誌只記匿名化指標。禁止自動抓取、清單批量處理、擴充功能直接讀 Tabelog、使用 `gurume` 的 `fetch_reviews=True`、把評論寫入 `/advice` 或顯示原文、逐字引言、作者或頭像。
