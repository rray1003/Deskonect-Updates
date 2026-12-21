# Deskonect 0.4.8-alpha.115 — 2026-12-21（已發布）
- 更新原因：切換網路或同時使用多張網卡時，開啟遠端鏡頭可能要等很久。這次讓裝置更早嘗試可用的連線，也修正手機更新日誌展開後內文顯示異常的問題。
- 新增：無。
- 優化：Windows 和 Android 取得可用位址後可提早開始連線，並保留完整重試機制。
- 除錯：修正 Android 更新日誌的展開狀態與內文捲動位置互相干擾的問題。
- 驗證與限制：發布流程 Python 通過 732 項、跳過 9 項。另執行 `python -m pytest -q -rs -p no:cacheprovider tests/test_responsive_ui.py tests/test_camera_startup_latency.py tests/test_connection_history.py`，23 項通過。Flutter 通過 151 項，跳過 2 項正式環境測試。尚未實機驗收跨網連線與升級，無法保證 5 秒內顯示第一幀。

## 建置與驗證

來源 `60121397dde3b9b44d4d9c53ebca6eb4c4a9a951`。在 Windows 執行 `cmd /d /c BUILD_ALL_LOCAL.bat --worker`。Ruff、Flutter analyze、Android 原生編譯與 release lint、Windows 三個執行檔的啟動測試及 Android v2 簽章驗證均通過。Windows 安裝程式需要連網，未提供 Authenticode 簽章。

## 實機驗收

連線初期增加短時間查詢，可能增加資料庫讀取量。部分較慢的網卡仍可能需要完整重試。請用 Windows 與 Android 四種連線方向，在同一區網、行動網路和切換網路後記錄從點擊到第一幀的時間、重試次數與失敗率。手機端另需逐版展開與收合更新日誌，確認內文可閱讀。

## GitHub 資產核對

已比對兩個公開更新入口的檔案大小及 SHA-256。

| 下載 | 位元組 | SHA-256 |
|---|---:|---|
| [Deskonect-0.4.8-alpha.115-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.115/Deskonect-0.4.8-alpha.115-windows-payload.zip) | 244935643 | 676afe1fdfff910a8c4532c1bbb252a79348c10bca2d4f0dae52f3dac6ea45b5 |
| [Deskonect-0.4.8-alpha.115-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.115/Deskonect-0.4.8-alpha.115-x64.exe) | 2647461 | 5ab52c1b41f568a6ba6ae1a3c84567d9b5ad47631ff04927602afdc5c47ccd6f |
| [Deskonect-0.4.8-alpha.115.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.115/Deskonect-0.4.8-alpha.115.apk) | 86070937 | 1c0398212720835acbd67a58590a0861fc7fb876bf895d7f7d54e2d5ca57862a |
| [Deskonect-Setup-0.4.8-preview.115-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.115/Deskonect-Setup-0.4.8-preview.115-x64.exe) | 176401480 | 2d7d8be8a3b5c7e40b10d10f717424f67d037492cf41caa204544d15350c9c47 |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.115/Deskonect-Android-preview-v2.apk) | 86070937 | 1c0398212720835acbd67a58590a0861fc7fb876bf895d7f7d54e2d5ca57862a |
