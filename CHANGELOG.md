# Deskonect 版本更新日誌

此檔自 **0.2.0-alpha.82** 起維護每次實際成功發布的內容。依 SemVer 分系列，**同一 minor 系列最新 Build 永遠置頂**；新的 minor／major 另開系列，舊系列不得刪除，移到下方或封存到 `docs/changelog/`（私人來源庫）並保留連結。每個版本固定按「新增／優化／除錯」分類，未做的項目明列「無」。只有兩端安裝檔皆完成發布並核對，才能列為「已發布」；未驗收的功能不得寫成已通過。

## 0.6.x 系列

### 0.6.2-alpha.123 — 2027-01-02（已發布）
- 更新原因：簡化同帳號裝置傳檔，改善背景網頁細節與音訊連續性。
- 新增：傳檔雙方更新後，一端即可發起。Android 可從檔案或相簿多選，Windows 可雙向拖放檔案與資料夾。
- 優化：新背景網頁依觀看設定要求視窗尺寸。長寬各縮半時改用面積取樣，減少細線消失。
- 除錯：程式音訊工作階段掃描改在獨立執行緒進行，降低掃描阻塞音訊讀取的機會。
- 授權範圍：自動接收預設開啟。同帳號已驗證裝置可列出、讀取及新增 Windows「下載」中的檔案。可在 Windows「傳檔」或 Android 設定關閉。Android 只分享系統允許存取的下載項目。
- 驗證與限制：兩端需使用新版傳檔協定。實機跨網、手機檔案提供者、實體喇叭及實際影音服務畫質仍待驗收。

### 0.6.1-alpha.122 — 2027-01-01（已發布）
- 更新原因：觀看 Windows 桌面時也能操作畫面，結束觀看後保留指定程式。
- 新增：Windows 和 Android 觀看端可請求操作，由電腦端逐次授權。支援原生鍵鼠及相容視窗的背景操作，換目標或斷線後需重新授權。
- 優化：同一視窗切換模式時沿用擷取器，停止觀看後閒置 60 秒還原背景視窗與單程式音訊設定。更新 DNP V3.0 顯示和控制通道斷線處理。
- 除錯：修正 Windows 捲動頁面點擊跳位和裝置卡片「更多」選單位置。
- 驗證與限制：部分自繪介面不接受背景操作。新啟動的背景程式留在目前 Windows 桌面，可能另開視窗。雙機、實際音訊輸出與跨網穩定性仍待驗收。

### 0.6.0-alpha.121 — 2027-01-01（已發布）
- 更新原因：讓同帳號裝置直接交換檔案。
- 新增：Windows 與 Android 雙向 P2P 檔案總管。雙方選定裝置與共享資料夾後，可在應用程式內拖曳或複製檔案和資料夾。
- 優化：複製後核對大小與 SHA-256，同名檔案自動加編號。
- 除錯：無。
- 驗證與限制：五個公開資產已核對。請只選專用交換資料夾，對方可讀取內容及新增檔案。重試須從頭複製，跨網及雙機實測待驗收。

## 0.5.x 系列

### 0.5.4-alpha.120 — 2027-01-01（已發布）
- 更新原因：觀看指定程式時，音訊處理可能卡住，導致電腦不再回應新的連線邀請。
- 新增：Windows 與 Android 的程式選擇頁加入「完全背景執行」，選取後僅觀看端收音。新開的獨立背景程式會在切換目標或結束觀看時關閉，未儲存內容會遺失。
- 優化：電腦全螢幕時以獨立桌面啟動支援的程式，背景網頁使用獨立瀏覽器設定檔。單輸出裝置採極低音量，無法保證完全靜音。
- 除錯：修正音訊鎖死、擷取錯誤程序與重新連線後誤收系統聲音的問題。
- 驗證與限制：本機雙平台建置完成，五個公開資產的大小與 SHA-256 均一致。尚未驗收實機升級、跨網、遊戲全螢幕和實際喇叭輸出。

### 0.5.3-alpha.119 — 2027-01-01（已發布）

- 更新原因：實測「觀看指定程式」時發現介面偏雜亂、既有捷徑無法編輯，且單一程式切到「僅觀看端出聲」會完全無聲，單視窗畫面亦有擷取與相容性問題。這次精簡雙端介面、加入既有捷徑編輯與恢復預設、重構個別程式音訊路由並新增閒置副螢幕隔離播放。
- 新增：Windows 與 Android 皆支援編輯既有捷徑（內建與自訂的名稱、網址、圖示字與顏色）及恢復內建預設，遠端僅限修改安全 HTTPS 網址與顯示欄位，本機程式路徑維持僅限電腦端修改。
- 新增：偵測到閒置外接螢幕或系統既有延伸虛擬螢幕時，可切換觀看副螢幕或於閒置副螢幕獨立播放指定程式；單一程式副螢幕播放僅擷取該視窗範圍，若副螢幕已有或出現其他視窗將自動切回單視窗隔離擷取，避免洩露其他畫面，不安裝任何未知驅動。
- 優化：精簡 Android 與 Windows 觀看頁工具列與「捷徑／視窗與螢幕」雙分頁；重構「僅觀看端出聲」為閒置副輸出導向與前置靜音自動校正，避開預設及通訊裝置，其他程式使用該副輸出時即時還原；無法達成完全靜音的單輸出後置混音環境採極低音衰減並誠實標示非完全靜音。
- 除錯：修正「僅觀看端出聲」觸發防爆音保護或遭音訊管線清零導致無聲的問題，修正單視窗擷取黑邊、靜態畫面比對、黑畫面與 UWP 程序解析，並強化切換、失敗與重啟時的音訊與視窗還原。
- 驗證與限制：Windows 本機全套 pytest 774 項通過、1 項跳過、2 項子測試通過、1 項警告。指定五檔另跑 69 項通過。Python 語法、Ruff、Flutter 分析通過，Flutter 測試 160 項通過、2 項跳過。Android Kotlin、Manifest 與 v2 簽章核對通過，lint 0 錯誤、22 警告。Windows 封裝啟動測試與兩款 Inno Setup 建置通過，未簽署 Authenticode。五個公開檔案重新下載後大小與 SHA-256 均符合本機清單，兩份 APK 逐位元組相同。Windows x64 AudioPolicyConfig 副輸出導向、單輸出前置／後置混音校正、外接或延伸虛擬副螢幕的 DXGI 視窗裁切與遮擋隔離、全螢幕遊戲焦點、最小化 GPU 影片擷取、硬體 DRM 保護內容、藍牙媒體路由、跨網長連線與 Windows／Android 實機升級均未驗收。維持零額外付費、DNP V3.0 與預設停用中繼。

### 0.5.2-alpha.118 — 2027-01-01（已發布）

- 更新原因：有時只想遠端觀看電腦上的單一影音程式（如 Netflix、Disney+、YouTube、Bilibili、動畫瘋），且希望電腦端最小化或正在全螢幕時也不干擾原本操作，並能自由控制聲音只在觀看端或兩邊同時播放。這次新增「觀看指定程式」模式與三段式個別程式音訊路由。
- 新增：Windows 與 Android 觀看端皆可從「觀看指定程式」面板切換單一視窗或點選彩色字標捷徑（內建 Netflix、Disney+、YouTube、Bilibili、動畫瘋，亦可自訂 HTTPS 網站捷徑）；電腦正在全螢幕或無邊框視窗化全螢幕時會靜默啟動不搶焦點，視窗最小化時仍可持續背景擷取，視窗關閉後自動切回桌面。
- 新增：支援三種聲音輸出模式（關閉／僅觀看端／兩邊都有），單一程式模式下使用 Windows WASAPI 單一程序音訊擷取與 -120 dB 靜音恢復機制，讓被觀看電腦的其他程式仍保有正常聲音，無須安裝虛擬音效驅動；兩端仍維持一般媒體音訊路由（不切換藍牙通話模式）。
- 優化：強化 Windows 64 位元視窗控制代碼與 COM 啟動物件生命週期管理，新增音訊失敗時自動同步面板狀態，以及遠端聲音切換記憶上次啟用的輸出模式（僅觀看端／兩邊都有）。
- 除錯：修正啟動視窗還原位置與最小化背景停放順序、補齊 CoreAudio 音訊格式自動轉換重試與弱參考清理。
- 驗證與限制：Windows pytest 767 項通過、1 項跳過，另有 2 項子測試通過與 1 項警告。Flutter 159 項通過、2 項跳過。Android release lint 0 錯誤、22 警告。公開五檔下載後大小及 SHA-256 均符合本機清單，兩份 APK 逐位元組相同。Windows 安裝檔未簽署 Authenticode。依 2026-12-15 常態授權略過雙機與實機驗收。Windows x64 全螢幕遊戲焦點、最小化 GPU 影片擷取、WASAPI 程序隔離與靜音復原、藍牙媒體路由、跨網長連線及兩端升級均未實測。網站捷徑不保證可擷取 DRM 保護內容。

### 0.5.1-alpha.117 — 2026-12-31（已發布）

