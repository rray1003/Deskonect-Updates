# Deskonect 版本規範

<!-- 下方區塊是本專案版本的唯一設定來源；發布器會解析它。改功能版本時只改此處，Build 號由發布器分配。 -->
```deskonect-version
version=0.6.2
channel=alpha
historical_build_floor=80
```

## Alpha／Beta 開發期版本規則（2026-11-22 起）

以下新規則優先於下方歷史範例；**所有版本數字與 Build 號皆使用十進位**。

- 正式 1.0.0 前，第一段固定為 `0`。
- 第二段是**重大功能階段**，相當於原本的 MAJOR；重大變更／不相容架構調整經風險與升級路徑評估後遞增，第三段通常歸零。
- 第三段是**相容功能版本**，相當於原本的 MINOR；新增相容功能時遞增，序列是 `0,1,2,...,9,10,11`，**不使用十六進位**。
- `-alpha.<Build>`、`-beta.<Build>` 的 Build 是**除錯／修訂版次**，相當於原本的 PATCH；每一次正式發布都由全部歷史 Tag／Release 取最大 Build + 1，跨 Windows／Android 共用，**十進位、不歸零、不重複**。單純除錯／小幅優化不增加第二、第三段，但仍必須增加 Build；新增功能發布也增加 Build。
- Alpha → Beta 須符合測試與階段驗收條件。正式發布 **1.0.0** 後，恢復標準 MAJOR.MINOR.PATCH 且對外版號不附 Build；Android 內部 versionCode 仍須遞增以維持更新安全性。
- 目前已公開 `0.6.2-alpha.123`，二進位來源 `f4c1091d1308ed7bd5710210e60d45e93a498004`。共同發行版 `v0.6.2-preview.123` 為 Latest，Android 鏡像為 `v0.6.2-android.123`。
- Build 123 已由 Windows 本機完成雙平台發布，詳見 [Build 123 發布報告](docs/ALPHA123_RELEASE_REPORT.md)。

## 版本與建置號

- `version` 採 `X.Y.Z` 十進位格式。Alpha／Beta 的 `0.Y.Z` 中，Y 是重大階段，Z 是相容功能；除錯修訂由尾碼 Build 承擔。到 1.0.0 正式版才恢復標準 SemVer MAJOR.MINOR.PATCH。已發布的版本不得覆寫。
- `channel` 可為 `alpha`、`beta`、`rc` 或 `stable`。開發版顯示為 `<核心版號>-<channel>.<十進位 Build>`；正式 `stable` 對外僅顯示 `1.0.0` 等標準 SemVer，不附 Build 後綴。內部 Build／Android versionCode 仍維持單調遞增。最新公開版本為 0.6.2-alpha.123。
- 每次本機發布從**所有歷史 Release tag（含草稿與相容入口）**及 `historical_build_floor` 取最大 Build，再加一。Build 為跨 Windows／Android 共用、全域唯一且單調遞增的整數；Android `versionCode` 等於 Build，不能重設。`historical_build_floor=80` 是導入本規範前已核實的最大公開 Build／Android versionCode；往後不可調低。
- 目前公開的 Windows 顯示版本和 Android `versionName` 為 `0.6.2-alpha.123`（Windows 安裝器數值型 `AppVersion` 為 `0.6.2.123`，Android `versionCode=123`）。
- 共同 Release 使用 `v0.6.2-preview.123`。Windows 首次安裝程式連網取得同版封裝，離線更新包包含相同程式。
- 從 Build 116 起，Android 鏡像使用 `v<version>-android.<Build>`，固定檔名 `Deskonect-Android-preview-v2.apk`，內容與主 APK 完全相同。舊標籤保留歷史紀錄，僅辨識 0.2.0 標籤的更新器可能需手動升級。

## 發布規則

1. 只在乾淨、已推送的私人 repo `main` 使用 `BUILD_ALL_LOCAL.bat` 或 `tools/local_release.py --target both --publish`。安裝檔在本機建置，GitHub 只儲存來源、執行非安裝檔測試並託管 Release。
2. 發布器先核對歷史最大 Build、Android 簽章與工具；測試、Windows Setup、Android APK 以及兩端身分／版本檢查皆通過後，才上傳草稿。草稿資產的 SHA-256 與本機逐一相符後才公開。任何失敗均不可標示成功，失敗草稿要核查後再處理，既有 tag／資產不得覆寫。
3. GitHub 原始碼變更**不會自行變成使用者裝置上的程式碼**。功能更新仍須本機重建並發布簽章 APK／Windows payload；現有 Windows／Android 更新器能提示、下載、驗證及啟動系統安裝。Android 安裝需使用者授權。只改 GitHub 上的文字或資料，可以更新日後明確做成遠端資料的部分，不能替代二進位程式更新。
4. Windows 的輕量 Setup 在安裝時從同一版公開 Release 下載完整程式封裝並核對 SHA-256；沒有網路或該封裝不可用時，安裝須明確失敗。Android 仍須發行同一金鑰簽署的 APK，不能從網路任意載入未驗證可執行程式碼。
5. 舊 Release 的 tag 保留於 GitHub；撤下舊公開下載前，已把全部舊 Release 標題、時間、說明及資產雜湊歸檔在 `docs/RELEASE_ARCHIVE_PRE_ALPHA82.json`。最新共同 Release 和仍需供舊 Android v2 更新的相容入口維持公開，不得刪除簽章金鑰。

這套規範的驗收與操作證據見 `docs/RELEASE_PROCESS.md`。版本慣例參考 [SemVer 2.0.0](https://semver.org/)。

## 手機版更新日誌

- 每版由 ChatGPT 在發布準備時核對實際變更，親自用繁體中文撰寫一段更新原因，說明使用者遇到的問題或需求及本次更新目的。在公開與私人日誌的版本標題下加入 `- 更新原因：正文`，同步至手機內建日誌。手機直接顯示正文，省略空分類。發布前核對原因與版本逐一對應。
- 手機只保留當期大版本。1.0 前按 0.x 分組，1.0 起按主版號分組。跨大版本時刪除 release_notes.dart 內上一系列的全部日誌，更新 _previousVersion，僅留前一版號供首筆引用。同步調整內建版本上限和測試。GitHub 歷史歸檔另依下節保存。

## 逐版更新日誌（自 Build 82 起）

- 每次**成功發布**都必須留下「新增／優化／除錯／驗證與限制」四段，無變更的類別寫「無」；變更類別應以真實已合併與驗證內容為準，不可依猜測自動分類。
- 私人原始碼與公開下載庫均保存 `CHANGELOG.md`。同一 `major.minor` 系列最新版本放在系列頂部；遇到新的 minor／major 則開新系列，舊系列及每一 Build 紀錄**不可刪除**。較早的歷史版本若只有 Release 原始內容而無逐版變更項目，保留在歸檔且不得虛構。
- 下一版發布前，先準備該 Build 的日誌內容與可重現的驗收結果；兩端成功發布及驗證後才標註「已發布」，並同步私人與公開 `CHANGELOG.md`。目前 `tools/local_release.py` **不會自動同步兩份日誌**，務必在發版檢核表人工確認，未完成前不視為全部交付。
- `docs/POST_BUILD82_AUDIT.md` 記錄剩餘實機驗收、金鑰備份與本機清理限制；只修改日誌或文件不需要重發 Build 82，但任何二進位功能修正都需要新的 Build。
