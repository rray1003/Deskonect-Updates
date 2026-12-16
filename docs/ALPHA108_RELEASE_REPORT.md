# Deskonect 0.4.5-alpha.108 發布報告

### 0.4.5-alpha.108 — 2026-12-17（已發布）

- **新增**　Android 原生子母畫面可手動切換直式與橫式。手機來源預設 9:16，電腦來源預設 16:9，重連時保留選擇。
- **優化**　分開管理鏡頭與螢幕連線，調整熱點及 Wi-Fi 的 ICE 回退流程。Android 收到明確的 RTDB 權杖拒絕時，以同一 UID 重新整理一次。
- **除錯**　預設以 P2P v2 發起連線，避免等待 v3 回覆逾時後重新收集候選。保留 v3 接收與試用。Android 觀看端與被觀看端統一使用媒體音量。
- **限制**　未實測雙機、跨網、熱點、雙流、子母畫面、藍牙音訊、對講、升級或正式帳號操作。連線速度及成功率仍待驗證。

候選 bd7e28d1ad6828b591bcd564d66f28094444eabc。更新鏡頭釋放回歸測試、修正 Ruff 並重建 Graphify 後，以 7e305051447710ef748cc60a3d28f61d46f98568 執行 `cmd /d /c BUILD_ALL_LOCAL.bat --worker`。

Ruff 與 Flutter analyze 通過。獨立 pytest 通過 658 項及 2 項子測試，Flutter test 通過 122 項、略過 2 項。發布器通過 Android 原生檢查、Windows 封裝與煙霧測試、Android v2 簽章及套件識別檢查。本次未部署 Firebase 規則。Windows 安裝程式未提供 Authenticode 簽章。

共同版本 v0.4.5-preview.108 與 Android 相容版本 v0.2.0-android.108 均已公開。GitHub 資產大小及 SHA-256 與本機檔案一致。

| 檔案 | 位元組 | SHA-256 |
|---|---:|---|
| Deskonect-0.4.5-alpha.108-x64.exe | 2647481 | f76420ef07485127b4013d99bc3862e59b4b23c94af0970572f39e2b603c60f1 |
| Deskonect-0.4.5-alpha.108-windows-payload.zip | 244861039 | 88a37a833752116fc9fa56f129f4f8567783a21fb796d8dda67c83753bff2331 |
| Deskonect-Setup-0.4.5-preview.108-x64.exe | 176308945 | 1f486c052b35e4e6bd1f917d180334fb52f789a77a6781a2459bfc58f0ed253a |
| Deskonect-0.4.5-alpha.108.apk | 85481113 | 4ec37d3f2ff65d7d8430b48d0726378ab622ae850d75cc44063d650af1dd70e2 |
| Deskonect-Android-preview-v2.apk | 85481113 | 4ec37d3f2ff65d7d8430b48d0726378ab622ae850d75cc44063d650af1dd70e2 |
