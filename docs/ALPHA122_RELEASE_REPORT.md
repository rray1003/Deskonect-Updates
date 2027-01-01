# Deskonect 0.6.1-alpha.122 發布報告

2027-01-01 於 Windows 本機建置，來源 `08d297ad5f2cce13a8c608e70201e90f1960a4f1`。共同版 `v0.6.1-preview.122` 為 Latest，另有 Android 相容版 `v0.6.1-android.122`。

    py -3.11 tools/local_release.py --target both --build-number 122 --publish

### 0.6.1-alpha.122 — 2027-01-01（已發布）
- 更新原因：觀看 Windows 桌面時也能操作畫面，結束觀看後保留指定程式。
- 新增：Windows 和 Android 觀看端可請求操作，由電腦端逐次授權。支援原生鍵鼠及相容視窗的背景操作，換目標或斷線後需重新授權。
- 優化：同一視窗切換模式時沿用擷取器，停止觀看後閒置 60 秒還原背景視窗與單程式音訊設定。更新 DNP V3.0 顯示和控制通道斷線處理。
- 除錯：修正 Windows 捲動頁面點擊跳位和裝置卡片「更多」選單位置。
- 驗證與限制：部分自繪介面不接受背景操作。新啟動的背景程式留在目前 Windows 桌面，可能另開視窗。雙機、實際音訊輸出與跨網穩定性仍待驗收。

Python 通過 814 項，略過 2 項，另有 2 項子測試通過。Flutter 通過 169 項，略過 2 項。Ruff、Flutter 分析、Android 原生檢查、Windows 啟動測試及既有 Android v2 簽章、套件名稱與版號核對通過。Windows 安裝程式未提供 Authenticode 簽章。

## 使用與限制

兩端升級後，開啟桌面觀看並選「請求控制」。Android 先展開觀看控制列。電腦端可以拒絕或隨時中止。背景操作只傳送指定視窗訊息，未支援時不改用原生鍵鼠。電腦必須開機並已登入。背景模式仍需要桌面音訊許可，自動啟動捷徑也需授權。新啟動的背景程式在互動桌面螢幕外執行，不提供獨立桌面隔離。

開發階段以 Windows 測試視窗驗證背景核取方塊、文字框和三輪前後景切換，停止後 60.031 秒還原。Tk 自繪介面點按試驗失敗。授權及音訊流程有模擬測試，仍需雙機驗證實際操控、媒體音量、升級及長時間跨網串流。

## 公開下載驗證

五個公開下載檔案的位元組數、SHA-256 與本機成品及驗證清單一致。兩份 APK 逐位元組相同。

| 檔案 | 位元組 | SHA-256 |
| --- | ---: | --- |
| [Deskonect-0.6.1-alpha.122-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.1-preview.122/Deskonect-0.6.1-alpha.122-x64.exe) | 2647441 | `c9521f8356d9a839dbb3deebc207a605b7e25bacc95f0e99de67e75f354663aa` |
| [Deskonect-0.6.1-alpha.122-windows-payload.zip](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.1-preview.122/Deskonect-0.6.1-alpha.122-windows-payload.zip) | 246175539 | `a7b76046b804c77e53c79edb89b9bd5653b51a3c63b1408cf189814e63f7c0c2` |
| [Deskonect-Setup-0.6.1-preview.122-x64.exe](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.1-preview.122/Deskonect-Setup-0.6.1-preview.122-x64.exe) | 177602716 | `c97846d8fa17fa35aded2f969a55f2b23c4111f9949e7b22e3f7916dcecbf22d` |
| [Deskonect-0.6.1-alpha.122.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.1-preview.122/Deskonect-0.6.1-alpha.122.apk) | 86662157 | `67018c4a5001652d4ebc12b5de47e7b5df594d8f34b9c715e2c2f282e8ed1170` |
| [Deskonect-Android-preview-v2.apk](https://github.com/rray1003/Deskonect-Updates/releases/download/v0.6.1-android.122/Deskonect-Android-preview-v2.apk) | 86662157 | `67018c4a5001652d4ebc12b5de47e7b5df594d8f34b9c715e2c2f282e8ed1170` |