- 更新原因：觀看遠端電腦桌面時，右上角按鈕不會自動轉為橫向全螢幕並收起介面，且高解析度桌面色彩轉換與排程會拉低畫面幀率。這次改為一鍵切換橫向沉浸全螢幕並以滑動手勢叫出控制列，同時大幅提升遠端桌面串流幀率與穩定度。
- 新增：觀看頁右上角按鈕改為橫向沉浸全螢幕並自動收起所有介面，僅在垂直滑動手勢時叫出或收起控制列；Windows 遠端桌面視窗亦同步支援全螢幕手勢切換介面。
- 優化：遠端電腦桌面改用高速色彩與縮放轉換、獨立高精準度排程與專屬硬體／多執行緒 H.264 編碼管線，支援 Windows 11 HDR 桌面擷取並於 Android 觀看頁請求高螢幕更新率。
- 除錯：修正 Windows DXGI 在僅滑鼠游標移動時回傳空資源導致退回慢速擷取的問題，以及部分 H.264 編碼器參數與首幀探測相容性。
- 驗證與限制：pytest 754 項通過、1 項跳過，另有 2 項子測試通過及 1 項棄用警告。Flutter 155 項通過、2 項跳過。介面補測 23 項通過，不累加。五檔大小與 SHA-256 均與本機及驗證清單相符，兩份 APK 逐位元組一致。依常態授權略過實機 DXGI／HDR／NVENC／AMF／QSV／GDI、Android 120 Hz 更新率、雙機跨網長時間穩定性與升級驗收。60–120 FPS 為目標，實際提升幅度未量測。Windows 無 Authenticode 簽章。

### 0.5.0-alpha.116 — 2026-12-30（已發布）

- 更新原因：先前點選遠端電腦的「桌面」按鈕，無法直接跨網觀看 Windows 桌面。這次將桌面觀看接入 DNP V3.0。
- 新增：Windows 和 Android 均可觀看已授權的遠端 Windows 桌面。主機可控制觀看權限，系統播放收音預設關閉。
- 優化：移除桌面串流的 30 分鐘時限，優先使用 DXGI 擷取和硬體 H.264 編碼，重用靜止畫面並擴大封包重傳視窗。
- 除錯：修正 Android 鏡像沿用舊版標籤的問題。此版使用 `v0.5.0-android.116`，只辨識舊標籤的客戶端可能需手動安裝 APK。
- 驗證與限制：Windows 與 Android 版本均為 `0.5.0-alpha.116`，五個公開檔案的大小與 SHA-256 均已核對。未進行雙機、跨網、長時間串流或實機升級驗收。1080p 120 FPS 是效能目標，實際表現仍待測量。

## 0.4.x 系列

### 0.4.8-alpha.115 — 2026-12-21（已發布）
- 更新原因：切換網路或同時使用多張網卡時，開啟遠端鏡頭可能要等很久。這次讓裝置更早嘗試可用的連線，也修正手機更新日誌展開後內文顯示異常的問題。
- 新增：無。
- 優化：Windows 和 Android 取得可用位址後可提早開始連線，並保留完整重試機制。
- 除錯：修正 Android 更新日誌的展開狀態與內文捲動位置互相干擾的問題。
- 驗證與限制：發布流程 Python 通過 732 項、跳過 9 項。另執行 `python -m pytest -q -rs -p no:cacheprovider tests/test_responsive_ui.py tests/test_camera_startup_latency.py tests/test_connection_history.py`，23 項通過。Flutter 通過 151 項，跳過 2 項正式環境測試。尚未實機驗收跨網連線與升級，無法保證 5 秒內顯示第一幀。

### 0.4.8-alpha.114 — 2026-12-21（已發布）
- 更新原因：當多台裝置互相連線時，很難回想自己曾嘗試連到哪台裝置，或是哪台裝置連進手機。現在可以自行開啟紀錄，分開查看兩種活動。
- 新增：Android 可分頁查看主動連線嘗試與接收紀錄，顯示裝置名稱及螢幕或鏡頭。預設不儲存紀錄。
- 優化：手機更新日誌以繁體中文說明每版更新原因，只保留目前大版本的紀錄，並隱藏空白分類。
- 除錯：無。
- 驗證與限制：Python 739 項通過，Flutter 147 項通過，略過正式環境鏡頭喚醒與即時傳輸兩項測試。Ruff、Flutter analyze、Android 原生編譯與 release lint、Windows 三項啟動測試及 APK 簽章驗證均通過。兩個發布入口共五個檔案的大小及 SHA-256 均與本機相符。尚未實機驗收雙端升級、連線紀錄與跨網串流。Windows 安裝程式需要連網，未提供 Authenticode 簽章。

### 0.4.7-alpha.113 — 2026-12-20（已發布）

- 新增：Windows 連線紀錄會列出連線成功或失敗時，傳輸層收到的各類候選位址數量與等待時間，不記錄實際位址。
- 優化：若主機的第一份回覆沒有位址，Windows 會在前兩秒更頻繁地查詢後續位址。
- 除錯：修正 Windows 觀看端在影像、音訊及資料共用通道時，可能忽略音訊或資料區段所附位址，導致收到回覆卻連不上的問題。

### 0.4.7-alpha.112 — 2026-12-20（已發布）

- 新增：無。
- 優化：Windows 驗證攝影機邀請後，同步啟動鏡頭與協商連線，縮短等待無回應網卡的時間，並保留完整重試。
- 除錯：電腦連手機時，Windows 不再因手機尚未回傳候選位址就優先嘗試純區網連線。Android 主機會短暫等候可用位址，隨第一份已簽署的回覆送出，後續位址仍會繼續交換。

### 0.4.7-alpha.111 — 2026-12-19（已發布）

- 新增：無。
- 優化：等待回覆超過 6 秒時顯示提示。Android 查詢邀請和裝置清單時，首次逾時會立即重查。
- 除錯：Windows 與 Android 主機收到重試通知後會重新查詢攝影機邀請，仍須驗證裝置、邀請與分享授權。舊分享工作階段的查詢結果無法授權新工作階段。

### 0.4.7-alpha.110 — 2026-12-19（已發布）

- 新增：觀看螢幕時可獨立開啟系統音訊，預設關閉。支援 Windows 區域網路與 Android 10 以上的 MediaProjection，JPEG 預覽不支援。
- 優化：攝影機和按住對講只收麥克風，播放使用媒體音量。對講時暫停攝影機音訊回放。
- 除錯：舊系統音訊授權不再視為麥克風授權，排除已知混音端點以降低回授風險。Windows 登入回呼會先讀完長度受限的請求內容，再回覆來源錯誤。

### 0.4.6-alpha.109 — 2026-12-17（已發布）

- **新增**　Windows 和 Android 可透過 V3 觀看已授權的 Android 螢幕串流與 JPEG 預覽。兩端在程式執行期間記住最近 10 分鐘內最多 32 筆成功路徑。
- **優化**　預設啟用 V3，提早傳送 ICE 候選，改善網路路徑輪替、同帳號權杖更新與短暫斷線復原。首幀計時包含自動重試。
- **除錯**　驗證候選與簽章，避免已確認支援 V3 的裝置因連線錯誤降級。Android 鏡頭遭占用時顯示等待狀態，釋放後重試，避免重複開啟鏡頭。
- **驗證與限制**　自動化測試與封裝檢查通過。未實測雙機、跨網、鏡頭搶占、PiP、對講、升級或正式帳號操作。連線速度與成功率待實測。

### 0.4.5-alpha.108 — 2026-12-17（已發布）

- **新增**　Android 原生子母畫面可手動切換直式與橫式。手機來源預設 9:16，電腦來源預設 16:9，重連時保留選擇。
- **優化**　分開管理鏡頭與螢幕連線，調整熱點及 Wi-Fi 的 ICE 回退流程。Android 收到明確的 RTDB 權杖拒絕時，以同一 UID 重新整理一次。
- **除錯**　預設以 P2P v2 發起連線，避免等待 v3 回覆逾時後重新收集候選。保留 v3 接收與試用。Android 觀看端與被觀看端統一使用媒體音量。
- **限制**　未實測雙機、跨網、熱點、雙流、子母畫面、藍牙音訊、對講、升級或正式帳號操作。連線速度及成功率仍待驗證。

### 0.4.4-alpha.107 — 2026-12-16（已發布）

共同版本 v0.4.4-preview.107 與 Android 相容版本 v0.2.0-android.107 已公開。

- **新增**　兩端攝影機連線預設嘗試 P2P v3，逐筆驗證簽署的 ICE 候選。Android 可先送出精簡 SDP，Windows 仍先收集完整本機候選。
- **優化**　主機直接監聽邀請清單。Android 即時監聽失效且 REST 可用時，每 5 秒查詢一次。
- **除錯**　v3 驗證失敗或對端不相容時回退至簽署的 v2。延長舊版回答等待時間，拒絕含換行的 ICE 候選。
- **限制**　未實測雙機串流、跨網延遲、PiP、對講、實機升級及正式帳號操作。未啟用 FCM 或付費服務。

### 0.4.3-alpha.106 — 2026-12-15（已發布）

共同版本 v0.4.3-preview.106 與 Android 相容版本 v0.2.0-android.106 已公開。

- **新增**　Android 觀看控制列預設收合，可點按或上下滑動把手。兩端可確認移除單一裝置，該裝置重新手動登入 Google 即可恢復。連線診斷會隱去識別資訊，Android 支援複製。
- **優化**　RTDB 遇到限流時共用冷卻時間，依雲端、ICE 或媒體錯誤調整重試。背景服務檢查版本，Windows 閒置舊代理可交棒。維持免費 STUN，中繼預設關閉。
- **除錯**　區分 ICE 連通與收到首幀，減少限流期間重複喚醒及背景服務版本不符的問題。
- **驗證與限制**　雙平台建置、RTDB 模擬器 30 項檢查與資產雜湊核對通過。舊版可能仍顯示已移除裝置，請兩端一起更新。實機升級、跨網、PiP、對講與正式環境同帳號操作尚未驗收。

