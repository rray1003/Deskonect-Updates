# Deskonect 0.6.2-alpha.123 發布報告

2027-01-02 於 Windows 本機建置，來源 `f4c1091d1308ed7bd5710210e60d45e93a498004`。共同版 `v0.6.2-preview.123` 為 Latest，另有 Android 相容版 `v0.6.2-android.123`。

    py -3.11 tools/local_release.py --target both --build-number 123 --publish

### 0.6.2-alpha.123 — 2027-01-02（已發布）
- 更新原因：簡化同帳號裝置傳檔，改善背景網頁細節與音訊連續性。
- 新增：傳檔雙方更新後，一端即可發起。Android 可從檔案或相簿多選，Windows 可雙向拖放檔案與資料夾。
- 優化：新背景網頁依觀看設定要求視窗尺寸。長寬各縮半時改用面積取樣，減少細線消失。
- 除錯：程式音訊工作階段掃描改在獨立執行緒進行，降低掃描阻塞音訊讀取的機會。
- 授權範圍：自動接收預設開啟。同帳號已驗證裝置可列出、讀取及新增 Windows「下載」中的檔案。可在 Windows「傳檔」或 Android 設定關閉。Android 只分享系統允許存取的下載項目。
- 驗證與限制：兩端需使用新版傳檔協定。實機跨網、手機檔案提供者、實體喇叭及實際影音服務畫質仍待驗收。

Python 通過 825 項，略過 1 項，另有 2 項子測試通過。Flutter 通過 171 項，略過 2 項。Ruff、Flutter 分析、Android 原生檢查、Windows 啟動測試及原 Android v2 簽章、套件名稱與版號核對通過。Windows 安裝程式未提供 Authenticode 簽章。

## 操作和驗收範圍

兩端更新後登入同一帳號並同步裝置，保持 Deskonect 執行。Windows「傳檔」可關閉自動接收，額外開放的桌面、文件等位置限本次登入。Android 在設定關閉自動接收。請先確認下載資料夾內沒有不希望其他同帳號裝置讀取的內容。新版下載資料夾傳檔需要 Android 10 以上。手機選取檔案後會直接傳送。未支援斷點續傳。

Android lint 曾發現舊系統可能呼叫 API 29 的下載介面，已在初始化時檢查作業系統版本。額外分組重跑的 53 項 Windows 介面、串流、傳檔和桌面控制測試皆通過，不加計至完整套件。串流回歸使用合成影格、瀏覽器啟動參數與模擬音訊掃描阻塞。未驗證實際瀏覽器解析度、特定播放器或網路條件下的畫質及聲音。桌面控制仍需主機逐次同意，部分自繪介面無法背景操作。正式帳號雙機連線及實機升級待驗收。

## 公開下載驗證

五個公開下載檔案的位元組數、SHA-256 與本機成品及驗證清單一致。兩份 APK 逐位元組相同。

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.6.2-alpha.123-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.2-preview.123/Deskonect-0.6.2-alpha.123-x64.exe) | 2647470 | `a404eb1f021488137a66fa46fa5f248a4f69dd68e22215c02a18c88a1d6f0a80` |
| [Deskonect-0.6.2-alpha.123-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.2-preview.123/Deskonect-0.6.2-alpha.123-windows-payload.zip) | 246203609 | `655af2c52cb1d83d070fe1fb7af3a89045051f01f44818d5938bff3fd5e0339c` |
| [Deskonect-Setup-0.6.2-preview.123-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.2-preview.123/Deskonect-Setup-0.6.2-preview.123-x64.exe) | 177630039 | `58792e5cd6ef2226b8fc77aea4c411b382df3d56d466ac73504ca4322a9840cf` |
| [Deskonect-0.6.2-alpha.123.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.2-preview.123/Deskonect-0.6.2-alpha.123.apk) | 86744205 | `20361bcbbd39984bcd370c772a7f366d5acf9bb6665be61d16d2059e261ee797` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.2-android.123/Deskonect-Android-preview-v2.apk) | 86744205 | `20361bcbbd39984bcd370c772a7f366d5acf9bb6665be61d16d2059e261ee797` |
