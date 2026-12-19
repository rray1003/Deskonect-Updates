# Deskonect 0.4.7-alpha.111

### 0.4.7-alpha.111 — 2026-12-19（已發布）

- 新增：無。
- 優化：等待回覆超過 6 秒時顯示提示。Android 查詢邀請和裝置清單時，首次逾時會立即重查。
- 除錯：Windows 與 Android 主機收到重試通知後會重新查詢攝影機邀請，仍須驗證裝置、邀請與分享授權。舊分享工作階段的查詢結果無法授權新工作階段。

本機執行 BUILD_ALL_LOCAL.bat --worker，來源 86cc59c3b88aa03404c92f9a99f52a87651a178e。Ruff、pytest、Flutter analyze、Flutter test、Android release lint 和雙平台封裝檢查通過。Android v2 沿用原發行憑證。Windows 未提供 Authenticode 簽章。五項資產的大小與 SHA-256 已與 GitHub 核對。

新增的通知監聽會多用一條 RTDB 連線及少量流量，無法重啟已停止的 Android 應用程式。未額外驗收雙機、跨網、背景待命、首幀時間及原地升級。仍需比對雙端紀錄確認實機漏接情況。

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.4.7-alpha.111-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.111/Deskonect-0.4.7-alpha.111-windows-payload.zip) | 244917106 | sha256:44959fdafe9984ef6aaf3108bb072026fb789f1e9195dfd0aafed08bd7553c1d |
| [Deskonect-0.4.7-alpha.111-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.111/Deskonect-0.4.7-alpha.111-x64.exe) | 2647434 | sha256:267348095d997004ca9fe4a3a32e9351b434ff1d05a9d7ffb96a8dd9da56dacb |
| [Deskonect-0.4.7-alpha.111.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.111/Deskonect-0.4.7-alpha.111.apk) | 85825173 | sha256:1d60360c2d98713bb08a2d7baf36d4d5a5c493c108191ad0a866ee24479ad943 |
| [Deskonect-Setup-0.4.7-preview.111-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.111/Deskonect-Setup-0.4.7-preview.111-x64.exe) | 176362517 | sha256:f3e7f9222d1bc9056592af6547dd4088756f1a128f8ce1df9cd16dcfcbdba8f4 |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.111/Deskonect-Android-preview-v2.apk) | 85825173 | sha256:1d60360c2d98713bb08a2d7baf36d4d5a5c493c108191ad0a866ee24479ad943 |
