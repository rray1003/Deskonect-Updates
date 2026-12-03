# Deskonect 0.3.4-alpha.100 發布報告（2026-12-04）

## 發布結果

Windows x64／Android 由本機 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 完整重新建置並發布，退出碼 0。來源 `ed39fed9989ed0bc8d2da4024c37baede7d3a723`；與先前 build-only 來源 `085eed76b75266605b8f8da5c4955bdbb7ea6621` 相比僅增加驗收文件。

使用者在獲知缺少實體裝置及真機驗收未完成後，追加明確指示「發布」，本次依最新指示執行。**公開發布不代表真機驗收通過**，以下限制保留。

- 共同 Release：[v0.3.4-preview.100](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.4-preview.100)，已公開且為 GitHub latest。
- 舊 Android v2 相容入口：[v0.2.0-android.100](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.100)，已公開；保留固定 APK。
- Build 100 由發布器查核全部歷史 Release／Tag 後分配，十進位且不歸零。
- 正式日誌：`local-release-20261204-023238.log`（本機 `%LOCALAPPDATA%/Deskonect/Logs/`）。清單：`dist/build-100-verified.json`。

## 修復項目

裝置列表手動強制刷新、過期心跳狀態辨識、原生前景服務就緒及恢復確認、登入世代／裝置 ID 綁定同步、暫時 Firebase 故障容忍、已簽章邀請的最多兩次喚醒重試與 Windows 喚醒任務清理。既有授權撤銷與工作階段上限保留；本輪發布未另改產品功能原始碼。

## 正式測試與完整性

| 檢查 | 結果 |
|---|---|
| Python 依賴、pip check、追蹤 Python 語法、全專案 Ruff | 通過 |
| pytest | 460 passed、2 subtests passed；1 個 Starlette/httpx 棄用警告 |
| Flutter pub get／analyze | 通過，analyze 無問題 |
| Flutter test | 84 passed；2 項 opt-in live 預設跳過 |
| Kotlin／Manifest／完整 lintRelease | BUILD SUCCESSFUL；0 errors、21 warnings |
| Windows clean PyInstaller／四個 EXE smoke | 通過 |
| Windows 線上 Setup／離線更新 Setup／payload ZIP | 通過 |
| Android release APK／原憑證／Package ID／版本 | 通過 |
| 草稿遠端 SHA-256，公開 digest／大小與本機比對 | 五項相符 |
| 獨立重算本機 SHA-256、ZIP／APK CRC | 通過 |
| 五條公開下載 HTTP HEAD（跟隨重新導向） | 全部 200 |
| 兩個公開 Release／latest | 正確 |

同日 build-only 階段已實際補跑 `tools/verify_realtime_transport.py` 與 `camera_wake_live_test.dart`，兩項通過；後者 SSE 回呼測得 157 ms。正式來源與該來源僅文件不同；未宣稱此次再次執行兩項 live 測試。它們驗證真實 Auth／RTDB 目錄／雙向簽章信令／喚醒與清理，沒有驗證真機媒體。

環境：Windows 11 10.0.26300、Python venv 3.11.18、入口 Python 3.11.9、Flutter 3.35.7／Dart 3.9.2、JDK 17.0.20、Gradle 8.12、Android build-tools 36.1.0-rc1、Inno Setup 6.7.3、PyInstaller 6.22.3。保留原始警告，不隱藏錯誤或降低標準。

## Android 身分

Package ID `app.deskonect.deskonect_android.v2`；versionCode `100`；versionName `0.3.4-alpha.100`。

原憑證 SHA-256：`4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`。主要／相容 APK 完全相同，未換金鑰或套件 ID。

## 下載及 SHA-256

| 產物 | 位元組 | SHA-256 |
|---|---:|---|
| [Deskonect-0.3.4-alpha.100-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.3.4-preview.100/Deskonect-0.3.4-alpha.100-x64.exe) | 2647492 | `0bf8edfa6123ee091da23ecce377973643e712ea0fa3a1527cf84d03ec7a7435` |
| [Deskonect-0.3.4-alpha.100-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.3.4-preview.100/Deskonect-0.3.4-alpha.100-windows-payload.zip) | 144820593 | `2b020d234fbc3fa431561f6cdeafecef64dd4e4dc2c6d018eeadd0dd29d4d91b` |
| [Deskonect-Setup-0.3.4-preview.100-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.3.4-preview.100/Deskonect-Setup-0.3.4-preview.100-x64.exe) | 112928942 | `5329e5bcca2d45465de6cb6a5b337fa6d21f6d72abb08ebc7f76689d6524738d` |
| [Deskonect-0.3.4-alpha.100.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.3.4-preview.100/Deskonect-0.3.4-alpha.100.apk) | 85038053 | `4d3e02c8cadfe9641b00770fd07ba700157a705a7eff4dd40f087ff8e43b4f1d` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.100/Deskonect-Android-preview-v2.apk) | 85038053 | `4d3e02c8cadfe9641b00770fd07ba700157a705a7eff4dd40f087ff8e43b4f1d` |

線上 Setup 安裝時下載並核對同 Build payload；離線 Setup 用於既有 Windows 更新流程。Windows 安裝器未簽 Authenticode。

## 實機驗收紀錄與限制

本輪 `adb devices -l` 無實體裝置，使用者確認無法提供；以下均**未通過驗收**：

- 兩台 Android（含 HyperOS）與 Windows 的 LAN／跨網攝影機、雙向觀看、前背景接聽及 FGS／雲端狀態一致性。
- RTDB 30～90 秒故障時既有串流、恢復、明確撤銷裝置授權後斷線、登入世代／裝置切換、最後觀看者離開時鏡頭／麥克風釋放。
- HyperOS 省電、清理、重開機、權限撤銷、通知與背景恢復；不保證強制停止後無操作恢復。
- PiP、收音、對講、音訊路由、前後鏡、夜視、外觀、MediaProjection／低幀率預覽、操作通知及逐次同意的實機回歸。
- 三位數 Build 100 安裝、保留資料的原地升級、實際 App 自動更新與版本辨識。

來源與單元測試通過不能代替上述驗收。原權限與使用者同意、功能、資料、原 v2 簽章及更新相容入口保留；未新增付費服務。完整實機證據仍須在可用裝置上補齊。