### 0.4.2-alpha.105 — 2026-12-13（已發布）

共同版本 `v0.4.2-preview.105` 與 Android 相容版本 `v0.2.0-android.105` 已公開。

- **新增**　雙平台提供十套明暗配色預覽與攝影機浮動控制區。Android 新增裝置分類與連線快捷入口。
- **優化**　調整連線等待時間與重試流程。Android 前景查詢頻率提高，可能增加網路用量。
- **除錯**　修正時鐘偏差可能造成的邀請遺漏，改善 Android 未顯示首幀或畫面停滯時的復原流程。

雙平台通過發布器必要檢查。本版未另做實機、效能或 UI 驗收。

### 0.4.1-alpha.104 — 2026-12-08（已發布）

**狀態：** 共同 `v0.4.1-preview.104` 為 latest，Android 相容 `v0.2.0-android.104` 同時公開。

**新增**
- GPU 既有診斷新增 Windows PDH/DXGI 只讀採樣；無可靠的本程序引擎值或裝置名稱不唯一時顯示未知。不是整卡利用率或 CUDA 核心忙碌率。新增 H.264 編碼器內部耗時與碼率遙測、攝影機讀取及夜視階段時間；Android 將既有診斷資訊收合。

**優化**
- 匯入 Gemini Neon v19 的正式 V4 多尺度／高階 CUDA 品質候選；CPU 色度兩通道可並行處理、攝影機單影格預讀、品質守門場景遲滯。未證明各級畫質收益或 RTX 5090 實測達標。
- Windows 高解析度嘗試 MJPG 擷取，保留實收解析度及 FPS 限制，不宣稱支援 4K；既有 H.264 頻寬回饋與碼率上限保持不變。
- 連線狀態事件等待與階段記錄；保留原本 45 秒健康 SSE、5 秒不健康 SSE、300 秒配額限制，避免加倍背景流量。

**除錯**
- Android 截圖預覽首幀以實際解碼與 post-frame callback 判定，取消殘留超時提示。
- Windows 手機螢幕觀看保留正常 RTP，無首幀時可交替使用另一次簽署的純 SCTP JPEG 預覽相容路徑；必須通過既有來源端授權，不能啟動未授權的系統投影／預覽。每次最多一個 JPEG 解碼工作。
- 修正 CPU executor 鎖內釋放、真正的串行／並行對照、GPU 遙測誤標及模糊比對；更新受改動的首幀、超時回歸條件，保留進階診斷中的原始計時。

**驗證與限制**
- 正式 `cmd /d /c BUILD_ALL_LOCAL.bat --worker`（含 --publish）成功，二進位來源 `db6224a94fba6b2c11862294d77809af55282ade`。正式 pytest：625 passed, 1 warning, 2 subtests passed in 84.44s (0:01:24)；Ruff、pip check、Flutter analyze、108 Flutter tests（2 live opt-in skipped）、Kotlin／Manifest／release lint 通過（0 errors、21 warnings）。frozen CUDA／OpenCL、Intel 強度限制、撤銷授權 CPU 回退、GPU UI 控制項 smoke、H264／VP8 合成影音與真實 RTDB 簽署 signaling 通過。本機 Windows 103→候選104 離線升級與安裝後 smoke 通過，身分檔雜湊保持一致。
- 使用者於揭露缺口後指示跳過 Android／第二台 Windows 實機驗收，再明確要求建置並發布。Android 首幀／轉圈、Windows 觀看手機正常／相容路徑、PiP、實體遠端操作授權、真實攝影機讀取與 CPU 並行降噪、收音對講、跨網畫質／FPS／延遲、Android／HyperOS 安裝升級及 App 內自動更新仍未驗收。Windows 人工視覺／新版診斷 UI 未完成；computer-use 兩次無法啟用候選視窗，不能將不可靠畫面算作驗收。Windows 安裝包與 EXE 無 Authenticode。
- 完整下載與 SHA-256 見 [Build 104 發布報告](docs/ALPHA104_RELEASE_REPORT.md)。保留歷史版本、授權及零額外費用要求，獨立實驗不打包。

### 0.4.1-alpha.103 — 2026-12-08（已發布）

**狀態：** 共同 `v0.4.1-preview.103` 為 latest，Android v2 相容 `v0.2.0-android.103` 同時公開。

**新增**
- 無獨立新功能。

**優化**
- Windows H.264 攝影機發送依真實影格尺寸及接收端回饋限制碼率上限：360p/480p 3、720p 6、1080p 8、1440p 10、2160p 12 Mbps；普通及增強影像皆適用。不是最低碼率或實際吞吐承諾；保留原 VP8、音訊及低速回退。
- Windows 觀看影像改 bicubic 縮放，保留填滿／完整畫面幾何，需實測縮放負荷。

**除錯**
- RTDB 明確 token 拒絕時同帳號有界更新並重試一次；模糊／規則拒絕不盲目重試；不重建取消或過期邀請，不覆寫既有回覆。
- Windows ICE 預設恢復 BALANCED，MAX_BUNDLE 保留顯式選用；先建立 video transport 再 SCTP，初始化失敗關閉 peer；有界喚醒重試及去識別化連線狀態。
- 整合 PR #7/#8 原始碼差異，處理共用 viewer 檔案，更新舊 ICE 及原本僅限手機的喚醒來源測試，新增帳號一致性、拒絕重試上限及回覆冪等回歸測試。

- 真實 signaling 驗證工具改用獨立臨時主機及裝置 ID，避免與已安裝主機的邀請收件匣互相干擾；結束清除臨時紀錄，不改產品執行邏輯。

**驗證與限制**
- 正式本機入口 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 退出碼 0，包含 --publish，未使用 Actions 建置。來源 `671ffea2b2e2810007ffdcd16b7c30d2d545787b`。
- 正式重跑 Python 613 passed、1 skipped、2 subtests passed（57.46 秒）；同 SHA 預建置 614 passed、2 subtests passed。保留 1 則 Starlette 棄用警告，不將跳過項目算通過。
- 全追蹤 Python 語法、Ruff、pip check、Flutter analyze 通過；Flutter 107 passed、2 live opt-in skipped。Kotlin／Manifest／release lint 通過（0 errors、21 warnings）。
- H264／VP8 真實合成 1280×720 loopback 各收 12 video＋12 audio；H264 REMB 2／5／5 Mbps 通過。真實 Python／Dart RTDB 雙向簽署 offer／answer、重複回覆拒絕及清理連續兩次通過；不是實體裝置媒體驗收。
- 正式 frozen EXE 的 RTX 4060 六種與 Intel UHD 三種選擇，各 24 張 720p 合成影格實際 CUDA／OpenCL 運算通過；Intel Balanced 拒絕、授權撤銷後 CPU 回退與 GPU UI 控制項通過。未更動使用者授權。
- 五個公開資產 SHA-256／大小與本機相符，獨立重算雜湊及 ZIP／APK CRC 通過；五條下載 HEAD 200。共同 Release 為 latest，固定相容 APK 與主要 APK 位元相同，全部舊 tag 保留。
- Android 原 v2 簽章／Package ID、Windows AppId、大小門檻及更新入口保留。Windows payload 244734280 bytes，低於原 250000000 bytes 上限；APK 85251021 bytes。
- 使用者於揭露限制後明確同意發布；兩台受影響 PC 雙向、手機到 Windows、真實首幀、畫質 A/B、FPS／延遲、長時間跨網、實體 Android／HyperOS、安裝／升級與 App 內更新仍未驗收。Windows 無 Authenticode。不宣稱 4K／144 FPS 或完整產品驗收通過。
- 完整來源、環境、下載與 SHA-256 見 [Build 103 發布報告](docs/ALPHA103_RELEASE_REPORT.md)。

### 0.4.1-alpha.102 — 2026-12-07（已發布）

**狀態：** Windows／Android 由 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 本機正式流程重建並公開發布，退出碼 0。來源 `6322f581f709d017527defc9063e2cdd0b81a483`；共同 `v0.4.1-preview.102` 為 latest，舊 Android `v0.2.0-android.102` 同時公開。

**新增**
- 正式產品 package 納入指定 GPU V4、本機授權開關與 CPU／Auto／Eco／Conservative／Balanced／Detail／Ultra；觀看設定回報實際運算裝置、後端、授權、強度、處理容量、接收 FPS 與協商編碼，無可靠 GPU 利用率時顯示未知。

**優化**
- PR #6 的 Windows 響應式裝置卡、搜尋／分類、長頁捲動、工具列換行及雙平台核准十套配色；GPU 設定資訊隨寬度換行與可捲動。狀態更新不重建未改變的強度按鈕，保留焦點。
- per-sender H264 增強影像依接收端回饋上限 6 Mbps；保留起始碼率、低速／不支援回退、原 VP8 及音訊。

**除錯**
- ICE、DTLS、信令未回覆與逾時不再因有音訊 sender 而被誤判為音訊不相容；僅具明確 audio 媒體協商證據才採純影像相容重連。
- Intel 內顯最高 Conservative 的 UI/session/processor 守門；手動模式八秒觀察、處理容量嚴格低於 20 FPS 才降級，保留所有原有功能。
- 補齊 CuPy 動態原生模組及標準庫，封裝驗證須真正匯入 GPU runtime 與建立 UI 控制項；原有大小與原簽章門檻保留。

