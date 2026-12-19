# Deskonect 0.4.7-alpha.110

### 0.4.7-alpha.110 — 2026-12-19（已發布）

- 新增：觀看螢幕時可獨立開啟系統音訊，預設關閉。支援 Windows 區域網路與 Android 10 以上的 MediaProjection，JPEG 預覽不支援。
- 優化：攝影機和按住對講只收麥克風，播放使用媒體音量。對講時暫停攝影機音訊回放。
- 除錯：舊系統音訊授權不再視為麥克風授權，排除已知混音端點以降低回授風險。Windows 登入回呼會先讀完長度受限的請求內容，再回覆來源錯誤。

本機執行 BUILD_ALL_LOCAL.bat --worker，來源 264f5b4218b0b6715e5187a5c65e9af5ffd4eff9。Ruff、pytest、Flutter analyze、Flutter test、Android release lint 和雙平台封裝檢查通過。Android v2 沿用原發行憑證。Windows 未提供 Authenticode 簽章。五項資產的大小與 SHA-256 已與 GitHub 核對。

未額外執行雙機、音源及藍牙路由、跨網、PiP、對講或原地升級實測。Android 投影相容性與回授抑制仍待實機確認。

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.4.7-alpha.110-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.110/Deskonect-0.4.7-alpha.110-windows-payload.zip) | 244916036 | sha256:2aeded99e7f4a4cd2350a9b63ff9d85de6163b6db6b9aefa6c5f0d2ed9041607 |
| [Deskonect-0.4.7-alpha.110-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.110/Deskonect-0.4.7-alpha.110-x64.exe) | 2647435 | sha256:bc3430ad3c10234c1baad5441f57e6f8a6588908bb01fadad2acbc5a1da79cc1 |
| [Deskonect-0.4.7-alpha.110.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.110/Deskonect-0.4.7-alpha.110.apk) | 85825177 | sha256:b748093be78a02943b79f74563ab1fba82ca4a06085456c903f7fac65e749290 |
| [Deskonect-Setup-0.4.7-preview.110-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.7-preview.110/Deskonect-Setup-0.4.7-preview.110-x64.exe) | 176361512 | sha256:62d2b6fcb81e7fff2d70a9c04a55630df75a7465722fe230856dd23323ea5b59 |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.110/Deskonect-Android-preview-v2.apk) | 85825177 | sha256:b748093be78a02943b79f74563ab1fba82ca4a06085456c903f7fac65e749290 |
