# Deskonect 0.5.4-alpha.120 發布報告

2027-01-01 由 Windows 本機建置，來源 `a42d307aa8142d0ac9f9a3f61157a784cb895b12`。共同版 `v0.5.4-preview.120` 為 Latest，Android 相容版 `v0.5.4-android.120` 提供同內容 APK。兩者已公開。

`py -3.11 tools/local_release.py --target both --build-number 120 --publish --non-interactive`

Python 測試通過 780 項，略過 2 項，另有 2 個子測試通過。Flutter 測試通過 161 項，略過 2 項，靜態分析通過。封裝時 CuPy 提示未偵測到 CUDA 路徑，未據此判定 GPU 實機可用。Windows 未提供 Authenticode 簽章。發布器完成 Android 原生檢查、Windows 封裝及啟動測試、Android 原有 v2 簽章與版本驗證。安全規則未修改。尚未驗收雙機跨網、PiP、對講、實機升級、遊戲獨佔全螢幕及主機實際音量。獨立背景程式結束觀看時會關閉，請勿在其中編輯未儲存文件。單輸出裝置採極低音量，無法保證完全靜音。

## 本機檔案、驗證清單與 GitHub 公開資產核對

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.5.4-alpha.120-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.5.4-preview.120/Deskonect-0.5.4-alpha.120-x64.exe) | 2647515 | `e060a498c6703a76663d16e5ff12501eeeeedccba19f462a72207cd09e587503` |
| [Deskonect-0.5.4-alpha.120-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.5.4-preview.120/Deskonect-0.5.4-alpha.120-windows-payload.zip) | 246013290 | `e310f821a46439c11da82c74b748f6268724f7121b5052c44583d49d4a71c99d` |
| [Deskonect-Setup-0.5.4-preview.120-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.5.4-preview.120/Deskonect-Setup-0.5.4-preview.120-x64.exe) | 177436966 | `61334c5685e4e384f54c08bec8b35da2778687d9c31528570dffa8b07d8b227c` |
| [Deskonect-0.5.4-alpha.120.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.5.4-preview.120/Deskonect-0.5.4-alpha.120.apk) | 86301017 | `d91af110416285ccdc1352321d49e1d7a4cfe89aa254c8416ffabcac4d8df6ab` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.5.4-android.120/Deskonect-Android-preview-v2.apk) | 86301017 | `d91af110416285ccdc1352321d49e1d7a4cfe89aa254c8416ffabcac4d8df6ab` |
