# iPhone 個人訓練排程 PWA

此資料夾是可部署的網站，不是直接點開就能安裝的 iOS App。

## GitHub Pages 部署
1. 登入 GitHub，新建一個 Repository，例如 `training-calendar`。注意：GitHub Pages 免費公開網站會公開程式碼及網站檔案，**不要把敏感任務資訊寫入原始碼或上傳 JSON 備份**。
2. 將這個資料夾中的 `index.html`、`manifest.webmanifest`、`sw.js`、`icon-192.png`、`icon-512.png` 上傳到儲存庫根目錄（不要只上傳 ZIP）。
3. 進入 Settings → Pages → Build and deployment，Source 選 Deploy from a branch；Branch 選 main，資料夾選 /(root)，按 Save。
4. 等待部署完成後，開啟 GitHub Pages 提供的 HTTPS 網址（通常為 https://你的帳號.github.io/training-calendar/）。
5. iPhone Safari 開啟網址 → 分享 → 加入主畫面 → 新增。先在有網路時開啟一次，讓離線快取建立。

## 資料及備份
- 新安裝的 PWA 會使用手機自己的本機儲存空間，不保證自動取得舊版「檔案」App 或其他網址的資料。
- 如果舊版有資料：先在舊版按「備份 JSON」，在新版按「匯入備份」。
- 請定期備份；清除 Safari 網站資料、移除 App 或系統清理儲存空間可能使資料遺失。
- GitHub Pages 上的程式碼可公開存取，但你在 App 內新增的資料不會自動上傳至 GitHub；請勿把備份檔提交到 Repository。

## 功能
2026/12～2027/4 完整月曆、八位人員或三組整組排課、M/W 1～10、WST/加強 W、所有日期可編輯、違規警告可繼續儲存、成功提示、JSON 匯出匯入、離線使用。
