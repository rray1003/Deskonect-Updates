# Deskonect 0.4.1-alpha.104 發布報告（2026-12-08）

## 發布結果

正式入口 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 退出碼 0，包含 --publish，未使用 --build-only 代替發布，未使用 GitHub Actions 建置。二進位來源 `db6224a94fba6b2c11862294d77809af55282ade`；main 原基準 `78e1925c4105d13011aa1240834680b540dec09b`，候選 `release-candidate/build104-gpu-screen` 經重新核對後快轉合併、推送，沒有 force push。後續文件提交不是二進位來源。

- [共同 Release v0.4.1-preview.104](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.4.1-preview.104)：公開、latest。
- [Android v2 相容 v0.2.0-android.104](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.104)：公開，固定 APK 與主要 APK 位元相同。
- 發布器依全部歷史 Tag／Release 分配 104，沒有重用 tag；發布前 55 個歷史 tag 均保留。
- 正式日誌 `local-release-20261208-221746.log`；候選日誌 `local-release-20261208-220011.log`。本機 `dist/build-104-verified.json`、`dist/build-104-public-verification.json`。

## 新增

- GPU 診斷加入 Windows PDH/DXGI 只讀採樣，缺乏可靠本程序引擎數值或裝置名稱不唯一時顯示未知；不是整卡利用率或 CUDA 核心忙碌率。加入 H.264 編碼器耗時與碼率、攝影機讀取／夜視階段時間；Android 將診斷資訊收合。

## 優化

- 整合 Gemini Neon v19 V4 多尺度／高階 CUDA 品質候選、CPU 色度通道並行、單影格預讀與品質守門場景遲滯。合成運算通過不代表各級真實畫質收益或 RTX 5090 實測達標。
- Windows 高解析度嘗試 MJPG 擷取，保留實收解析度及 FPS 限制；既有 H.264 頻寬回饋與碼率上限保留。原 45／5／300 秒待機／配額輪詢策略保留。

## 除錯

- Android 截圖預覽首幀依實際解碼及 post-frame callback 判定，取消殘留超時提示。
- Windows 觀看 Android 螢幕保留正常 RTP，必要時以另一次簽署會話使用 SCTP JPEG 預覽相容路徑；保留來源端授權，每次最多一個 JPEG 解碼工作。
- 修正 CPU executor 釋放、並行／串行對照、GPU 遙測與模糊裝置比對。新增高精度 `perf_counter_ns` 處理能力計時回歸，避免 Windows 粗時計時遺失樣本；Ruff TimeoutError 阻擋由 ChatGPT 修正。Codex 未修改產品或測試標準。

## Ruff 與 Python

完整追蹤 Python 語法、`ruff check .`、`pip check` 通過。正式 `python -m pytest -q`：**625 passed, 1 warning, 2 subtests passed in 84.44s (0:01:24)**。包含新增高精度計時回歸；候選同 SHA 624 passed、1 skipped、2 subtests passed（72.41 秒）。候選以 UI 子集 `-rs` 確認跳過項是 `test_ui_theme.py:136 native Tk display unavailable`，子集 64 passed、1 skipped。正式結果以日誌摘要為準，不將跳過項當通過。保留 Starlette 棄用與日誌中既有警告；候選另有 Tk Variable destructor 非主執行緒警告。

## Flutter 與 Android 原生

Flutter analyze 無問題；Flutter 108 passed、2 live opt-in skipped。`compileReleaseKotlin`、`processReleaseMainManifest`、`lintRelease` 成功；lint 0 errors、21 warnings。未降低標準，保留既有 Kotlin／Gradle 警告。

## Frozen GPU、影音與 signaling

正式封裝四 EXE smoke／CLI、GPU 設定入口與強度鎖定控制項斷言通過。正式 frozen RTX 4060 Laptop CUDA 六種選擇、Intel UHD OpenCL 三種選擇，各 24 張 1280×720 合成影格實際運算成功；Intel balanced 拒絕及撤銷臨時授權後 CPU 回退斷言通過。報告 `dist/analysis/frozen-gpu-runtime.json`。未更動使用者 GPU 許可。短合成測試與單元測試不構成長時間利用率監測校準；capacity_fps 是處理耗時衍生值，不是觀看端 FPS／端到端延遲。