**驗證**
- 正式流程：所有追蹤 Python 語法／全庫 Ruff／pip check、581 pytest＋2 subtests（58.08 秒）、Flutter analyze 0 issues／107 tests（2 live opt-in skipped）、Kotlin／Manifest／lintRelease（0 errors、21 warnings）、clean PyInstaller／四 EXE smoke、兩種 Setup／payload、原簽章 APK 全部通過。保留 1 個 Starlette 棄用警告與 CUDA_PATH 警告，不掩蓋警告。
- Frozen RTX 4060 六種與 Intel UHD 三種選擇實際運算、Intel Balanced 鎖定、撤銷回退 CPU 全通過。三個 Windows app/CLI/agent PYZ 核對正式 GPU／編碼／狀態模組與 exact V4 SOURCE；三個 Android ABI 均含 GPU 控制／狀態與 processing 協定。Payload 244718370 bytes，低於既有 250000000 bytes 門檻，無 experiments 內容。
- Android 保留原 v2 憑證、Package ID，versionCode 102、versionName 0.4.1-alpha.102；主要／固定相容 APK 位元相同。五項草稿及公開 digest／大小與本機一致，獨立 SHA-256、ZIP/APK CRC 通過，五條下載網址 HTTP 200。Windows AppId 及原更新入口保留。
- 私人與公開日誌同步，完整 SHA-256、來源、下載與證據見 [Build 102 發布報告](docs/ALPHA102_RELEASE_REPORT.md)。日誌 local-release-20261207-051204.log；本機 dist/build-102-verified.json。

**限制**
- 使用者在已知先前實機缺口下明確指定 0.4.1-alpha.102 建置及發布；實體 Android／HyperOS、實際相機跨網首幀、持續畫質／FPS、PiP／背景／音訊硬體、雙觀看者、安裝與 App 內升級仍未驗收。未宣稱五秒／十秒、4K／144 FPS 或完整 V4 品質／壓力矩陣達標。
- Windows 無 Authenticode；無可靠 GPU 利用率時顯示未知。保留本機 GPU opt-in、Intel Conservative 上限、手動嚴格低於 20 FPS 降級、原畫質／音訊與授權。未新增付費服務。
- 建置及測試全部本機執行。版本提交觸發的 GitHub 自動 Dependabot graph 作業 47702373891 已取消，不停用安全設定；未使用 Actions 建置安裝檔。


### 0.4.0-alpha.101 — 2026-12-07（已發布）

**狀態：** Windows／Android 已以 `cmd /d /c BUILD_ALL_LOCAL.bat --worker` 本機建置並共同發布，退出碼 0。實際來源 `a2aae326dbd634daf06f6d2843dd7d467fe5fc53`，包含指定交付來源與本輪實驗 Ruff 修復／發布驗收文件。共同 `v0.4.0-preview.101` 為 latest，舊 Android `v0.2.0-android.101` 同時公開。以 Build 100 實際來源 `ed39fed9989ed0bc8d2da4024c37baede7d3a723` 比對指定交付 `488d659704d8703ae1f88a88ba85344a45dff84b`，共 102 筆提交／139 個變更檔案，91 個位於獨立 `experiments/night_gpu/`。此輪發布正式產品更新；依使用者重新判定，連線初始化、ICE 傳輸、夜視處理與觀看介面生命週期屬重大功能階段升級，核心升至 0.4.0，第三段歸零；原有升級相容性不變。Build 101 由歷史 Tag／Release 自動分配；公開發布不代表實機驗收通過。

**新增**
- Windows／Android 攝影機觀看在實際首幀呈現前顯示連線進度動畫及階段；Android 顯示 ICE、雲端信令及首幀耗時，超過十秒顯示備援流程提醒，不把 SDP 或 ICE 連通冒稱畫面成功。
- Windows WebRTC 相機與本機診斷加入有品質比較、速度門檻、定期稽核和失敗回退的低光候選引擎；原本已支援的引擎選擇仍保留。

**優化**
- Android 已簽署 SDP 的候選收集快速路徑、相容的 relay-only 意圖及既有 TURN 備援；Windows BUNDLE 合併 ICE transport，對不支援 BUNDLE 的舊邀請保留相容路徑。
- 重疊已授權相機準備與 SDP 設定、renderer 與 TURN 設定、Windows DPAPI 身分與 ICE 工作；每輪有效邀請重用新鮮目錄查詢但逐一驗證簽名；主動連線初期最多 2.5 秒使用 250 ms 回覆查詢，之後回到 800 ms；過期清理仍定期執行。不增加待機高頻輪詢，不新增付費服務。
- Windows 黑白／綠色夜視獨立亮度濾波、全彩來源細節恢復與浮點候選；CPU 分塊／平面並行及可用 OpenCV OpenCL 路徑依校準和數值門檻選擇，失敗回退。沒有 RTX 5090 或新 CUDA V4 產品支援聲明。

**除錯**
- 本輪未新增編碼器或改變協商編碼、解析度／FPS 目標；編碼與實際媒體品質仍待真機回歸。
- Android 觀看 Windows 攝影機的畫質切換改以已簽署的新邀請重新連線，區分請求與實收解析度；保留 Android 鏡頭快速切換。
- 修正實際繪製首幀前提早結束進度、renderer 並行初始化部分失敗及夜視歷史／色彩細節保護；整理正式產品例外邊界與匯入格式，保留品質稽核失敗時回退。
- 同步版本、安裝器、更新入口及版本回歸測試；維持原 Android v2 簽章、Package ID、Windows AppId 和使用者資料。

**驗證**
- 正式流程：Python 語法／全庫 Ruff／pip check、505 pytest＋2 subtests（53.60 秒）、Flutter analyze 0 issues／90 tests（另 2 live opt-in skipped）、Kotlin／Manifest／lintRelease（0 errors、21 warnings）、clean PyInstaller／四 EXE smoke、兩種 Setup／payload ZIP、原簽章 APK 與版本檢查全部通過。1 個 Starlette 棄用警告保留。
- 五項草稿／公開資產 digest、大小與本機相符；獨立重算 SHA-256、ZIP/APK CRC 通過；五條下載網址 HTTP 200。四 EXE 模組與 payload 無獨立 night_gpu 實驗。Android versionCode 101，versionName 0.4.0-alpha.101；Package ID、Windows AppId、原 v2 憑證保持不變，主要／相容 APK 位元相同。
- 完整測試、限制、下載及 SHA-256 見 [Build 101 發布報告](docs/ALPHA101_RELEASE_REPORT.md)。日誌 `local-release-20261207-033449.log`；本機清單 `dist/build-101-verified.json`。未使用 GitHub Actions 建置或觸發 workflow。

**限制**
- 使用者於 2026-12-07 知悉 ADB 無實體手機後明確指示跳過實機驗收並繼續發布；以下實機門檻均保留為未驗收，不宣稱達成五秒／十秒或品質與成功率不退步。原驗收規範按 `docs/CAMERA_5_SECOND_CONNECTION_2026-12-05.md`、`docs/CAMERA_CONNECTION_FAST_PATH_2026-12-05.md` 及 `docs/CAMERA_QUALITY_GATE_2026-12-05.md` 保留待驗收項目：雙平台實機第一可視影格、正常情境約五秒／不超過十秒、成功率及原功能不退步；Windows 實際相機／編碼／WebRTC 持續畫質與 FPS、移動人物、暗部、色彩及稽核負載。離線處理容量、模擬計時不是串流實測；本次依最新明確指示發布，不代表實機驗收通過。
- `experiments/night_gpu/` 的凍結 CPU/V2、CUDA/OpenCL V3/V4、硬體量測、私人素材、遊戲測試及依賴均保持獨立，禁止整合或打包。V4 第二輪實體複驗見 `experiments/night_gpu/V4_RETEST_REPORT.md`：GPU-001 已通過實體修復複驗，惟 Auto 長時恢復、極暗畫質及實際遊戲等門檻未完整通過，整體仍 NOT ACCEPTED；不納入正式產品。
- 保留零額外費用、簽名信令及授權、原解析度／幀率目標、對講、PiP、背景接聽及舊版升級路徑；不因效能目標降低安全、畫質或功能。




## 0.3.x 系列

### 0.3.4-alpha.100 — 2026-12-04（已發布）

**狀態：** Windows／Android 已由本機正式流程共同建置並公開發布；來源 `ed39fed9989ed0bc8d2da4024c37baede7d3a723`，發布器核對全部歷史 Tag／Release 後分配十進位 Build 100。使用者於知悉真機缺口後追加指示發布；下列真機項目仍未驗收，不標記為通過。

**新增**
- 無獨立新功能；新增裝置接聽狀態判斷及回歸測試以修正既有功能。

**優化**
- 手動刷新、返回前景與切換裝置頁時強制查詢，正常列表刷新快取縮短為 45 秒；無人使用時維持既有心跳，避免增加固定高頻輪詢。
- Android／Windows 在既有已簽章的手機連線邀請等待期間，最多補發兩次 RTDB 喚醒提示，不在無觀看者時增加流量。Windows 保留有限喚醒工作的參照，連線收到回覆或結束時取消並回收。
- 暫時性 Firebase 查詢故障不直接切斷已授權觀看；連續三次查詢失敗則停止，仍保留原有會話上限和明確撤銷的處理。

