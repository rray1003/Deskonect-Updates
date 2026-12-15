# Deskonect 0.4.4-alpha.107 發布報告

### 0.4.4-alpha.107 — 2026-12-16（已發布）

共同版本 v0.4.4-preview.107 與 Android 相容版本 v0.2.0-android.107 已公開。

- **新增**　兩端攝影機連線預設嘗試 P2P v3，逐筆驗證簽署的 ICE 候選。Android 可先送出精簡 SDP，Windows 仍先收集完整本機候選。
- **優化**　主機直接監聽邀請清單。Android 即時監聽失效且 REST 可用時，每 5 秒查詢一次。
- **除錯**　v3 驗證失敗或對端不相容時回退至簽署的 v2。延長舊版回答等待時間，拒絕含換行的 ICE 候選。
- **限制**　未實測雙機串流、跨網延遲、PiP、對講、實機升級及正式帳號操作。未啟用 FCM 或付費服務。

候選 978002f9f690b5e8d776c5826dcb5b5a432b59e0，修正規則、匯入排序與清理順序測試後，以 984d203d24eda490bfebb0a0efeb42c2741a87f8 執行 `cmd /d /c BUILD_ALL_LOCAL.bat --worker`。

Ruff、獨立 pytest 650 項（發布器重跑 649 項通過、1 項略過，兩次均有 2 項子測試通過）、Flutter analyze、Flutter test 120 項通過（另略過 2 項）。RTDB 模擬器兩組 30 與 68 項通過。封裝後執行 Deskonect.exe --gpu-self-test，CUDA 6 筆、OpenCL 3 筆，自測成功。僅部署 database 規則，正式回讀與本機一致。原 Android v2 憑證與套件識別通過發布器檢查。Windows 安裝檔未簽 Authenticode。後續需實測跨網連線時間與配額消耗。

GitHub 兩個 Release 共五個資產與本機大小、SHA-256 一致。

| 檔案 | Bytes | SHA-256 |
|---|---:|---|
| Deskonect-0.4.4-alpha.107-x64.exe | 2647444 | a65a695b22d15e30acce8f213a910bb5bf12910b6ef069fd673824ebcfaebc76 |
| Deskonect-0.4.4-alpha.107-windows-payload.zip | 244851092 | fd7c134b901b5c30c0d3122d44a02f1b136553a4bf68ac00bf6d2e458ae9f554 |
| Deskonect-Setup-0.4.4-preview.107-x64.exe | 176301230 | b670d5f39015f7c65b2e9e1cf7dcf7e2e4e457667c6cd59cde03d5f80fa7dde9 |
| Deskonect-0.4.4-alpha.107.apk | 85480897 | a4a18872796e8d24c22c9f0bb7789e90771b27cfd2346666e350735bb7c4a2c3 |
| Deskonect-Android-preview-v2.apk | 85480897 | a4a18872796e8d24c22c9f0bb7789e90771b27cfd2346666e350735bb7c4a2c3 |
