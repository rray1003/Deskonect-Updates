# Deskonect 0.4.7-alpha.112

### 0.4.7-alpha.112 — 2026-12-20（已發布）

- 新增：無。
- 優化：Windows 驗證攝影機邀請後，同步啟動鏡頭與協商連線，縮短等待無回應網卡的時間，並保留完整重試。
- 除錯：電腦連手機時，Windows 不再因手機尚未回傳候選位址就優先嘗試純區網連線。Android 主機會短暫等候可用位址，隨第一份已簽署的回覆送出，後續位址仍會繼續交換。

建議觀看端與來源端都更新。Windows 使用網路安裝程式。Android v2 沿用原發行簽章。Windows 安裝程式未提供 Authenticode 簽章。

本機執行 `BUILD_ALL_LOCAL.bat --worker`，來源 `4ef9d00de8e81f913bc20c5167d5c8673de411ea`。Ruff、Flutter analyze、Android 原生編譯與 release lint、雙平台封裝驗證均通過。發布流程的 Python 測試通過 732 項、跳過 2 項，Flutter 測試通過 141 項、跳過 2 項。已核對兩個發布入口的五項資產大小及 SHA-256。

同機 WebRTC 測試使用 720p 合成影像、固定 4 秒的模擬鏡頭啟動時間，直接交換 SDP。各測一次，首幀從 14.36 秒縮短至 5.41 秒。實體裝置跨網連線、背景待命、鏡頭驅動效能及原地升級仍待驗收。Windows 背景代理預設關閉 OpenCV MSMF 硬體轉換，保留手動設定，部分裝置的 CPU 使用量可能增加。沒有新增付費中繼。

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.4.7-alpha.112-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.112/Deskonect-0.4.7-alpha.112-windows-payload.zip) | 244928122 | sha256:db1af046c9cbd9ef86cf6e335a758578857551b9ec55e9e394237ca0d2aabfa9 |
| [Deskonect-0.4.7-alpha.112-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.112/Deskonect-0.4.7-alpha.112-x64.exe) | 2647483 | sha256:97b72534a37dd4ef905d14f9ac86e6414ee53ef83af253603e3e8c841cee0259 |
| [Deskonect-0.4.7-alpha.112.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.112/Deskonect-0.4.7-alpha.112.apk) | 85825177 | sha256:6d61e7644e71b17171944d74592aee43d8ef47ea0a832a2f1e04adb4609e9bce |
| [Deskonect-Setup-0.4.7-preview.112-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.112/Deskonect-Setup-0.4.7-preview.112-x64.exe) | 176377653 | sha256:e7d49efabf2a26643d2240f014c9764fad2a159042e7c7d3892d099562dc65cf |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.112/Deskonect-Android-preview-v2.apk) | 85825177 | sha256:6d61e7644e71b17171944d74592aee43d8ef47ea0a832a2f1e04adb4609e9bce |
