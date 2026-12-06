# Deskonect 0.4.1-alpha.102 發布報告（2026-12-07）

## 發布結果

`cmd /d /c BUILD_ALL_LOCAL.bat --worker` 本機雙平台正式流程退出碼 0，沒有 --build-only。實際二進位來源 `6322f581f709d017527defc9063e2cdd0b81a483`，包含已合併 PR #6 與指定 GPU 來源 ccdcdf1d178df12513f48c02ce826b79930d4d02。後續日誌提交僅文件，不是安裝包來源。

- [共同 Release v0.4.1-preview.102](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.4.1-preview.102)：已公開、latest。
- [Android v2 相容入口 v0.2.0-android.102](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.102)：已公開，固定 APK 與主要 APK 相同。
- 發布器核對全部歷史 Release/Tag 後分配全域 Build 102；既有版本／資產未覆寫。
- 正式日誌 local-release-20261207-051204.log，本機清單 dist/build-102-verified.json、dist/build-102-public-verification.json。

## 實際發布內容

Windows 本機 GPU 授權開關與 CPU/Auto/Eco/Conservative/Balanced/Detail/Ultra；V4 正式 runtime 接入攝影機來源及 Windows 觀看 Android 的本機處理。Intel integrated OpenCL 最高 Conservative（含 Auto 上限），手動模式完整 apply 處理容量八秒觀察、嚴格低於 20 FPS 才降級；保留 12-frame ramp，生效欄為目前控制器目標。預設不授權、不自動重選舊強度；每幀重驗、錯誤與撤銷回退 CPU。遠端 UI 不能授予來源本機權限。

觀看設定回報實際裝置/後端、本機授權、選擇/生效目標、處理容量、接收 FPS、協商編碼；處理容量不等於接收/顯示 FPS，關閉處理時容量未知；GPU 利用率無可靠資料顯示未知。新增有界 processing 協定，保留舊 peer 回退。

音訊判斷修正：ICE、DTLS/transport、逾時與信令未回覆不再因有 audio sender 而自動變純影像；僅具明確 audio codec/transceiver/m-line 協商證據才相容重連。收音、對講、原認證與 TURN 回退保留。H264 per-sender 增強畫面依接收回饋上限 6 Mbps；起始碼率、原 packetization/RTCP、低速/不支援回退、VP8 與音訊不變，未宣稱 NVENC。

PR #6：Windows 裝置卡、分類/搜尋、長頁捲動、焦點可見性、窄視窗工具列換行、GPU 設定面板可捲動與文字依寬度換行；狀態更新保留強度控制項及焦點。Windows/Android 十套核准色票同步。Build 101 的首幀 UI、連線並行與短暫快速查詢完整保留。

Frozen GPU 修復：補齊 CuPy 動態原生模組、lazy testing package、graphlib；V4 自含核心改由 CuPy NVRTC compiler API 載入，避免 RawModule 通用 header canary 把 GUI 當 Python，保留 SOURCE 與數值旗標、最多八種架構的記憶體快取。保留匯入所需 CUB，排除未用 Thrust 與重複 alternate NVRTC；無系統 Toolkit/header 需求，不放寬大小門檻。正式產品 package 與 experiments 保持分離，沒有把整個實驗目錄打包。

## 本輪實際檢查

| 檢查 | 結果 |
|---|---|
| 全追蹤 Python 語法、全庫 Ruff、pip check | 通過 |
| pytest | 581 passed、2 subtests passed，58.08 秒，1 Starlette 棄用警告 |
| Flutter analyze / test | 0 issues；107 passed、2 opt-in live skipped |
| Kotlin / Manifest / lintRelease | 成功；0 errors、21 warnings |
| Windows clean PyInstaller，GUI/CLI/Agent/Update smoke | 通過；實際匯入 CuPy/OpenCL |
| Frozen GPU UI | 真實 app 有 GPU 設定入口、checkbox 與七項強度；Intel 三項鎖定、未授權六項鎖定 |
| Frozen GPU 實際硬體 | RTX 4060 六種選擇及 Intel UHD 三種選擇，各 24 張 720p 合成影格；九筆全為實際 CUDA/OpenCL，形狀/dtype 正確；Intel Balanced 拒絕、撤銷 CPU 回退通過 |
| Windows 內容獨立稽核 | 三個 EXE PYZ 具正式 GPU/授權/UI/編碼/狀態模組，exact V4 SOURCE 相符 |
| Android release APK | 原簽章、Package ID、0.4.1-alpha.102、versionCode 102 通過；三 ABI 均含 GPU control/state/processing 程式 |
| 本機完整性 | 獨立重算五項 SHA-256，ZIP/APK CRC 全通過；主/相容 APK 位元相同 |
| 草稿與公開驗證 | 五項 GitHub digest/size 與本機相符，公開後五條下載 HTTP HEAD 200 |
| latest / 舊 Android 相容入口 | 正確，均非草稿 |

