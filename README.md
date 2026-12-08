# Deskonect — Windows / Android Alpha 下載

最新版：**Deskonect 0.4.1-alpha.104**（2026-12-08）。

- [Windows x64 網路安裝程式](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.104/Deskonect-0.4.1-alpha.104-x64.exe)
- [Android v2 APK](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.104/Deskonect-0.4.1-alpha.104.apk)
- [最新共同 Release](https://github.com/rray1003/Deskonect-Updates/releases/latest)
- [完整更新日誌（自 Build 82 起保留每一版）](CHANGELOG.md)

Windows Setup 需要網路下載同版封裝；Android v2 沿用原簽章更新，無法覆蓋 Android v1。正式 `cmd /d /c BUILD_ALL_LOCAL.bat --worker`（含 --publish）成功，二進位來源 `db6224a94fba6b2c11862294d77809af55282ade`。正式 pytest：625 passed, 1 warning, 2 subtests passed in 84.44s (0:01:24)；Ruff、pip check、Flutter analyze、108 Flutter tests（2 live opt-in skipped）、Kotlin／Manifest／release lint 通過（0 errors、21 warnings）。frozen CUDA／OpenCL、Intel 強度限制、撤銷授權 CPU 回退、GPU UI 控制項 smoke、H264／VP8 合成影音與真實 RTDB 簽署 signaling 通過。本機 Windows 103→候選104 離線升級與安裝後 smoke 通過，身分檔雜湊保持一致。

使用者於揭露缺口後指示跳過 Android／第二台 Windows 實機驗收，再明確要求建置並發布。Android 首幀／轉圈、Windows 觀看手機正常／相容路徑、PiP、實體遠端操作授權、真實攝影機讀取與 CPU 並行降噪、收音對講、跨網畫質／FPS／延遲、Android／HyperOS 安裝升級及 App 內自動更新仍未驗收。Windows 人工視覺／新版診斷 UI 未完成；computer-use 兩次無法啟用候選視窗，不能將不可靠畫面算作驗收。Windows 安裝包與 EXE 無 Authenticode。 詳見 [Build 104 發布報告與 SHA-256](docs/ALPHA104_RELEASE_REPORT.md)。

**歷史 Build 91 帳戶修復說明：電腦與手機都要升級到 Build 91，開啟並登入同一 Google 帳號。新版使用免費 RTDB，避免原 Firestore 429 阻擋裝置同步；不需要清除 App 資料。**

## 下載與版本保留原則

此公開庫只保留最新的 Windows／Android 共同 Release，及讓舊 Android v2 更新器繼續工作的必要相容入口。已下架的舊版安裝檔不再提供下載，但舊 tag 仍保留，發布資訊與雜湊已保存在私人來源庫的 [Release 歷史歸檔](https://github.com/rray1003/Deskonect/blob/main/docs/RELEASE_ARCHIVE_PRE_ALPHA82.json)。

相容更新器目前會排除 GitHub 的 prerelease；所以 Alpha 的共同 Release 暫時維持 GitHub `prerelease=false`，**不表示產品已為正式穩定版**。請勿單獨刪除目前的 `v0.2.0-android.104` 相容入口。

原始碼：私人儲存庫 `rray1003/Deskonect`；這個公開儲存庫只託管已發布安裝檔與更新日誌。