**除錯**
- Android 裝置清單區分本機接聽、已回報在線、曾啟用但狀態待確認與未收到回報，不再把過期心跳等同「未分享」。
- 原生前景攝影機服務實際成功進入 foreground 後才發布接聽狀態；回到前景時二次確認服務是否失去，並重新檢查登入／分享生命週期、使用者停止及 Activity 狀態後才嘗試恢復。
- 本機狀態寫入與列表讀取分開；舊登入世代或裝置 ID 的排隊同步不得執行，短暫雲端狀態寫入錯誤不應停止本機接聽。
- 修正列表快取來源回歸測試的過時字串；增加三位數十進位 Build、原生服務確認及有限喚醒任務清理的來源／版本測試。

**驗證與限制**
- `BUILD_ALL_LOCAL.bat --worker` 正式流程通過 pip check、全部追蹤 Python 語法、全專案 Ruff、460 項 pytest／2 subtests、Flutter analyze、84 項 Flutter 測試（2 項 opt-in live 預設跳過）、Kotlin／Manifest／lintRelease、四個 Windows EXE smoke、線上／離線 Setup、Payload ZIP、原簽章 APK 與五項草稿資產 SHA-256 核對。先前同日已另行補跑兩項真實 Firebase 信令測試通過，兩次來源僅文件不同。
- Lint 0 errors／21 warnings；保留 Starlette、Kotlin／Gradle 等棄用與實驗設定警告，未降低檢查。正式日誌 `local-release-20261204-023238.log`；本機清單 `dist/build-100-verified.json`。
- APK 保留 Package ID `app.deskonect.deskonect_android.v2`、原憑證 SHA-256 `4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`、versionCode 100、versionName `0.3.4-alpha.100`；主要／相容 APK 位元相同。
- 共同 `v0.3.4-preview.100` 與舊 Android `v0.2.0-android.100` 均公開，前者為 GitHub latest；五項公開資產 digest／大小與本機相符，獨立 SHA-256／ZIP/APK CRC 通過，五條下載網址 HTTP 200。
- SHA-256 `Deskonect-0.3.4-alpha.100-x64.exe`：`0bf8edfa6123ee091da23ecce377973643e712ea0fa3a1527cf84d03ec7a7435`。
- SHA-256 `Deskonect-0.3.4-alpha.100-windows-payload.zip`：`2b020d234fbc3fa431561f6cdeafecef64dd4e4dc2c6d018eeadd0dd29d4d91b`。
- SHA-256 `Deskonect-Setup-0.3.4-preview.100-x64.exe`：`5329e5bcca2d45465de6cb6a5b337fa6d21f6d72abb08ebc7f76689d6524738d`。
- SHA-256 `Deskonect-0.3.4-alpha.100.apk`：`4d3e02c8cadfe9641b00770fd07ba700157a705a7eff4dd40f087ff8e43b4f1d`。
- SHA-256 `Deskonect-Android-preview-v2.apk`：`4d3e02c8cadfe9641b00770fd07ba700157a705a7eff4dd40f087ff8e43b4f1d`。
- **真機未驗收：** 兩台 Android／HyperOS 與 Windows 跨網媒體、前背景接聽及 FGS／雲端一致性、RTDB 中斷時既有串流、明確撤銷、硬體釋放、登入／裝置切換、PiP／收音／對講／螢幕分享／遠端操作／外觀、三位數 Build 安裝與自動更新。使用者本輪無法提供必要實體裝置；不將編譯或信令測試當成實機驗收。
- Windows 安裝器未簽 Authenticode；跨網仍受 NAT 與零額外費用限制。不繞過 Android 權限／同意／背景限制，不更換 v2 簽章或 Package ID，不清除資料、不刪減功能、不新增付費服務。
- [完整發布報告](docs/ALPHA100_RELEASE_REPORT.md) · [Windows／Android Build 100](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.4-preview.100) · [舊 Android v2 相容入口](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.100)


### 0.3.4-alpha.99 — 2026-11-30（已發布）

**狀態：** Windows／Android 已由本機正式流程共同建置並公開發布；實際建置來源 `12a4bf5a35287a13d60b9199096054b1919eda62`，發布器核對歷史 Tag／Release 後分配 Build 99。

**新增**
- Android 遠端操作請求使用獨立高重要性通知頻道，支援系統 heads-up 畫面彈出提醒，並提供通知頻道設定快捷入口；仍須裝置主人查看、明確同意或拒絕，沒有自動批准、強制覆蓋或全螢幕 Intent。

**優化**
- Android 手機螢幕 JPEG 預覽採獨立影像子樹更新，不再逐幀重建整個觀看頁；使用封包視圖減少重複複製，保留影像完整性、512 KiB 上限和既有設定。
- 重用最多兩個按需工作的 JPEG 編碼執行緒，使用無積壓佇列並於閒置時退場，釋放硬體 Buffer、Bitmap 和縮放影像；保留一次 OEM 編碼器停滯時的復原空間。
- 不降低原有攝影機目標 30 FPS、JPEG 品質 52、960 px 預覽長邊、控制／觀看預覽節奏或可選畫質；不新增付費服務。

**除錯**
- 原生 PiP 依有效的遠端解碼影格或 JPEG 尺寸計算比例，直式來源以直式視窗呈現、橫式來源以橫式呈現；首幀未就緒時暫緩進入，重新連線時清除舊尺寸，等比例畫質變化避免重複縮放；修正相同比例更新造成進行中的原生 PiP 啟用結果失效的競態，並新增來源回歸檢查。
- 同步 Python、Flutter、Windows 安裝器、預設 build-info、版號及升級相容性測試；保留 Windows 獨立觀看視窗與 Android v2 原簽章和更新入口。

**驗證與限制**
- `BUILD_ALL_LOCAL.bat --worker` 正式流程通過 Python 語法、Ruff、pip check、450 項 pytest（另 2 subtests，1 項依賴套件棄用警告）、Flutter analyze、80 項 Flutter 測試（另 2 項 live 測試未執行）、Kotlin／Manifest／lintRelease、Windows 四 EXE smoke、線上及離線 Setup、Payload ZIP、原 v2 簽章 APK 與草稿資產 SHA-256 核對。完整日誌為 `local-release-20261130-023619.log`，本機清單為 `dist/build-99-verified.json`。
- APK 保留 Package ID `app.deskonect.deskonect_android.v2`、原憑證 SHA-256 `4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`、versionCode 99、versionName `0.3.4-alpha.99`；主要與相容 APK 位元相同。共同 `v0.3.4-preview.99` 與舊版 `v0.2.0-android.99` 均已公開，主要版為 GitHub latest。
- 本機清單與 GitHub 資產 SHA-256 逐一相符：Windows 線上 Setup `6fb82a9c481284f6dbe81147e72b622ca8c9e9e23570dd04a7aa6886a6992b15`；離線更新 Setup `058fd2f8e08c50c6157274cd9142c71c7a2aef78ad0be8d5216366ae69ccb949`；Payload ZIP `b1ebdbbb466bbb4c7b351fe75a9934fe02b3af644058ab806c43e395668b69f0`；主要與相容 APK `471185cd341d08db53c03143fcb54ae50194662c507f851fc0946fb7e7bc10b3`。
- Android 通知是否實際彈出仍受系統權限、勿擾模式及 HyperOS 設定限制；不繞過系統或使用者同意。PiP 已在系統小視窗內時跨直橫方向變換仍受平台限制。
- Redmi／POCO 降溫、耗電、流暢度、真實 PiP／通知、跨網、登入、硬體相機及實機原地升級仍需實測，不以靜態檢視或模擬測試冒稱驗收。Windows 同步建置，不宣稱有新的 Windows 功能。
- [Windows／Android Build 99](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.4-preview.99) · [舊 Android v2 相容入口](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.99)



### 0.3.3-alpha.98 — 2026-11-24（已發布）

**狀態：** Windows／Android 已由本機正式流程共同建置並公開發布；實際建置來源 `9f593ee898570a7856cacfff678f6e5b9cd9dd2a`，發布器核對歷史 Tag／Release 後分配 Build 98。

**新增**
- Android 五款獨立配色（天空、愛心、奶油、薄荷、貴族），各有淺色與深色配色，並加入外觀設定與本機偏好保存；Windows 同步提供五色深淺介面。
- Android 將觀看頁移至獨立原生 `CameraViewerActivity`／FlutterEngine，使用 Android 系統 PiP 疊在仍可操作的裝置清單上，而非主視窗內嵌視窗。
- Windows 提供經本機授權的一鍵攝影機原始／處理後影格與曝光、FPS 診斷、結果預覽，資料留在本機。
- Android 已授權遠端控制加入連續拖曳封包、手勢延續與較低延遲的預覽更新，保留舊協定回退。

**優化**
- Windows 裝置清單區分電腦與手機裝置，精簡文字與控制介面，維持觀看頁為主視窗之外獨立視窗。
- Android WebRTC 預設音訊與 Windows 音效裝置處理改進一般媒體音量與 HFP 裝置排除，既有對講／收音權限與連線機制保留。
- Android 原生 PiP 關閉、旋轉與觀看會話清理採有界等待，避免把裝置清單 Activity 結束；五色主題新增完整獨立亮暗表面色。

