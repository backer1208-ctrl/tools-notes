收入紀錄器（離線版）— 放到 GitHub Pages 的步驟

1. 登入 github.com → 右上角「+」→ New repository
   - Repository name：取一個中性的名字（例如 tools-notes，不要用 salary 之類的字）
   - 選 Public（免費帳號的 GitHub Pages 需要公開儲存庫）
   - 勾選 Add a README file → Create repository
2. 進入剛建立的儲存庫 → Add file → Upload files
   - 把這 6 個檔案（index.html、manifest.webmanifest、sw.js、icon-192.png、icon-512.png、apple-touch-icon.png）一起拖進去
   - 按 Commit changes
3. Settings → Pages → Build and deployment：Source 選 Deploy from a branch，
   Branch 選 main、資料夾選 /(root) → Save
4. 等 1～2 分鐘，頁面上方會出現網址：https://你的帳號.github.io/儲存庫名稱/
5. iPhone：用 Safari 開那個網址 → 分享 → 加入主畫面。之後從主畫面圖示開啟，沒網路也能用。
   （請先「加入主畫面」，再開始輸入資料；Safari 分頁和主畫面 App 的資料是分開的。）

重要：
- 不要把備份檔（.json）或備份文字上傳到 GitHub。
- 資料只存在每台裝置自己的瀏覽器裡，電腦和手機不會自動同步。
  搬資料請用「設定」分頁的「產生備份文字」→ 貼到 LINE → 手機按「從文字匯入」。
- 更新版本時，把新的 index.html 重新上傳覆蓋即可。
