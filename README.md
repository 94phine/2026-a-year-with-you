# 2026, A Year With You — 免費留言網站

這是一個手機優先的年末留言網站，包含：
- 6 張你提供的生活照，拍立得相冊排版
- 腓立比書 1:3
- 不限短句或長文的留言表單、署名／匿名
- 私人管理頁面 `admin.html`
- Firestore 安全規則：訪客只能新增留言，不能查看其他人的留言；只有管理員可讀取及刪除

## 費用
網站程式可使用 GitHub Pages 免費託管；留言資料庫使用 Firebase Spark 免費方案。免費額度及服務條款可能調整，請以 Firebase 官方頁面為準。此專案不需要購買網域或付費模板。

## 一次性設定（需要你自己的免費帳號）
1. 到 https://console.firebase.google.com/ 建立 Firebase 專案。
2. 在專案中新增 Web App，複製 Firebase 設定物件。
3. 開啟 `index.html` 和 `admin.html`，將 `firebaseConfig` 裡的 `YOUR_...` 替換成 Firebase 提供的值。
4. Firebase Console → Build → Firestore Database → Create database。
   - 建立資料庫後，進入 Rules，貼上本資料夾的 `firestore.rules`。
5. Firebase Console → Build → Authentication → Get started → Sign-in method，啟用 Email/Password。
6. 在 Authentication → Users 新增你自己的管理員帳號，建立後複製該使用者的 UID。
7. 將 `firestore.rules` 中 `REPLACE_WITH_YOUR_ADMIN_UID` 換成你的 UID，再發布 Rules。
8. 將整個資料夾上傳到 GitHub 的一個 Repository（可設為 Public），進入 Settings → Pages，選擇 Deploy from a branch、`main`、`/ (root)`，儲存。GitHub Pages 會提供免費網址。
9. 公開分享網站首頁網址；管理留言時，開啟同一網址下的 `admin.html`，用第 6 步建立的帳號登入。

## 重要提醒
- Firebase Web App config 不是資料庫密碼；真正的資料保護依靠 Firestore Security Rules。不要把管理員密碼或 UID 當作公開內容。
- 不要把 `admin.html` 的網址當成唯一安全措施；資料讀取權限由 Firestore Rules 控制。
- 公開表單可能遭遇垃圾留言。此版本有基本 honeypot 欄位，但不是完整 CAPTCHA／速率限制系統。若流量增加，建議再加上 App Check 或伺服器端防濫用機制。
- 任何公開留言網站都應避免收集敏感個資。留言資料會保存於你的 Firebase 專案，刪除可在管理頁面逐筆操作。
- Google Fonts 需連線載入；若訪客網路無法連線，會使用裝置預設字體。

## 本機預覽
可直接用瀏覽器開啟 `index.html` 預覽版面；要實際送出留言，必須完成 Firebase 設定並透過網頁伺服器／GitHub Pages 開啟。
