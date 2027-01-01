# Deskonect — Windows / Android Alpha 下載

最新版：**Deskonect 0.6.2-alpha.123**（2027-01-02）。

- [Windows x64 網路安裝程式](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.2-preview.123/Deskonect-0.6.2-alpha.123-x64.exe)
- [Android v2 APK](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.2-preview.123/Deskonect-0.6.2-alpha.123.apk)
- [最新共同 Release](https://github.com/rray1003/Deskonect-Updates/releases/latest)
- [完整更新日誌（自 Build 82 起保留每一版）](CHANGELOG.md)

傳檔雙方都需更新。自動接收預設開啟，同帳號已驗證裝置可讀取及新增 Windows「下載」中的檔案。可在 Windows「傳檔」或 Android 設定關閉。詳見[發布報告](docs/ALPHA123_RELEASE_REPORT.md)。 Windows 網路安裝程式會下載同版封裝。

尚未驗收雙機串流、鏡頭與對講、PiP、觸控、跨網成功率、實機升級及正式環境同帳號移除與復原。Windows EXE 與安裝程式未提供 Authenticode 簽章。

**歷史 Build 91 帳戶修復說明：電腦與手機都要升級到 Build 91，開啟並登入同一 Google 帳號。新版使用免費 RTDB，避免原 Firestore 429 阻擋裝置同步；不需要清除 App 資料。**

## 下載與版本保留原則

保留歷史版本與 Android v2 更新相容入口。較早期已下架的版本仍保留歷史標籤。

相容更新器目前會排除 GitHub 的 prerelease；所以 Alpha 的共同 Release 暫時維持 GitHub `prerelease=false`，**不表示產品已為正式穩定版**。請勿單獨刪除目前的 `v0.2.0-android.104` 相容入口。

原始碼：私人儲存庫 `rray1003/Deskonect`；這個公開儲存庫只託管已發布安裝檔與更新日誌。
