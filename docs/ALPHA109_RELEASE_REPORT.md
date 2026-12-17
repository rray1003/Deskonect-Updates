# Deskonect 0.4.6-alpha.109 發布報告

### 0.4.6-alpha.109 — 2026-12-17（已發布）

- **新增**　Windows 和 Android 可透過 V3 觀看已授權的 Android 螢幕串流與 JPEG 預覽。兩端在程式執行期間記住最近 10 分鐘內最多 32 筆成功路徑。
- **優化**　預設啟用 V3，提早傳送 ICE 候選，改善網路路徑輪替、同帳號權杖更新與短暫斷線復原。首幀計時包含自動重試。
- **除錯**　驗證候選與簽章，避免已確認支援 V3 的裝置因連線錯誤降級。Android 鏡頭遭占用時顯示等待狀態，釋放後重試，避免重複開啟鏡頭。
- **驗證與限制**　自動化測試與封裝檢查通過。未實測雙機、跨網、鏡頭搶占、PiP、對講、升級或正式帳號操作。連線速度與成功率待實測。

候選 cf76f69af8d9b6695615bc69b6962082bb629c6a。修正鏡頭忙碌時的錯誤分類、更新鏡頭釋放與切換回歸測試、修正 Ruff 並重建 Graphify 後，以 1dda8ef79b86411dd2fa846a9056beced7041e05 執行 `cmd /d /c BUILD_ALL_LOCAL.bat --worker`。

Ruff 與 Flutter analyze 通過。獨立 pytest 通過 720 項及 2 項子測試，Flutter test 通過 136 項、略過 2 項。發布器通過 Android 原生檢查、Windows 封裝與煙霧測試、Android v2 簽章及套件識別檢查。本次未部署 Firebase 規則。Windows 安裝程式未提供 Authenticode 簽章。

共同版本 v0.4.6-preview.109 與 Android 相容版本 v0.2.0-android.109 均已公開。GitHub 資產大小及 SHA-256 與本機檔案一致。

| 檔案 | 位元組 | SHA-256 |
|---|---:|---|
| Deskonect-0.4.6-alpha.109-x64.exe | 2647460 | db852a6584d134fffd23159d6ebc81b713fa456b6a050b721868c5d408aad8ae |
| Deskonect-0.4.6-alpha.109-windows-payload.zip | 244894235 | 8afefee6244b45d1ceacc82ca93cd5a7f9abec2ccd6792eb0122b5bd732dc611 |
| Deskonect-Setup-0.4.6-preview.109-x64.exe | 176330928 | d77bd1acc29e1d5bc852e5048f9ab6f98b2e11418bf4261c646f7e9f4bbc1ea5 |
| Deskonect-0.4.6-alpha.109.apk | 85808793 | 42f24b7611a762cec02ca8f30172867307b07f174ef6d2f766dfa05b9ac56969 |
| Deskonect-Android-preview-v2.apk | 85808793 | 42f24b7611a762cec02ca8f30172867307b07f174ef6d2f766dfa05b9ac56969 |