**除錯**
- 修正 Android Flutter 3.35+ `ThemeData.appBarTheme` 參數型別，將 `AppBarTheme` 改成 `AppBarThemeData` 並新增來源回歸檢查；本機主題儲存不可用時不再讓使用者操作產生未處理的非同步錯誤。
- 修正 Android 原生觀看端部分 WebRTC 音訊路由與關閉時生命週期問題；保留授權要求與背景相機服務的獨立性。
- 修正 Windows 診斷模組的 logger、Android 連續拖曳封包解析、Flutter 主題棄用 API，以及 Android 8 以下的連續拖曳 API 呼叫邊界；更新 Windows 八頁導覽測試，保留原有 swipe 回退與授權流程。

**驗證與限制**
- `BUILD_ALL_LOCAL.bat --worker` 正式流程通過 Python 語法、Ruff、pip check、444 項 pytest（另 2 subtests，1 項依賴套件棄用警告）、Flutter analyze、72 項 Flutter 測試（另 2 項 live 測試未執行）、Kotlin／Manifest／lintRelease、Windows 四 EXE Smoke Test、線上及離線 Setup、Payload ZIP、原 v2 簽章 APK 與草稿資產 SHA-256 核對；失敗 0 項。完整日誌為 `local-release-20261124-195608.log`，本機清單為 `dist/build-98-verified.json`。
- APK 保留 Package ID `app.deskonect.deskonect_android.v2`、原憑證 SHA-256 `4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`、versionCode 98、versionName `0.3.3-alpha.98`；主要與相容 APK 位元相同。共同 `v0.3.3-preview.98` 與舊版 `v0.2.0-android.98` 均已公開，主要版為 GitHub latest。
- 草稿上傳資產與本機清單逐一核對 SHA-256：Windows 線上 Setup `e2a5d3a869f39c195a2cf06a55a93f9756118fb216c10c502881a4419d907bba`；離線更新 Setup `4b1b7aacaaa484a3b7c8924d97acc13a93e452eba86e85e3e472747c01546ae5`；Payload ZIP `67459f1caae76f78180544952cb41a7b1632e1804a7336a0a84e42e128a53f38`；主要與相容 APK `11f44f08fc59784c86e70719bbc5a1e0b98f70d49939b0d5bdabbc551c2ad49a`。
- Android 系統 PiP、音訊媒體路由、持續拖曳、MSI Webcam 診斷及跨網品質仍需真實 Redmi／POCO／Windows 裝置驗證，不能以 mock 或編譯結果宣稱完整通過。
- 實體手機、另一台 Windows 的安裝／App 內升級、Google 真實登入、跨網媒體／控制、PiP、耗電與長時間運作尚未實機驗收；Windows 安裝檔尚無 Authenticode。不啟用任何有額外費用的服務，保留舊版更新相容入口與歷史紀錄。
- [Windows／Android Build 98](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.3-preview.98) · [舊 Android v2 相容入口](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.98)



### 0.3.2-alpha.97 — 2026-11-23（已發布）

**狀態：** Windows／Android 已共同建置並公開發布；來源提交 `959e33634523b00027059dc248939a2352ec3eb9`，發布器依全部歷史 Tag／Release 分配 Build 97。

**新增**
- Windows 攝影機新增可選的完全離線 OpenCV 微光全彩實驗引擎（balanced／bright）；預設仍為原版夜視處理。
- 新增本機可選的 IAT ONNX 推論介面，模型與 Runtime 不內建、也不自動下載；實際模型推論仍待獨立驗證。
- Windows 攝影機新增使用者本機明確啟用、每次連線最多兩組的原始／處理後無損 PNG A/B 診斷，永不自動上傳。

**優化**
- Windows Tk 觀看端移除 20 FPS 的輪詢繪圖上限，只繪製最新影格；新增相機讀取／主機有效 FPS／Android 解碼 FPS 的分段觀察。
- Android 攝影機遠端收音及按住對講時，嘗試回復一般媒體音量路由，保留 WebRTC、背景接聽、PiP 與原有權限。
- 微光全彩保留暗部實際紅藍色彩，採取較保守的色度／時域處理與新增回歸案例。

**除錯**
- 修正 Android／HyperOS 的受限制無障礙設定引導，不繞過 Android 系統授權。
- 修整新增 Python 模組匯入排序並同步 Python、Flutter、Windows 安裝器、預設 build-info、測試與文件至 0.3.2。
- 保留實驗演算法／診斷出錯時回退，不影響授權、原觀看與音訊會話。

**驗證與限制**
- `BUILD_ALL_LOCAL.bat --worker` 正式流程通過：Python 語法、Ruff、pip check、405 項 pytest（另 2 subtests，1 項依賴套件棄用警告）、Flutter analyze 與 67 項 Flutter 測試（另 2 項 live 測試未執行）、Kotlin／Manifest／lintRelease、Windows 四 EXE smoke、線上及離線 Setup、Payload ZIP、原 v2 簽章 APK。發布前指定的 3 個相機診斷測試檔另有 22 項通過。
- APK 保留 `app.deskonect.deskonect_android.v2`、原發行憑證 SHA-256 `4dbfc50a4219aea08410c6cd0ac9b72b5257782e7b0147fe2687ebec528917e4`、versionCode 97、versionName `0.3.2-alpha.97`；主要與舊 Android 相容 APK 位元相同。共同 `v0.3.2-preview.97` 與舊版 `v0.2.0-android.97` 入口均已公開，主要版為 GitHub latest。
- 五個公開資產均重新下載並核對 SHA-256，與本機建置清單一致：Windows 線上 Setup `f18f4095020774469f26c7613cb6ba82cc7076bd6db14561b04ada4b14c6006a`；離線更新包 `4d1e445cbf5151ff4296222541249451a9e02068f89211e8ce1c63054a62f91c`；Payload ZIP `d17ceea7a3628a198b6a9a966745ff47c3b266834ce9550814eef92fa2d875da`；主要與相容 APK `02556ac6c3911c7de4728018f409cb2e74ea6e6369539118bedaace6276cce31`。
- OpenCV 原型於 1152×1536 靜態照片先前曾量測約 0.44–0.51 秒／張，這不是即時串流 FPS；IAT 尚未以真實權重測試，Redmi／POCO 真實音訊路由與 MSI 相機畫質均未驗收。
- 實體手機、另一台 Windows 的安裝／App 內升級、Google 真實登入、跨網媒體／控制、PiP、耗電與長時間運作尚未實機驗收。Windows 安裝檔尚無 Authenticode。保持零額外費用、既有 Android v2 簽章／Package ID、舊版更新相容 Tag 和全部歷史版本紀錄。
- [Windows／Android Build 97](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.2-preview.97) · [舊 Android v2 相容入口](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.97)



### 0.3.1-alpha.96 — 2026-11-22（已發布）

**狀態：** Windows／Android 已共同建置並公開發布；來源提交 ae359879461f4b6da8d9a5036e32f5924d84ec5e，Build 由全部歷史 Release／Tag 分配為 96。

**新增**
- Windows 低光攝影機原生曝光協助：在確認硬體驅動支援時嘗試 MSMF／DirectShow 感光增亮，保留原有數位夜視處理及使用者授權流程。
- 新增唯讀曝光能力診斷工具 `tools/probe_camera_exposure.py`。

**優化**
- 攝影機讀取、曝光參數調整及停止釋放的序列化，避免連線終止競態。
- Alpha／Beta 分段版號規則：0 固定、第二段重大階段、第三段相容功能、Build 除錯修訂；全部採十進位，維持 Windows／Android 更新器相容格式。

**除錯**
- 盡可能在曝光調整無效、過曝或關閉時還原硬體原始曝光設定，防止更改使用者手動設定。
- 同步 Python、Flutter、Windows 安裝器的版本來源、版本驗證與回歸測試。

**驗證與限制**
- `BUILD_ALL_LOCAL.bat --worker` 正式流程通過：pip check、Python 語法、Ruff、373 項 pytest（另 2 subtests）、Flutter analyze 與 64 項 Flutter 測試（另 2 項 live 測試未執行）、Kotlin／Manifest／lintRelease、Windows 四 EXE smoke、兩種 Setup、Payload ZIP、原 v2 簽章 APK 及 SHA-256 核對。
- APK 保留 `app.deskonect.deskonect_android.v2`、原發行憑證、versionCode 96、versionName `0.3.1-alpha.96`；主要與舊 Android 相容 APK 位元相同。共同 `v0.3.1-preview.96` 與舊版 `v0.2.0-android.96` 入口均已公開。
- 實體手機、MSI Webcam、另一台 Windows 的安裝／App 內升級、Google 真實登入、跨網媒體／控制、PiP、耗電與長時間運作尚未實機驗收。Windows 安裝檔尚無 Authenticode。
- [Windows／Android Build 96](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.1-preview.96) · [舊 Android v2 相容入口](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.96)


### 0.3.0-alpha.95 — 2026-11-22（已發布）

**狀態：完整本機雙平台重新建置並正式公開；最新共同 Release 與舊 Android 相容入口均非草稿。來源 eeb6a4bfa2857ce4456748aa8e2974fc61254334，Build 由歷史 Release／tag 自動分配為 95。**

**新增**
- Android 手機畫面的逐次授權遠端操控：Windows／Android 觀看端可請求點擊、滑動與系統導航；來源手機必須另行啟用系統無障礙服務並在每次連線本機批准，授權最長 10 分鐘、一次一名操作者。
- Android 額外 opt-in 的低幀率自動螢幕預覽，沿用簽章邀請與 P2P DataChannel；觀看時必須有可見通知，無觀看者時不進行截圖循環，保留原本 MediaProjection 手動分享。

