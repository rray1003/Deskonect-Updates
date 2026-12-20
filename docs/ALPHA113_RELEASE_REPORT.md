# Deskonect 0.4.7-alpha.113

### 0.4.7-alpha.113 — 2026-12-20（已發布）

- 新增：Windows 連線紀錄會列出連線成功或失敗時，傳輸層收到的各類候選位址數量與等待時間，不記錄實際位址。
- 優化：若主機的第一份回覆沒有位址，Windows 會在前兩秒更頻繁地查詢後續位址。
- 除錯：修正 Windows 觀看端在影像、音訊及資料共用通道時，可能忽略音訊或資料區段所附位址，導致收到回覆卻連不上的問題。

這次 DNP V3.0 修正位於 Windows 觀看端。Android 沿用原 v2 簽章。Windows 安裝程式需連網下載同版封裝，未提供 Authenticode 簽章。

本機執行 `BUILD_ALL_LOCAL.bat --worker`，來源 `e0e7b335712786930cd30d2f8e0b87756e8eaa8e`。Ruff、Flutter analyze、Android 原生編譯與 release lint、雙平台封裝驗證均通過。Python 測試通過 730 項、跳過 9 項，Flutter 測試通過 141 項、跳過 2 項。另用同一 Python 發布環境執行 `python -m pytest -q -rs -p no:cacheprovider tests/test_responsive_ui.py tests/test_camera_startup_latency.py tests/test_connection_history.py`，補驗跳過的 9 項 Windows 介面測試並重跑 12 項連線與紀錄測試，21 項均通過。兩項 Flutter 正式環境測試未執行。已核對兩個公開發布入口的五項資產大小及 SHA-256。

Windows 同機 WebRTC 測試使用合成影像與模擬訊號服務。修正前，三種後續位址情境有兩種無法連線。修正後，三種後續位址與兩種內附位址情境均收到首幀。跨網實機、背景待命、實機升級與連線時間仍待驗收。短時間內查詢次數可能增加，未新增付費中繼。

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.4.7-alpha.113-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.113/Deskonect-0.4.7-alpha.113-windows-payload.zip) | 244937623 | sha256:d4a23b5ca453adbac9a2ea183b3c3f341d5d1dce285c0d49ac91ea715c87e21e |
| [Deskonect-0.4.7-alpha.113-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.113/Deskonect-0.4.7-alpha.113-x64.exe) | 2647423 | sha256:6c41a8dccda746f7e01eddc94a27c639ac6b5d8448017ae9f06f9745fb9f9cab |
| [Deskonect-0.4.7-alpha.113.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.113/Deskonect-0.4.7-alpha.113.apk) | 85825177 | sha256:ce5599eb654deb7825080b4abc749b02e358eae491e9f889ae09a4f8c121fe61 |
| [Deskonect-Setup-0.4.7-preview.113-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.113/Deskonect-Setup-0.4.7-preview.113-x64.exe) | 176372485 | sha256:fcff7d98b4b03ce46b1e86d8b688f762634768be47f58dbefbb72354260b6481 |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.113/Deskonect-Android-preview-v2.apk) | 85825177 | sha256:ce5599eb654deb7825080b4abc749b02e358eae491e9f889ae09a4f8c121fe61 |
