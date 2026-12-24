# XMind → Markdown 轉換工具（網頁版）

把 `.xmind` 心智圖檔轉成 `.md`（Markdown）文字檔的純前端網頁工具。
**免安裝、免後端、免上傳**：用瀏覽器打開就能用，檔案只在你的瀏覽器內處理，不會傳到任何伺服器。

> 輸出格式與原 Python 工具一致（逐位元組相同），支援新版 XMind（`content.json`）與舊版 XMind 8（`content.xml`）。

---

## 功能特色

- 🖱️ **選檔即轉換**：選取 `.xmind` 檔後，瀏覽器直接下載同名的 `.md` 檔
- 📚 **批次處理**：可一次選取多個檔案
- 🔒 **隱私安全**：全程在瀏覽器本機處理，不上傳、不需網路
- 📦 **單一檔案、零相依**：解壓縮套件 [fflate](https://github.com/101arrowz/fflate) 已內嵌，無外部 CDN 或套件需要安裝
- 🧩 **新舊格式通吃**：同時支援新版 XMind 與 XMind 8；同一檔案兩者並存時優先讀取 `content.json`
- ✅ **與原 Python 工具一致**：已用多個測試檔（多行備忘錄、多工作表、深層節點、舊版格式、中文與空格檔名、損壞檔案）比對，產生的 `.md` 逐位元組相同

---

## 使用方式

1. 用 **Chrome** 或 **Edge** 開啟網頁（本機直接雙擊 `index.html`，或使用部署後的網址）。
2. 按「**選擇 .xmind 檔案**」。
3. 選取一個或多個 `.xmind` 檔。
4. 瀏覽器會直接下載同名的 `.md` 檔（例如：`心智圖.xmind` → `心智圖.md`）。
5. 轉換成功或失敗會顯示在頁面下方的「**轉換結果**」。

小提醒：

- 一次選多個檔案時，Chrome 可能會詢問「允許下載多個檔案」，請按允許。
- 第一次仍需能打開網頁，之後轉換過程不需要網路連線。
- `.xmind` 以外的檔案或損壞的檔案會顯示轉換失敗，不會產生檔案。

---

## 轉換規則

| 項目 | 規則 |
| --- | --- |
| 第 1 層標題 | `# 標題` |
| 第 2 層標題 | `## 標題` |
| 第 3 層以下 | `- 項目`（每深一層縮排 2 個空格） |
| 備忘錄 | 以 `> ` 引用，並依節點層級縮排 |
| 多個工作表 | 以 `---` 分隔 |
| 輸出檔名 | 原檔名改成 `.md` |
| 輸出編碼 | UTF-8（無 BOM），換行為 CRLF（與 Windows 版 Python 工具相同） |
| 格式支援 | 新版 `content.json`、舊版 XMind 8 `content.xml` |

### 範例

輸入 `範例.xmind`（心智圖，其中「函數」節點帶有備忘錄「考前複習錯題」）：

```
學習計畫
├── 國文
│   ├── 閱讀測驗
│   └── 寫作練習
└── 數學
    └── 函數（備忘錄：考前複習錯題）
```

輸出 `範例.md`：

```markdown
# 學習計畫
## 國文
- 閱讀測驗
- 寫作練習
## 數學
- 函數

  > 考前複習錯題
```

- 第 1、2 層是 `#`、`##` 標題，第 3 層以下轉為 `-` 清單項目。
- 備忘錄會依節點層級縮排，置於該節點標題之後。

---

## 部署到 GitHub Pages

只需要做一次，需要一個免費的 GitHub 帳號。

### 方法 A：用網頁上傳（免指令）

1. 登入 GitHub，按右上角「**+**」→「**New repository**」。
2. Repository name 填一個英文名稱，例如 `xmind-to-md`，可見性選 **Public**，按「**Create repository**」。
3. 在 repo 頁面按「**Add file**」→「**Upload files**」，把 `index.html`（以及 `README.md`、`使用說明.txt`）拖進去，按「**Commit changes**」。
4. 回到 repo 頁面 →「**Settings**」→ 左側「**Pages**」。
5. 在「Build and deployment」設定：
   - **Source**：`Deploy from a branch`
   - **Branch**：`main`，資料夾選 `/ (root)`
   - 按「**Save**」
6. 等候約 1–2 分鐘，重新整理 Pages 頁面，上方會出現網址：
   ```
   https://<你的帳號>.github.io/<repo 名稱>/
   ```
   例如：`https://myaccount.github.io/xmind-to-md/`
   把這個網址給學生即可。

### 方法 B：用 Git 指令

在專案資料夾中執行：

```bash
git init
git add .
git commit -m "Add XMind to Markdown web tool"
git branch -M main
git remote add origin https://github.com/<你的帳號>/xmind-to-md.git
git push -u origin main
```

接著同樣到「Settings → Pages」選擇 `main` 分支與 `/ (root)` 資料夾。

> 💡 若你改成把網頁放在 `docs/` 資料夾（路徑為 `docs/index.html`），Pages 的資料夾請改選 `/docs`。

### 更新網頁

修改後重新上傳 `index.html`（或用 `git push`）並 Commit，等約 1 分鐘即生效。

---

## 在本機測試

直接雙擊 `index.html`，用 Chrome / Edge 打開即可轉換，不需要先上傳 GitHub。
若要給學生公開網址，再依上方「部署到 GitHub Pages」操作。

---

## 限制

- 與原 Python 工具相同，只輸出**標題、備忘錄與階層**。圖片、標記、連結、摘要、關聯線、浮動主題不會輸出。
  - 舊版格式中的圖片節點會輸出為 `[Image]`，附件節點會加上 `[Attachment]` 前綴。
- 不是 `.xmind` 或損壞的檔案會顯示轉換失敗，不會產生檔案。
- 建議使用 **Chrome** 或 **Edge**；其他瀏覽器的下載行為可能略有不同。
- GitHub Pages 只能放靜態網頁；若要做登入、上傳收集作業等功能，需要另外架設伺服器。

---

## 專案結構

```
.
├── index.html        # 完整網頁（含內嵌的 fflate 解壓縮套件，無外部相依）
├── 使用說明.txt       # 給老師與學生的文字版操作說明
└── README.md         # 本文件
```

---

## 技術說明

- 純 HTML / CSS / JavaScript，單一 `index.html` 即可運作。
- 以 [fflate](https://github.com/101arrowz/fflate) 0.8.2（MIT License）在瀏覽器端解壓縮 `.xmind`（ZIP）檔。
- 新版格式解析 `content.json`；舊版格式以 `DOMParser` 解析 `content.xml`。
- 轉換核心位於 `index.html` 的 `XMIND CONVERTER START/END` 區塊，並提供 `window.XmindConverter` 介面（`convertXmindBytes`、`toDownloadText`、`toMarkdownFilename`）。

---

## 授權

本專案可自由使用、修改與分享；若要明確標示授權條款，建議上傳 GitHub 時一併加入 `LICENSE` 檔（例如 MIT License）。

內嵌之 fflate 套件為 MIT License（Copyright (c) 2023 Arjun Barrett），完整版權聲明見 `index.html` 中的註解。
