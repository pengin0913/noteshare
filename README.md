# NoteShare — 視覺化協作看板平台（GAS + Google Sheets + Google Drive）

**NoteShare** 是一個零伺服器費用的開源視覺化協作看板平台（類 Padlet 體驗），採用 **分離式單頁靜態前端（GitHub Pages / Cloudflare Pages）** 搭配 **Google Apps Script (GAS) Web App API**、**Google Sheets 資料庫** 與 **Google Drive 雲端儲存空間**，適合教學課堂互動、教師共備工作坊、團隊腦力激盪與專案知識分享。

---

## 核心功能總覽（Phase 1 \~ Phase 5 完整版）

### 1. 帳號認證與個人設定

* **雙軌登入**：支援 **Google 帳戶一鍵登入（Google Identity Services）** 與 **Email + 密碼（SHA-256 + 16-byte Random Salt）** 註冊登入。
* **個人 Profile 管理**：自訂顯示名稱、專屬 `@handle`、個人簡介、頭像連結，以及設定／變更本機登入密碼。
* **免設定 Demo 模式**：未填寫 GAS API 網址時，自動啟用本機 `localStorage` 展示模式，開箱即玩所有介面與互動功能。

### 2. 9 種視覺化排版模式

| 排版模式 | 適用場景 | 核心特色 |
| :--- | :--- | :--- |
| **Wall（瀑布流）** | 課堂即時回饋、作品牆 | 自動依卡片高度緊密排列，支援 3 種卡片寬度 |
| **Columns（分區欄位）** | 課程章節、分組任務、看板管理 | 支援分區新增／改名／排序／刪除，卡片可直接拖曳跨分區 |
| **Grid（整齊網格）** | 作品展示、照片集 | 均等欄寬整齊對齊 |
| **Rows（水平分區列）** | 多組平行成果展示 | 各分區獨立橫向捲動，每列皆可快速發文 |
| **Table（結構表格）** | 資料盤點、作業清點 | 列表呈現附件縮圖、分區、作者、互動數，一鍵跳轉簡報檢視 |
| **Timeline（時間軸）** | 專案歷程、學習日誌 | 依建立時間軸線呈現節點與貼文 |
| **Stream（單欄動態流）** | 深度閱讀、公告討論 | 置中單欄閱讀介面（`max-width: 720px`） |
| **Freeform（自由畫布）** | 心智圖、自由拼貼、小組海報 | 拖曳卡片頂部橫條任意擺放座標，雙擊空白處原地發文 |
| **Map（地圖模式）** | 戶外踏查、校外教學、景點共創 | 整合 OpenStreetMap（Leaflet），點擊地圖釘選座標與定位帶入 |

### 3. 多媒體附件、互動與即時同步

* **Google Drive 分層儲存**：圖片與 PDF 自動歸檔至 `NoteShare_Storage/Users/{owner_id}/{board_id}/`，刪除貼文或雲端檔案時同步移至垃圾桶。
* **前端圖片自動壓縮**：上傳圖片前透過 Canvas 自動縮放至 1920px 以內（品質 0.82），兼顧畫質與 GAS 傳輸速度。
* **PDF 內嵌預覽 & YouTube Lite Embed**：支援 8 MB 以內 PDF 卡片內線上預覽；貼上 YouTube 連結自動轉為點擊播放縮圖卡片，減少頁面負擔。
* **Emoji 表情回應 & 留言 CRUD**：點擊即時樂觀更新（Optimistic UI），支援新增、編輯與刪除留言。
* **即時搜尋 & 12 秒增量同步**：支援標題、內文、圖說、作者與留言即時篩選；背景透過輕量 `boards.checkUpdate` 每 12 秒檢查更新（彈窗或簡報播放時自動暫停）。

### 4. 外觀主題與全螢幕 Slideshow 簡報模式

