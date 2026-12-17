# 午夜茶水間 Midnight Pantry

[開啟留言板](https://edan-yeh.github.io/midnight-pantry/)

非官方怪談社群。訪客可以閱讀，投稿及留言請先完成信箱驗證。請使用獨立密碼，勿公開個資、工作機密或客戶資訊。

## 維護

- GitHub Pages 從 main 的 docs 發布。Firebase Spark 使用台灣區標準版 Firestore。
- 每頁 20 筆。每次發表批次寫入公開內容、非公開 authors 對照與 cooldown 時間，間隔 15 秒。前台匿名，專案管理員可追溯作者。
- 管理員核對身分後可建立 verified/{UID} 文件，撤銷請刪除文件。既有徽章保留發表時狀態。
- 更新 firestore.rules 後需另在 Firebase 發布。移除文章時應清理留言子集合及關聯 authors 文件。
- 公開程式碼只放 Web 設定，不要提交服務帳號或使用者資料。