同 SHA `tools/verify_camera_encoding.py`：H264／VP8 各收 12 video＋12 audio，1280×720；H264 REMB 2／5／5 Mbps 通過。`tools/verify_realtime_transport.py`：真實帳號還原、裝置登錄／讀取、Python／Dart 雙向簽署 offer／answer、第二次回覆拒絕與臨時資料清理通過，Firestore data calls=0。兩者均非實體媒體與收音對講驗收。

## 安裝、身分與公開產物

同 SHA 候選離線 Setup 在本機實際將 Windows Build 103 升至 104，退出碼 0，無須重開機；原 identity.json 雜湊不變，安裝後 GUI／Agent／Updater smoke 與 CLI 均退出碼 0。這是直接執行離線 Setup，不能冒充 App 內自動更新端到端通過。正式重建後公開資產另外核對，未將候選雜湊充當正式雜湊。

Android package `app.deskonect.deskonect_android.v2`，versionName `0.4.1-alpha.104`、versionCode `104`；APK Signature Scheme v2 通過，原憑證 SHA-256 `4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`。Windows AppId `{C7860AAD-5D19-4333-B41C-8AD7BBA566A1}` 保留。未替換金鑰、Package ID 或 AppId，密碼未寫入版控。

五個公開資產大小／GitHub SHA-256 digest 與正式本機產物相符，下載網址 HEAD 200，ZIP／APK CRC 通過，固定相容 APK 與主要 APK 位元相同；共同 Release 為 latest，所有歷史 tag 保留。Windows payload 為 244744260 bytes，低於原 250000000 bytes 上限。沒有打包獨立 GPU experiments。

## 限制與風險

使用者於揭露缺口後指示跳過 Android／第二台 Windows 實機驗收，再明確要求建置並發布。Android 首幀／轉圈、Windows 觀看手機正常／相容路徑、PiP、實體遠端操作授權、真實攝影機讀取與 CPU 並行降噪、收音對講、跨網畫質／FPS／延遲、Android／HyperOS 安裝升級及 App 內自動更新仍未驗收。Windows 人工視覺／新版診斷 UI 未完成；computer-use 兩次無法啟用候選視窗，不能將不可靠畫面算作驗收。Windows 安裝包與 EXE 無 Authenticode。

不宣稱 4K／144 FPS、所有 NAT 可跨網或完整產品驗收完成。未新增付費服務、未改 Firebase 規則；預設 STUN，無可達免費中繼時不保證跨網成功。保留 CUDA_PATH、可選 CUDA 函式庫與 Inno RunOnceId 建置警告，實際 frozen 核心通過不代表所有可選 CUDA API 可用。

環境：Python 入口 3.11.9／建置 venv 3.11.18、Flutter 3.35.7／Dart 3.9.2、JDK 17.0.20、Android build-tools 36.1.0-rc1、PyInstaller 6.22.3、Inno Setup 6.7.3。

## 下載與 SHA-256

| 產物 | bytes | SHA-256 |
|---|---:|---|
| [Deskonect-0.4.1-alpha.104-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.104/Deskonect-0.4.1-alpha.104-x64.exe) | 2647502 | `3863612a4d53d9a4f186d42cb884c8305758f5f06d5fb520750771048c7547a9` |
| [Deskonect-0.4.1-alpha.104-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.104/Deskonect-0.4.1-alpha.104-windows-payload.zip) | 244744260 | `f05867bfd52942b8e3516e36d02393c6bd34ef2b7d444cd37347ca088feb156d` |
| [Deskonect-Setup-0.4.1-preview.104-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.104/Deskonect-Setup-0.4.1-preview.104-x64.exe) | 176186060 | `0eaafa022daa2f79e088d00a9130961bcb28ef777895992b693a17f9da15537d` |
| [Deskonect-0.4.1-alpha.104.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.1-preview.104/Deskonect-0.4.1-alpha.104.apk) | 85251021 | `e2d62720d54d5ea1bee643f4fa3daf3623fb2d3ab2a21bdff1802e0cd45de852` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.104/Deskonect-Android-preview-v2.apk) | 85251021 | `e2d62720d54d5ea1bee643f4fa3daf3623fb2d3ab2a21bdff1802e0cd45de852` |

## 下一步

以真實 Android／HyperOS 與第二台 Windows 驗收上述缺口，補上正常與相容路徑、首幀、畫質／FPS／延遲、PiP、權限撤銷、收音對講及 App 內升級證據。任何新原始碼修復須由 ChatGPT 交付新 SHA，重新本機驗證後另配更高 Build。