* **高度自訂外觀**：8 款精選桌布（晨霧灰、暖紙米白、海洋藍、森林綠、夕陽橘紫、軟木塞、極光紫藍、午夜深藍）、淺色／深色卡片模式、3 種字體（現代黑體／書卷明體／等寬筆記）與 3 種卡片寬度。
* **全螢幕簡報模式（`▶ 簡報`）**：
  * **第 1 頁封面**自動生成本看板 **QR Code**，方便課堂／研習現場掃碼加入。
  * 逐則以大字體雙欄展示圖文影音，支援 **6 秒自動播放** 與全螢幕鍵盤快捷鍵（`←` / `→` / `Space` 翻頁、`F` 全螢幕、`P` 自動播放、`ESC` 退出）。

### 5. 分享海報、權限治理與匯出管理

* **完整分享與 QR 海報**：複製分享連結、**釘選 QR Code 至看板頁首**、下載高解析 **QR Code PNG 圖卡**、列印／另存 **A4 QR Code 海報 PDF**。
* **網站嵌入碼（Embed）**：一鍵複製 `<iframe>` 嵌入碼，搭配 `?embed=1` 自動隱藏頂部導覽列，可無縫嵌入部落格、Notion 或學校網站。
* **4 級訪客權限 & 協作者名單**：支援 `Reader`（僅閱讀）、`Commentor`（可留言按讚）、`Writer`（可自由發文）、`Moderator`（協同管理員），並可針對個別 Email 指定角色。
* **安全與治理工具**：支援 **看板密碼鎖**、**私密看板**、**強制登入**、**❄️ 凍結看板（唯讀鎖定）** 與 **🛡️ 貼文審核流（Moderation）**。
* **統計、活動紀錄、複製與匯出**：內建瀏覽人次與 6 項統計、操作活動紀錄、**一鍵複製看板（Remake）**、**整板 PDF 匯出**，以及頂部 **☁️ 個人 Drive 雲端空間管理**。

---

## 專案檔案結構

```text
noteshare/
├── index.html        # 單檔靜態前端 SPA（直接部署至 GitHub Pages / Cloudflare Pages）
├── Code.js           # Google Apps Script 後端完整程式碼（貼入 Apps Script 的 Code.gs）
├── privacy.html      # 繁體中文隱私權政策（Google OAuth 同意畫面用）
├── terms.html        # 繁體中文服務條款（Google OAuth 同意畫面用）
└── README.md         # 本說明文件
```

---

## 快速部署指南（5 步驟上線）

### 步驟 1：建立 Google Apps Script 後端與資料庫

