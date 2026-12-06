# Deskonect 0.4.0-alpha.101 發布報告（2026-12-07）

## 來源與範圍

指定交付來源：488d659704d8703ae1f88a88ba85344a45dff84b。
Build 100 實際發布來源：ed39fed9989ed0bc8d2da4024c37baede7d3a723；以本庫既有發布報告及建置清單記錄為準，並已確認公開 v0.3.4-preview.100 存在。
兩者差異 102 commits、139 files，產品／測試／文件 48 files，獨立實驗 91 files。

- 連線：簽名 SDP ICE 快速路徑、relay 意圖、MAX_BUNDLE 與舊邀請回退；授權後並行 capture/SDP、renderer/TURN、DPAPI/ICE；單輪新鮮目錄重用且逐一驗簽；短暫快速回覆輪詢與非阻塞定期清理。
- 夜視：mono/green luma、全彩來源細節、float guided/realtime 候選、數值等價 CPU/OpenCL 校準、品質與速度守門、場景重驗與背景稽核及失敗回退。
- 編碼：未新增 codec；既有解析度／FPS 目標保留。Android 向 Windows 切畫質改發新簽名邀請，區分要求與實收尺寸。編碼端實際效能未驗收。
- UI：Windows 動畫至 Tk 首幀真正顯示；Android WebRTC 首幀／JPEG 繪製後結束進度，顯示 ICE、信令、首幀耗時與十秒提醒；renderer 部分初始化失敗保護。
- GPU V3/V4：僅獨立實驗，不整合產品。本次修復實驗目錄 Ruff 匯入、相鄰配對與閉包綁定；硬體量測／選用監控的廣泛錯誤邊界保留並註明理由，避免遺失錯誤證據；無 GPU 驗收通過聲明。

## 發布前實際檢查

- Python 3.11 BuildTools venv，PYTHONPATH 指向本工作樹 src：505 passed、2 subtests passed，63.97 秒；1 個 Starlette 棄用警告。
- 全庫 Ruff：通過；初次檢查實驗目錄 25 問題已修復，不排除檔案或降低規則。
- Flutter pub get、analyze：通過，analyze 0 issues。
- Flutter test：90 passed、2 opt-in live skipped。
- 獨立 V4 host/API tests：9 passed、14 skipped（需硬體項目）；不代表 GPU 驗收。
- 版本：VERSION.md 0.4.0/alpha，Python/Flutter/安裝器/預設 build-info 與版本回歸測試一致；無現行 0.3.5 殘留。

## 實機驗收與發布授權

adb devices -l 無裝置。使用者於 2026-12-07 明確回覆「這部分跳過」，要求繼續發布；依最新指示免除此輪實機發布阻擋，但結果仍為未驗收。
Windows/Android 首幀十次矩陣、跨網成功率、持續相機/編碼/WebRTC FPS、人物移動/暗部/色彩/稽核負載、PiP/音訊/背景/撤銷/資源釋放、原地安裝與自動更新均未驗收。
不宣稱五秒／十秒目標達成、品質或成功率無退步。Windows 未簽 Authenticode 的既有限制保留。

## 正式發布

`cmd /d /c BUILD_ALL_LOCAL.bat --worker` 正式流程退出碼 0；Build 101 由歷史 Release/Tag 最大值分配；未使用 --build-only 或觸發 GitHub Actions workflow。

實際建置來源：`a2aae326dbd634daf06f6d2843dd7d467fe5fc53`。與指定交付來源相比增加發布文件及獨立實驗 Ruff 修復，無產品功能改寫。後續提交僅補充發布證據，不是二進位來源。

- [共同 Release v0.4.0-preview.101](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.4.0-preview.101)：已公開、latest。
- [舊 Android 相容入口 v0.2.0-android.101](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.101)：已公開，固定 APK。
- 日誌：local-release-20261207-033449.log；本機 dist/build-101-verified.json 及 dist/build-101-public-verification.json。
- 正式流程：Python 全追蹤模組語法、全庫 Ruff、pip check；505 pytest、2 subtests、53.60 秒，1 個 Starlette 棄用警告；Flutter analyze 0 issues、90 tests passed、2 live skipped；Kotlin/Manifest/lintRelease 成功，0 errors/21 warnings；clean PyInstaller，GUI/CLI/Agent/Update 四 EXE smoke、線上 Setup、離線更新 Setup、payload ZIP、原簽章 release APK 全部通過。
- 五個草稿資產上傳後 SHA-256 驗證通過才公開；公開五項 digest/size 與本機清單相同，五條 HTTP HEAD 跟隨重新導向皆 200；另外獨立重算本機 SHA-256、ZIP/APK CRC 全通過。
- payload 無 experiments/night_gpu 檔案；四 EXE 的 PYZ 模組也無 night_gpu 或 experiments。未整合 GPU V3/V4。
- Android Package ID `app.deskonect.deskonect_android.v2`，versionCode `101`，versionName `0.4.0-alpha.101`；主要/相容 APK 位元相同。apksigner 原憑證 SHA-256：`4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`。
- Windows AppId `{C7860AAD-5D19-4333-B41C-8AD7BBA566A1}` 保留；線上/離線 Setup 及同版 payload 的既有更新相容入口保留；實際安裝/自動更新仍未實機驗收。
- 環境：Windows 11、Python venv 3.11.18、入口 3.11.9、Flutter 3.35.7/Dart 3.9.2、JDK 17.0.20、Gradle 8.12、Android build-tools 36.1.0-rc1、PyInstaller 6.22.3、Inno Setup 6.7.3。
- 私人與公開 CHANGELOG 新增 0.4.x 系列，以新增／優化／除錯／驗證／限制記錄，舊 0.3.x 以下歷史逐字保留。

## 下載與 SHA-256

| 產物 | 位元組 | SHA-256 |
|---|---:|---|

| [Deskonect-0.4.0-alpha.101-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.0-preview.101/Deskonect-0.4.0-alpha.101-x64.exe) | 2647451 | `5e8ed4a5c21c2e9b3a4d424087d6b12d54bce4ae4444b64fba9f0db73e0cc2d4` |
| [Deskonect-0.4.0-alpha.101-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.0-preview.101/Deskonect-0.4.0-alpha.101-windows-payload.zip) | 144926896 | `865605acbdabe576665e9d477cf8a93b1a13c751cb35d4bbc11da896548a91e6` |
| [Deskonect-Setup-0.4.0-preview.101-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.0-preview.101/Deskonect-Setup-0.4.0-preview.101-x64.exe) | 113043740 | `98fbb727d93fe83626d1ab768d482135bde75a9721cc1593ce225ad38a9b7bb5` |
| [Deskonect-0.4.0-alpha.101.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.0-preview.101/Deskonect-0.4.0-alpha.101.apk) | 85054413 | `b5a394a1eca058a8332b301da0494f94c4da953d0cd5194fd0199105a94cc32a` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.101/Deskonect-Android-preview-v2.apk) | 85054413 | `b5a394a1eca058a8332b301da0494f94c4da953d0cd5194fd0199105a94cc32a` |
