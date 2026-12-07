# Deskonect 0.4.1-alpha.103 發布報告（2026-12-08）

## 發布結果

正式本機入口 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 退出碼 0。二進位來源 `671ffea2b2e2810007ffdcd16b7c30d2d545787b`；原交付 `a43867f8af28461d4c89693d2e64235cd789fd1d`，原 main `287b6e17cae0a63d5ccb3b63f7af614228b6649a`。使用者後續明確授權修復 signaling 驗證工具，新增提交僅修改 tools/verify_realtime_transport.py；使用者在得知實機缺口後再次要求完成建置發布。已快轉整合，未 force push。

- [共同 Release v0.4.1-preview.103](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.4.1-preview.103)：公開、latest。
- [Android 相容 v0.2.0-android.103](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.103)：公開，固定 APK 與主要 APK 相同。
- 發布器核對全部歷史版本後分配 103；沒有覆寫舊版本，全部原 tag 保留。
- 正式日誌 local-release-20261208-014352.log；本機 dist/build-103-verified.json、dist/build-103-public-verification.json。後續文件提交不是二進位來源。

## 發布內容與驗證

**新增**
- 無獨立新功能。

**優化**
- Windows H.264 攝影機發送依真實影格尺寸及接收端回饋限制碼率上限：360p/480p 3、720p 6、1080p 8、1440p 10、2160p 12 Mbps；普通及增強影像皆適用。不是最低碼率或實際吞吐承諾；保留原 VP8、音訊及低速回退。
- Windows 觀看影像改 bicubic 縮放，保留填滿／完整畫面幾何，需實測縮放負荷。

**除錯**
- RTDB 明確 token 拒絕時同帳號有界更新並重試一次；模糊／規則拒絕不盲目重試；不重建取消或過期邀請，不覆寫既有回覆。
- Windows ICE 預設恢復 BALANCED，MAX_BUNDLE 保留顯式選用；先建立 video transport 再 SCTP，初始化失敗關閉 peer；有界喚醒重試及去識別化連線狀態。
- 整合 PR #7/#8 原始碼差異，處理共用 viewer 檔案，更新舊 ICE 及原本僅限手機的喚醒來源測試，新增帳號一致性、拒絕重試上限及回覆冪等回歸測試。

- 真實 signaling 驗證工具改用獨立臨時主機及裝置 ID，避免與已安裝主機的邀請收件匣互相干擾；結束清除臨時紀錄，不改產品執行邏輯。


- 正式本機入口 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 退出碼 0，包含 --publish，未使用 Actions 建置。來源 `671ffea2b2e2810007ffdcd16b7c30d2d545787b`。
- 正式重跑 Python 613 passed、1 skipped、2 subtests passed（57.46 秒）；同 SHA 預建置 614 passed、2 subtests passed。保留 1 則 Starlette 棄用警告，不將跳過項目算通過。
- 全追蹤 Python 語法、Ruff、pip check、Flutter analyze 通過；Flutter 107 passed、2 live opt-in skipped。Kotlin／Manifest／release lint 通過（0 errors、21 warnings）。
- H264／VP8 真實合成 1280×720 loopback 各收 12 video＋12 audio；H264 REMB 2／5／5 Mbps 通過。真實 Python／Dart RTDB 雙向簽署 offer／answer、重複回覆拒絕及清理連續兩次通過；不是實體裝置媒體驗收。
- 正式 frozen EXE 的 RTX 4060 六種與 Intel UHD 三種選擇，各 24 張 720p 合成影格實際 CUDA／OpenCL 運算通過；Intel Balanced 拒絕、授權撤銷後 CPU 回退與 GPU UI 控制項通過。未更動使用者授權。
- 五個公開資產 SHA-256／大小與本機相符，獨立重算雜湊及 ZIP／APK CRC 通過；五條下載 HEAD 200。共同 Release 為 latest，固定相容 APK 與主要 APK 位元相同，全部舊 tag 保留。
- Android 原 v2 簽章／Package ID、Windows AppId、大小門檻及更新入口保留。Windows payload 244734280 bytes，低於原 250000000 bytes 上限；APK 85251021 bytes。
- 使用者於揭露限制後明確同意發布；兩台受影響 PC 雙向、手機到 Windows、真實首幀、畫質 A/B、FPS／延遲、長時間跨網、實體 Android／HyperOS、安裝／升級與 App 內更新仍未驗收。Windows 無 Authenticode。不宣稱 4K／144 FPS 或完整產品驗收通過。

## Signaling 驗證修復

原工具用已安裝 Windows 主機 ID 註冊並建立合成邀請；本機 Deskonect 及 DeskonectAgent 正在執行，測試失敗於 Flutter pending offer 查找（Bad state: No element，realtime_transport_live_test.dart:46）。沒有直接收集是哪個程序消耗邀請的追蹤，因此不聲稱已直接證明背景 agent 是唯一根因。改為完全臨時主機／觀看者後，真實 Auth 還原、裝置登錄、雙向簽章／回覆與清理連續兩次通過，Firestore data calls=0。移除對已安裝主機資料的重新登錄，不修改執行中的產品連線程式。失敗及成功日誌保存在本機 Deskonect Logs。

## 身分、環境與限制

Android package `app.deskonect.deskonect_android.v2`，versionName `0.4.1-alpha.103`、versionCode `103`；APK v2 簽章驗證通過，原憑證 SHA-256 `4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`。Windows AppId `{C7860AAD-5D19-4333-B41C-8AD7BBA566A1}` 保留。Windows 安裝包無 Authenticode。

既有 Python 3.11（入口 3.11.9、venv 3.11.18）、Flutter 3.35.7／Dart 3.9.2、JDK 17.0.20、Android build-tools 36.1.0-rc1、PyInstaller 6.22.3、Inno Setup 6.7.3。未新增付費服務；預設 STUN，無 TURN 憑證服務時不保證跨 NAT 成功。保留 CUDA_PATH／可選 CUDA 函式庫與 Inno RunOnceId 等原建置警告；實際 frozen GPU 檢查通過不代表所有可選函式庫可用。

保留 Build 102 GPU V4、GPU opt-in、Intel Conservative 限制、原有 UI、安全授權及更新機制；未整合 PR #3/#5 或獨立 GPU experiments。實機未驗收項目明列上方，不將單元測試、雲端 signaling 或合成 GPU／編解碼測試當作實機驗收。

## 下載與 SHA-256

| 產物 | bytes | SHA-256 |
|---|---:|---|
| [Deskonect-0.4.1-alpha.103-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.103/Deskonect-0.4.1-alpha.103-windows-payload.zip) | 244734280 | `32ae09e4a6d2109d60bea0ddfcf951455dc8c7b4d86d399799788f3be859dfd7` |
| [Deskonect-0.4.1-alpha.103-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.103/Deskonect-0.4.1-alpha.103-x64.exe) | 2647476 | `72c7980fb35758c0307ad051a3bd5e7a5e63c7b780643b1c89d12aadde865f9c` |
| [Deskonect-0.4.1-alpha.103.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.103/Deskonect-0.4.1-alpha.103.apk) | 85251021 | `7830f837a9b6d20386a876c2b449eb775067a809b70ec941467d819b900083c0` |
| [Deskonect-Setup-0.4.1-preview.103-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.103/Deskonect-Setup-0.4.1-preview.103-x64.exe) | 176143004 | `5579b94d904df9d76fbb2a386179c12773450785bd4515e8149cab39d3b51236` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.103/Deskonect-Android-preview-v2.apk) | 85251021 | `7830f837a9b6d20386a876c2b449eb775067a809b70ec941467d819b900083c0` |