**優化**
- 微光全彩使用既有 OpenCV NLM、陰影亮度／亮部保護與色度穩定；維持原始 BGR uint8 尺寸與五種模式，加入分塊像素一致性及光線／彩色雜訊回歸。
- Android PiP 與雙畫面的影像尺寸／橫直向接線與原生比例相容處理。

**除錯**
- 修正最新提交的匯入排序與條件式 Ruff 問題；移除協定測試的動態 exec，直接測試實際驗證函式，新增未授權、請求、取消及攝影機會話的發送邊界測試，未放寬任何授權條件或測試斷言。
- 移除兩處 Flutter 重複匯入，修正新增自動螢幕預覽後未同步的攝影機釋放回歸檢查；同時檢查 MediaProjection 與預覽觀看者均不持有實體鏡頭。
- PiP 共用版本判斷及參數建構函式補齊可供 Android Lint 驗證的 API 契約，保留 API 24／25 相容與所有執行時保護，不關閉 NewApi 檢查、不提高最低 Android 版本。

**驗證與限制**
- 實際執行 `BUILD_ALL_LOCAL.bat --worker`：全 Python 語法／Ruff、pip check、Flutter pub get/analyze、351 Python 測試（另 2 subtests）、64 Flutter 測試、Kotlin／Manifest／完整 lintRelease、四 EXE Smoke Test、線上／離線 Setup、Payload ZIP 與正式 APK 全部通過。既有 2 項需外部設定的 Flutter live 測試未驗證，未新增跳過條件；Lint 為 0 errors、19 warnings。
- APK 為原 v2 package／憑證、versionCode 95、versionName 0.3.0-alpha.95，保留三種 ABI；模擬器 94→95 原地覆蓋成功，appId 10217 與首次安裝時間保留，啟動並顯示首頁。公開下載與本機 SHA-256 核對，主要與相容 APK 位元相同。完整證據見私人來源 `docs/ALPHA95_RELEASE_REPORT.md`。
- 自動預覽是低幀率 JPEG，不是 30/60 FPS 影像；受保護畫面、ROM 背景限制與 Accessibility API 政策仍適用，不隱藏或繞過 Android 系統保護。
- Redmi／POCO、MSI Webcam、Google 真實登入、跨網媒體／控制、PiP、耗電、長時間存活與真實系統更新流程仍需實機驗證；Windows 尚無 Authenticode，另一台電腦實際安裝／App 內更新尚未驗證。未新增付費雲端服務、未改 v2 package／簽章或全域 Build 規則。
[Windows／Android Build 95](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.0-preview.95) · [舊 Android v2 相容入口](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-android.95)

### 0.3.0-alpha.94 — 2026-11-21（已發布）

**狀態：Windows／Android 已共同公開發布。來源 e7890ec9591a7edfde956ebfdbe8d94fcb1feb88；本機正式發布日誌 local-release-20261121-022928.log 核對 288 Python／56 Flutter 通過，既有 2 項 live 測試未驗證。**

**新增**
- Android 手機螢幕的使用者授權擷取與跨網 WebRTC P2P 影像觀看（不含遠端操作）。
- Android 雙裝置攝影機觀看、App 內可拖曳小視窗與 Android 系統 PiP。
- Windows／Android 遠端手機畫面的數位夜視、微光全彩等觀看選項。

**優化**
- Android 背景服務存活機率、重開機恢復提醒及 HyperOS 設定引導；不承諾抵抗強制停止。
- WebRTC 觀看、音訊、RTDB 待命和安裝封裝資源使用的無退步優化；實測功耗與容量改善尚待驗收。
- 安卓更新器改為支援跨 Minor 共同 Release，保留 0.2.x 的舊版相容入口。

**除錯**
- Windows 遠端收音輸出與控制事件生命週期。
- Windows／Android 攝影機邀請排序、時間校正、過期資料清理及免費 STUN 備援。
- Android PiP／觀看關閉及遠端分享端服務互不干擾的生命週期。
- 修正 PiP 原生 API／計時器、相機前景類型的 API 相容、Manifest 硬體宣告及完整 lint 依賴轉換；建置改為所有快速門檻先通過才封裝，附回歸測試。
- 微光全彩改為先降噪再提升亮度，保留色彩、輪廓與既有模式；新增合成影格回歸，尚未實體 Webcam A/B 驗收。

**驗證與限制**
- 最新來源完整本機驗證：288 Python、56 Flutter 測試通過；2 項既有 live 測試未驗證。全 Ruff、Flutter analyze、原生 Kotlin／Manifest／完整 lint、四 EXE 媒體 smoke、線上／離線 Setup、Payload ZIP、原簽章 APK 與五項產物雜湊通過。
- Android 36 模擬器 91→94 覆蓋成功，UID 保留並能顯示首頁；高負載啟動曾逾時。真實手機／另一台 Windows、Google 實機登入、跨網媒體、PiP、耗電及系統更新流程仍待驗證。詳細根因、日誌與 SHA-256 見 `docs/BUILD_REPAIR_2026-11-21.md`。
- 無付費 TURN 預設啟用；受限 NAT 無法保證穿透，Android MediaProjection 每次擷取仍需系統授權。
[Windows／Android Build 94](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.3.0-preview.94)

## 0.2.x 系列

### 0.2.0-alpha.93 — 2026-11-20

**狀態：Windows／Android 已在公開 Release 共同發布；原 Release 未列出完整逐項變更及真機驗收證據。**

**新增**
- 公開 Release 未提供可獨立核實的逐項紀錄，暫不推測。

**優化**
- 公開 Release 未提供可獨立核實的逐項紀錄，暫不推測。

**除錯**
- 公開 Release 未提供可獨立核實的逐項紀錄，暫不推測。

**驗證與限制**
- 原始碼來源 `35af98c72f99c43a1ed412291ef7525712160742`；公開資產包含 Windows x64、Payload、離線 Setup 與 Android APK。
- 原 Release 註明硬體攝影機、Google 登入與真實設備更新尚未驗證。

[Windows／Android Build 93](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.93)

### 0.2.0-alpha.92 — 2026-11-20（台灣時間）

**狀態：Windows／Android 已在公開 Release 共同發布；原 Release 未列出完整逐項變更及真機驗收證據。**

**新增**
- 公開 Release 未提供可獨立核實的逐項紀錄，暫不推測。

**優化**
- 公開 Release 未提供可獨立核實的逐項紀錄，暫不推測。

**除錯**
- 公開 Release 未提供可獨立核實的逐項紀錄，暫不推測。

**驗證與限制**
- 原始碼來源 `e86c0e5888c54350bf893bd28126421edfb3699f`；公開資產包含 Windows x64、Payload、離線 Setup 與 Android APK。
- 原 Release 註明硬體攝影機、Google 登入與真實設備更新尚未驗證。

[Windows／Android Build 92](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.92)


### 0.2.0-alpha.91 — 2026-11-20

**狀態：Windows／Android 已共同發布；正式 RTDB 帳戶與雙向協商驗證通過。兩端都需要更新。**

**新增**
- Windows／Android 使用免費 Spark RTDB v2 裝置目錄與攝影機協商，保留 Google 身分驗證及既有裝置簽章。
- 加入正式 Python／Dart 雙向授權協商驗證器與 50 項 RTDB v2 規則測試。

**優化**
- 有效邀請索引查詢最多 8 筆，過期清理每五分鐘最多 4 筆；silent 寫入、回應大小限制、共用退避。

**除錯**
- 修正 Firestore HTTP 429 導致手機登入失敗、PC 裝置清單空白；新版資料流程不再呼叫 Firestore，故障時保留已驗證登入。
- 重導向必須保留完整憑證與查詢，裝置 ID／既有金鑰與 Android v2 簽章保持不變。

**驗證與限制**
- Python 211、Flutter 42、RTDB 規則 50 項通過；Ruff、Flutter analyze、Windows 四個 EXE smoke、兩種 Setup、Android release 編譯與資產雜湊核對通過。
- 正式 Google Auth／RTDB 的 Python／Dart 註冊／列出裝置、雙向簽章邀請／回覆／刪除成功，Firestore 資料呼叫 0。未啟用計費。
- 本機 Windows 90→91 覆蓋安裝成功，原登入自動恢復，畫面顯示同帳號裝置及背景接聽運作中；Android 16 模擬器 90→91 覆蓋安裝及冷啟動成功。實體手機選帳戶登入、跨網媒體、Doze、長時間耗電仍未實機驗收。
- 舊 Firestore 歷史紀錄保留，不自動轉成有效授權。兩端更新並登入後，以原本身分在新目錄重新登記；不需清除 App 資料。

[Windows／Android Build 91](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.91)

### 0.2.0-alpha.90 — 2026-11-20

**狀態：Windows／Android 已共同發布。正式 Firestore 配額仍待恢復。**

**新增**
- 加入 429 帳號保留、共用冷卻及大量舊會話查詢的回歸測試。

**優化**
- Windows 僅查詢目標攝影機未過期邀請；兩端取消舊會話全目錄掃描，減少可見清單的自動刷新。
- Firestore 429 共用五分鐘退避，Auth／RTDB SSE 保持獨立。

**除錯**
- 手機裝置登錄配額錯誤不再當成 Google 登入失敗；保存登入並清楚提示暫時無法讀取裝置，稍後重試。
- Windows 配額錯誤保留既有帳號與清單，避免誤導使用者重新登入或清除資料。

