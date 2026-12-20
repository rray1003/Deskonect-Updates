# Deskonect 0.4.8-alpha.114 — 2026-12-21（已發布）
- 更新原因：當多台裝置互相連線時，很難回想自己曾嘗試連到哪台裝置，或是哪台裝置連進手機。現在可以自行開啟紀錄，分開查看兩種活動。
- 新增：Android 可分頁查看主動連線嘗試與接收紀錄，顯示裝置名稱及螢幕或鏡頭。預設不儲存紀錄。
- 優化：手機更新日誌以繁體中文說明每版更新原因，只保留目前大版本的紀錄，並隱藏空白分類。
- 除錯：無。
- 驗證與限制：Python 739 項通過，Flutter 147 項通過，略過正式環境鏡頭喚醒與即時傳輸兩項測試。Ruff、Flutter analyze、Android 原生編譯與 release lint、Windows 三項啟動測試及 APK 簽章驗證均通過。兩個發布入口共五個檔案的大小及 SHA-256 均與本機相符。尚未實機驗收雙端升級、連線紀錄與跨網串流。Windows 安裝程式需要連網，未提供 Authenticode 簽章。

來源 `92a13cfbc9c9ff898143c09dd8d726390c28250c`。本機以 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 建置並發布。修復 Android 日誌解析器未閉合的正規表示式及重複的程式碼。保留 Android v2 簽章。

開啟紀錄後，各方向最多保留最近 30 筆，含時間與裝置名稱。關閉後停止新增。實機驗收時請確認兩個方向分開顯示，且主動嘗試不會被誤認為連線成功。

## GitHub 資產核對

| 下載 | 位元組 | SHA-256 |
|---|---:|---|
| [Deskonect-0.4.8-alpha.114-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.114/Deskonect-0.4.8-alpha.114-windows-payload.zip) | 244937056 | 776749d02d0cd7512a2f23bf6df8a4ac72105e19266d6d196fa69cef48589baa |
| [Deskonect-0.4.8-alpha.114-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.114/Deskonect-0.4.8-alpha.114-x64.exe) | 2647464 | fb68d22f27c2ab935973628cf00d6322c4306e680a20747a5f1757ced948ddcf |
| [Deskonect-0.4.8-alpha.114.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.114/Deskonect-0.4.8-alpha.114.apk) | 86070937 | d5248dd1ded734686a908827d8d86fab050c6448f7cd8e10119b9c4a88f5da1f |
| [Deskonect-Setup-0.4.8-preview.114-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.4.8-preview.114/Deskonect-Setup-0.4.8-preview.114-x64.exe) | 176380699 | de7c69d208a0d996e2dadaed78e8ae2c11f3eafebf7fe1f7be21dbe8d3d46d84 |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.2.0-android.114/Deskonect-Android-preview-v2.apk) | 86070937 | d5248dd1ded734686a908827d8d86fab050c6448f7cd8e10119b9c4a88f5da1f |
