# Deskonect 0.6.0-alpha.121 發布報告

2027-01-01 由 Windows 本機建置，來源 4ef0764b2f65c18a45ea3046cc6c9d12950d7cea。共同版 v0.6.0-preview.121 為 Latest，Android 相容版 v0.6.0-android.121 提供同內容 APK。

    py -3.11 tools/local_release.py --target both --build-number 121 --publish --non-interactive

Python 通過 801 項，略過 1 項，另有 2 項子測試通過。Flutter 通過 168 項，略過 2 項。Ruff、Flutter 分析、Android 原生檢查、Windows 啟動測試、Android v2 簽章指紋、套件名稱與版本驗證通過。Windows 安裝程式未提供 Authenticode 簽章。

兩端更新後，請互選裝置並各自選擇專用交換資料夾。對方可讀取其中的檔案並新增檔案。結束共享即可停止連線。請勿分享敏感目錄。先前開發測試採模擬帳號目錄與信令。正式帳號雙機傳檔、跨網、實機升級及長時間大檔傳輸仍待驗收。

## 本機檔案、驗證清單與 GitHub 公開資產核對

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.6.0-alpha.121-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.0-preview.121/Deskonect-0.6.0-alpha.121-x64.exe) | 2647439 | `a075f1fd4df1fdd557db2f3c54425ccdfe0fef984f5b99aae6e03a6581f661d3` |
| [Deskonect-0.6.0-alpha.121-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.0-preview.121/Deskonect-0.6.0-alpha.121-windows-payload.zip) | 246119909 | `1cf08ce8308666c832aca8478c5d9f587dd3e7dd0bae13a198bd7cc63ab32396` |
| [Deskonect-Setup-0.6.0-preview.121-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.0-preview.121/Deskonect-Setup-0.6.0-preview.121-x64.exe) | 177538329 | `63938fc0047a80d31d3707219f16f7ab787898c846f2ccadf7daf37855c21faf` |
| [Deskonect-0.6.0-alpha.121.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.0-preview.121/Deskonect-0.6.0-alpha.121.apk) | 86661849 | `6cebc47eb79755c0859bddb0d83802f583dc87090d26e61623a2c8580750e0e5` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.0-android.121/Deskonect-Android-preview-v2.apk) | 86661849 | `6cebc47eb79755c0859bddb0d83802f583dc87090d26e61623a2c8580750e0e5` |
