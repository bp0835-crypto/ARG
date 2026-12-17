# ARG｜遺忘的歷史記錄器

單頁式互動 ARG，使用原生 HTML、CSS、JavaScript 製作，無需後端、框架或建置工具。

## 本機遊玩
1. 解壓縮專案。
2. 直接以瀏覽器開啟 `index.html`。
3. 也可以用 VS Code 的 Live Server 或任何靜態 HTTP 伺服器預覽。

## GitHub Pages 部署
1. 建立一個 GitHub repository。
2. 將本專案中的所有檔案上傳至 repository 根目錄。
3. 開啟 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 `Deploy from a branch`。
5. Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
6. 等待部署完成後，使用 GitHub Pages 顯示的網址遊玩。

## 遊戲流程
1. 在任務網閱讀調查目標。
2. 前往科技新聞，閱讀關鍵報導並取得模擬測試字串：`${jndi:audit://probe}`。
3. 前往深淵貿易，點擊頁尾的 `Archive / 舊版查詢`。
4. 在 Legacy-Logger v2.14.1 查詢框輸入測試字串，取得 Token。
5. 回到任務網提交 Token：`ABYSS-2141-AUDIT-OK`。

## 技術與安全說明
- 所有劇情互動均由前端 JavaScript 比對固定字串完成。
- 不會執行 JNDI、Log4Shell payload、外部命令或網路請求。
- 進度使用 `localStorage` 儲存在目前瀏覽器；清除網站資料或更換瀏覽器會使進度重置。
- 此專案為虛構資安解謎遊戲，不是漏洞掃描器或滲透測試工具。