**驗證與限制**
- Python、Ruff、Flutter analyze/test 與 Firestore 模擬器回歸已執行，詳見 `docs/ALPHA90_QUOTA_REPAIR.md`。
- 本機發布器 205 Python／41 Flutter 測試通過，四個 Windows 封裝程式 smoke、Setup、既有 v2 簽章 release APK 與 GitHub 資產雜湊核對通過；模擬器 89→90 覆蓋安裝成功。正式後端 429 的 Flutter 帳號恢復測試通過，但不是實體手機驗收。
- 沒有升級 Blaze 或啟用計費；本版無法補回已耗盡的服務端額度，正式同步恢復及 24 小時用量仍待驗證。

[Windows／Android Build 90](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.90)

### 0.2.0-alpha.89 — 2026-11-20

**狀態：已發布 Windows x64 + Android，共同 Build 89。**

**新增**
- 免費 Spark RTDB 實例及安全規則真正部署；兩端內建公開 SSE 網址。加入 RTDB 規則／SSE 整合測試、Android 影格停滯偵測及分享停止通知。

**優化**
- 沿用簽章 Firestore 邀請、SSE 即時提示與安全輪詢回退；背景閒置釋放鏡頭，斷線漸進重試。
- Windows 攝影機等待邀請回覆涵蓋背景待命排程，短暫 ICE 中斷先給既有連線恢復機會。

**除錯**
- 修正 Android WebRTC applyConstraints 不會改變影像尺寸的問題；改為重建本機擷取及替換 RTP track，保留 SDP/ICE。
- 修正 SSE 無資料逾時、停止後擷取競態、Windows 舊鍵鼠事件重播及明確授權拒絕後仍重試。
- 修復交接程式 Ruff 診斷與生命週期測試。

**驗證與限制**
- Python 203、發布工具 17、Flutter 40 項測試；Ruff／Flutter analyze；RTDB 19、Firestore 33、Auth/同步 33 項模擬器檢查通過。既有 v2 憑證核對與 Kotlin/Gradle debug APK 編譯通過。
- 正式 RTDB 規則已回讀，匿名存取拒絕；管理者 SSE 寫入收送成功。未啟用計費，無付費 TURN。
- Windows 使用者 SSE 喚醒兩次各 0.157 秒，主動切斷 socket 後 2.156 秒自動恢復；實際 Dart SSE 喚醒 134～135 ms。這些是通道延遲，不是鏡頭首幀或跨裝置串流重連時間。
- 兩種 Windows Setup、四個封裝程式 smoke、既有 v2 簽章 release APK、GitHub 資產雜湊核對通過；Android 16 模擬器 Build 82→89 覆蓋安裝及啟動成功。另有 1 項 opt-in 正式 Dart SSE 測試通過。
- 無實體手機／第二台 Windows；Doze、耗電、跨網、鏡頭畫質切換與各方向端到端重連尚未實機驗收。完整步驟見 `docs/REALTIME_RELEASE_VALIDATION_2026-11-20.md`。

[Windows／Android 共同 Release](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.89)

### 0.2.0-alpha.87 — 2026-11-19

**狀態：已發布（Windows）；沿用本輪 Windows 優先發布授權，Android 保持原版。**

**新增**
- App 內使用 Google 憑證 HTTPS 回應時間建立登入驗證基準，不修改 Windows 時鐘。

**優化**
- 登入有效期及續期改用單調時鐘；Google 金鑰輪替時重新抓取並重驗一次。

**除錯**
- 修正本機時間不準導致新 Google／Firebase 憑證被拒絕；仍以 Google 時間嚴格檢查有效期並驗證簽章、issuer、audience。

**驗證與限制**
- 175 Python tests、Ruff、四個執行檔 smoke 通過；模擬本機 ±30 天，新 token 通過、過期及竄改 token 仍拒絕。真實 Firebase 續期於程序內模擬本機 ±1 天均通過。
- 上傳三個資產 SHA-256 相符，公開更新器可由 Build 86 讀到 87。新 Build 在第三台錯時鐘環境下的實機驗收仍待確認；TLS 無法建立可信連線時不會繞過安全檢查。
- 來源：`24c97d981b88fc48f15ad37ee748cffea7a5166e`。

[Windows 登入時間校正修正版](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.87)

### 0.2.0-alpha.86 — 2026-11-19

**狀態：已發布（依本次使用者指示僅 Windows）；Android 保留 Build 84。**

**新增**
- 無。

**優化**
- Windows 更新期間暫停背景代理 watchdog，等待代理生命週期 mutex 釋放後才執行安裝；逾時取消並恢復原程式。

**除錯**
- 修正舊版 headless 攝影機代理無法被安裝器正常關閉，造成靜默安裝中止、重新啟動後重複要求更新的問題；安裝器僅針對 Deskonect 執行檔關閉占用，成功後恢復代理。
- 包含 main 已合併的 Google 憑證傳輸備援與錯誤分類修正，避免把無效憑證一律誤報為網路問題；詳見 docs/GOOGLE_LOGIN_NETWORK_REPAIR.md。

**驗證與限制**
- 合併最新 main 後本機 170 項 Python 測試、Ruff、GUI／CLI／Agent／獨立更新助手 smoke、兩種 Windows Setup 建置通過；三個公開資產 SHA-256 均與本機相符。
- 公開 latest 已核對為 Build 86；舊更新器以 Build 83／85 檢查可取得 86，以 Build 86 檢查無更新。此為真實更新 API 驗證，不代表已完成安裝。
- Windows 實際安裝目前仍為 Build 83；修正後端到端升級、另一台電腦登入、真實手機與跨網相機未驗收。未聲稱已修復所有設備問題。
- Android v2 發行金鑰密碼目前不可用，依使用者明確選擇只發布 Windows；沒有換金鑰或把舊 APK 標為新 Build。
- 安裝檔來源：`e768e44d1236163fd10e0d190c345efa54a092cb`。

[Windows 更新修正版](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.86)

### 0.2.0-alpha.85 — 2026-11-19

**狀態：已發布（本次使用者明確同意僅 Windows）；Android 保留 Build 84。**

**新增**
- Google／Firebase 公開驗證憑證下載的系統 HTTPS 備援與有限重試。

**優化**
- 尊重伺服器有效期快取公開憑證，不使用過期快取。

**除錯**
- 修正無效簽章被誤報為 G-NETWORK；回傳網頁等待 Windows Google 身分驗證結果，失敗不回報成功。

**驗證與限制**
- 本機 167 Python tests、Ruff、GUI／CLI／Agent／更新助手 smoke 通過；三個上傳資產 SHA-256 相符，公開更新器從 Build 84 可讀到 Build 85。
- 第三台 Windows 真實 Google 登入、完整更新安裝與受管理網路尚待驗收；斷網不會繞過驗證。Windows Setup 尚無 Authenticode 簽章。
- 原始碼：`ca472bc9c8f72eee8106c80615a6d659b63cbae0`。

[Windows 修正版](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.85)

### 0.2.0-alpha.82 — 2026-11-19

**狀態：已發布（Alpha）；功能實機驗收未全數完成。**

**新增**
- Windows x64 與 Android v2 的 Build 82 安裝檔整合於同一個公開 Release，並保留舊 Android 更新器使用的相容入口（沿用 Build 81 起的發布設計）。

**優化**
- Windows 提供輕量網路安裝程式、完整的離線 App 內更新包與 SHA-256 驗證；公開舊版資產已先完成中繼資料歸檔後下架。
- Android v2 模擬器完成 Build 81 → 82 的 App 內下載、系統安裝及重新啟動驗證。

**除錯**
- 修復 Windows 線上安裝時只解壓最外層、導致舊版 `_internal/assets/build-info.json` 仍留在安裝目錄的問題；Build 82 本機安裝已核對新版本戳記。

**驗證與限制**
- Python 123 tests、Flutter 21 tests、Ruff、Flutter analyze 通過；Windows 本機安裝與 Android 36 模擬器測試通過。
- 真實手機、另一台 Windows、完整跨網控制與相機、Google 登入、Windows Build 82 → 後續 Build 的端到端自動更新仍未在本輪全部驗收。
- Android 舊 v1 package 的簽章與 v2 不同，不能原地覆蓋更新；Windows 安裝程式尚未有 Authenticode 簽章。

[共同下載與驗證報告](https://github.com/rray1003/Deskonect-Updates/releases/tag/v0.2.0-preview.82) · [Build 82 驗證資料（私人來源庫）](https://github.com/rray1003/Deskonect/blob/main/docs/ALPHA82_RELEASE_REPORT.md)

---

## 歷史發布（0.2.0-alpha.82 之前）

舊版本的 Release 已按要求從公開下載頁撤下，tag 仍保留。2026-11-19 清理前的 15 筆 Release 文字、資產名稱、雜湊、日期已記錄於私人來源庫的 [舊版歸檔](https://github.com/rray1003/Deskonect/blob/main/docs/RELEASE_ARCHIVE_PRE_ALPHA82.json)。這些歷史資料不是逐版人工整理的「新增／優化／除錯」日誌，因此不冒充已完整補記。

## 後續版本撰寫規則

每次成功發布後，在目前 minor 系列**最上方**加入 `### x.y.z-channel.Build — YYYY-MM-DD`，依序撰寫「新增／優化／除錯／驗證與限制」，附 Release 連結與來源提交。新的 minor／major 開新系列並保留過去系列與每筆 Build；不得因公開 Release 檔案下架而抹除文字紀錄。若發布失敗，保留為草稿而非「已發布」。