本輪保留全部警告，包含 CuPy CUDA_PATH 未偵測訊息；實際 frozen GPU 測試已通過。正式流程啟用 DESKONECT_VERIFY_GPU_PACKAGE=1，runtime 隔離在本 checkout dist/runtime-0.4.1-alpha102；不修改使用者 GPU 授權、安裝或 App 資料。

先前同源功能的獨立驗收：原生 Tk 捲軸/滾輪/焦點、560×380/800×600/1024×768 觀看設定與七項控制測試通過；V4 NVRTC 接合五固定強度共 30 張 720p 合成移動/雜訊影格與原 RawModule 逐像素相同；真實本地合成 H264/VP8 PeerConnection 各收 12 video + 12 audio，H264 REMB handler 2/5/3 Mbps 通過。本次產品功能碼未改，只同步版本與回歸預期；沒有宣稱本次又執行上述獨立工具，完整舊證據見私人來源庫 GPU_V4_PR6_INTEGRATION_2026-12-07.md。

## 身分、環境與成本

Android Package ID `app.deskonect.deskonect_android.v2`，versionName `0.4.1-alpha.102`、versionCode `102`；原 v2 憑證 SHA-256 `4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`，未更換金鑰。Windows AppId `{C7860AAD-5D19-4333-B41C-8AD7BBA566A1}` 保留，網路 Setup/同版 payload/完整離線更新器與舊 Android 更新入口均保留。

Windows 11 10.0.26300、Python venv 3.11.18（入口 3.11.9）、Flutter 3.35.7/Dart 3.9.2、JDK 17.0.20、Gradle 8.12、Android build-tools 36.1.0-rc1、PyInstaller 6.22.3、Inno Setup 6.7.3。GPU 依賴為既有固定版本，LICENSE/NOTICE 隨 third-party 保留，未新增付費服務。

全部建置與測試本機執行。來源版本提交自動啟動 GitHub Dependency Graph/Dependabot 工作 47702373891，已取消並核對 completed/cancelled，未停用安全功能。官方將 [Dependabot graph jobs 列為不計 Actions 分鐘費用](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependency-graph-data#dependabot-graph-jobs)，與會計分鐘的 automatic dependency submission 不同；不以此推斷帳戶實際額度數字。

## 實機驗收限制

使用者在已知先前限制後明確要求建置與發布 0.4.1-alpha.102。本次沒有實體 Android/HyperOS 接入，沒有執行真實相機跨網首幀/成功率、長時間 FPS/暗部/人物移動/色彩/壓力矩陣、雙觀看者、硬體收音/對講、PiP/背景/RTDB 中斷、實際安裝/資料保留原地升級或 App 內自動更新。完整目視驗收也未完成，先前 computer-use 持續回報 Esc 停止狀態。上述不標記通過。

不宣稱五秒/十秒首幀、真實 25–30 FPS、4K/144 FPS 或完整 V4 正式性能門檻達成。合成處理容量不是串流 FPS。Windows Setup 仍無 Authenticode。

## 下載與 SHA-256

| 產物 | bytes | SHA-256 |
|---|---:|---|
| [Deskonect-0.4.1-alpha.102-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.102/Deskonect-0.4.1-alpha.102-x64.exe) | 2647487 | `6291e9a389ddb826f4594f2b9c6a0109b0c5221fb8e5147d87421630455c25a1` |
| [Deskonect-0.4.1-alpha.102-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.102/Deskonect-0.4.1-alpha.102-windows-payload.zip) | 244718370 | `b5f84084723b6b75458eeeac9197302b6503c6047057a42e161d1530c72c4345` |
| [Deskonect-Setup-0.4.1-preview.102-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.102/Deskonect-Setup-0.4.1-preview.102-x64.exe) | 176134885 | `c4c5cca6c0d2c761ebcfbe1990dac1d65fb5bc1e81d8ca2186bf58748ca16be8` |
| [Deskonect-0.4.1-alpha.102.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.102/Deskonect-0.4.1-alpha.102.apk) | 85251021 | `aaa1b2a27ce20afdce5c2062ae93e5c963b615f13b24633c6356735964f54f84` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.102/Deskonect-Android-preview-v2.apk) | 85251021 | `aaa1b2a27ce20afdce5c2062ae93e5c963b615f13b24633c6356735964f54f84` |
