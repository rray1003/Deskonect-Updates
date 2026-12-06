# Deskonect — Windows / Android Alpha 下載

最新版：**Deskonect 0.4.1-alpha.102**（2026-12-07）。

- [Windows x64 網路安裝程式](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.102/Deskonect-0.4.1-alpha.102-x64.exe)
- [Android v2 APK](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.102/Deskonect-0.4.1-alpha.102.apk)
- [最新共同 Release](https://github.com/rray1003/Deskonect-Updates/releases/latest)
- [完整更新日誌（自 Build 82 起保留每一版）](CHANGELOG.md)

Windows Setup 需要網路下載同版本的程式封裝；Android v2 以相同發行簽章更新，**無法直接覆蓋原 Android v1 App**。此版仍為 Alpha，實機的登入、跨網連線、攝影機及未來版本的完整更新流程未全部驗收。本次 GPU V4、UI、音訊判斷及編碼優化已納入並通過本機／frozen GPU 驗證；真實跨網、五秒／十秒首幀、持續畫質／FPS 及實際安裝／升級仍未驗收。詳情見 [Build 102 發布報告與 SHA-256](docs/ALPHA102_RELEASE_REPORT.md)。

**歷史 Build 91 帳戶修復說明：電腦與手機都要升級到 Build 91，開啟並登入同一 Google 帳號。新版使用免費 RTDB，避免原 Firestore 429 阻擋裝置同步；不需要清除 App 資料。**

## 下載與版本保留原則

此公開庫只保留最新的 Windows／Android 共同 Release，及讓舊 Android v2 更新器繼續工作的必要相容入口。已下架的舊版安裝檔不再提供下載，但舊 tag 仍保留，發布資訊與雜湊已保存在私人來源庫的 [Release 歷史歸檔](https://github.com/rray1003/Deskonect/blob/main/docs/RELEASE_ARCHIVE_PRE_ALPHA82.json)。

相容更新器目前會排除 GitHub 的 prerelease；所以 Alpha 的共同 Release 暫時維持 GitHub `prerelease=false`，**不表示產品已為正式穩定版**。請勿單獨刪除目前的 `v0.2.0-android.102` 相容入口。

原始碼：私人儲存庫 `rray1003/Deskonect`；這個公開儲存庫只託管已發布安裝檔與更新日誌。