1. 前往 [Google Apps Script](https://www.google.com/search?q=https%3A%2F%2Fscript.google.com%2F) 建立新專案，命名為 `NoteShare Backend`。
2. 將本專案的 `Code.js` 內容**完整覆蓋**貼入編輯器的 `Code.gs`，按 `Ctrl + S` 儲存。
3. 在上方函式下拉選單選擇 **`initDatabase`**，點擊「**執行**」並完成 Google 試算表與雲端硬碟授權。
4. 執行成功後，系統會自動建立 `NoteShare_Database` 試算表（含 9 張標準化工作表）與 `NoteShare_Storage` 雲端資料夾。

> **9 張自動建立的工作表**：`Users`、`Boards`、`Sections`、`Posts`、`Comments`、`Reactions`、`Collaborators`、`ActivityLogs`、`Files`。

### 步驟 2：發布 GAS Web App API

1. 點擊右上角「**部署 → 新增部署作業**」，類型選擇「**網頁應用程式**」。
2. 設定：
   * **執行身分**：`我`
   * **誰可以存取**：`所有人`
3. 點擊「**部署**」，複製產生的 Web App URL（結尾為 `/exec`）。

> **日後更新後端程式碼時**：請點選「**部署 → 管理部署作業 → 編輯（鉛筆圖示）→ 版本選『建立新版本』→ 部署**」，即可沿用原本的 `/exec` 網址，無需重新修改前端設定。

### 步驟 3：部署靜態前端至 GitHub Pages

1. 在 GitHub 建立公開儲存庫（例如 `noteshare`），上傳 `index.html`、`privacy.html`、`terms.html` 與 `README.md`。
2. 前往儲存庫的 **Settings → Pages**，將 Source 設為 `Deploy from a branch`，選擇 `main` 分支的 `/ (root)` 並儲存。
3. 等待約 1～2 分鐘即可透過 `https://<你的帳號>.github.io/<儲存庫名稱>/` 開啟 NoteShare。

### 步驟 4：設定 Google 帳戶登入（免費，選填）

若要啟用 Google 一鍵登入，請至 [Google Cloud Console](https://www.google.com/search?q=https%3A%2F%2Fconsole.cloud.google.com%2F) 完成免費設定（無須綁定信用卡）：

1. 建立專案並進入 **Google Auth Platform → 品牌**，設定應用程式名稱，並於隱私權政策與服務條款欄位填入 GitHub Pages 上的 `privacy.html` 與 `terms.html` 網址。
2. 於 **對象** 頁面將發布狀態設為「**發布應用程式（正式版）**」。
3. 於 **用戶端 → 建立用戶端** 選擇「**網頁應用程式**」，在「**已授權的 JavaScript 來源**」填入你的 GitHub Pages 網域（例如 `https://<你的帳號>.github.io`，**不可含結尾斜線**）。
4. 複製產生的 **用戶端 ID（Client ID）**：
   * 在 GAS 專案「**專案設定 → 指令碼屬性**」新增屬性 `GOOGLE_CLIENT_ID` 並貼上該 ID。
   * 在 NoteShare 前端右上角「**⚙️ API 設定**」一併填入該 Client ID。

### 步驟 5：前端連線設定（可寫死預設值方便師生免設定）

* **方法 A（介面設定）**：開啟 `index.html`，點擊右上角「**⚙️ API 設定**」，貼上步驟 2 的 `/exec` 網址與步驟 4 的 Google Client ID，按「測試 API 連線」確認顯示 `Phase 5` 後儲存。
* **方法 B（寫入預設值，推薦給全校／研習共用）**：開啟 `index.html`，找到 `DEFAULT_CONFIG` 區塊直接填入網址與 Client ID 後推送至 GitHub Pages，所有訪客打開網址即自動連線：

  ```javascript
  const DEFAULT_CONFIG = {
    apiUrl: 'https://script.google.com/macros/s/你的部署ID/exec',
    googleClientId: '你的ClientID.apps.googleusercontent.com'
  };
  ```

---

## 常用網址參數與快捷鍵

### 網址參數

| 參數 | 範例 | 說明 |
| :--- | :--- | :--- |
| `?board=<ID>` | `index.html?board=brd_abc123` | 直接開啟指定看板（公開看板免登入即可進入） |
| `?embed=1` | `index.html?board=brd_abc123&embed=1` | 嵌入模式，自動隱藏頂部全域導覽列 |
| `?api=<URL>` | `index.html?api=https://script.google.com/.../exec` | 臨時覆寫 GAS API 端點網址 |

### Slideshow 簡報模式快捷鍵

* `→` 或 `Space`：下一頁
* `←`：上一頁
* `F`：切換瀏覽器全螢幕
* `P`：開啟／暫停 6 秒自動播放
* `ESC`：結束簡報模式

---

## 常見問題與技術備忘

1. **為什麼前端 `fetch` 使用 `Content-Type: text/plain;charset=utf-8`？** Google Apps Script Web App 不支援瀏覽器的 `OPTIONS` CORS 預檢請求；改用 `text/plain` 發送 JSON 字串可作為標準 Simple Request 直接通過瀏覽器跨域限制。
2. **多人同時發文或按讚會不會造成 Google Sheets 資料覆蓋？** 後端所有寫入操作皆受 `LockService.getScriptLock()` 保護（最長等待 15 秒），確保併發寫入安全。
3. **檔案上傳限制為何？** 前端會自動壓縮圖片至 1920px 以內；PDF 前端上限為 **8 MB**，GAS 後端單檔硬上限為 **10 MB**。
4. **Google 登入帳號之後想改用 Email + 密碼登入可以嗎？** 可以。使用 Google 登入後，點擊右上角個人頭像開啟「**個人 Profile 與密碼設定**」，即可直接為帳號補設本機密碼。