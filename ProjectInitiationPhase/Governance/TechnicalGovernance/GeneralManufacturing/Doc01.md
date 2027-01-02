# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  
## Doc 01｜15-Minute Project Kick-off Quick Screening Checklist (Gate 0) <br>Doc 01｜專案啟動 15 分鐘快篩檢核表  

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../README.md)  

> **Document Purpose / 文件定位：**\
> This handbook establishes an end-to-end technical governance and procurement risk-mitigation framework for AI, Digital Twin, and automation integration initiatives across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and brownfield/greenfield mixed-generation shop floors. Drafted with **authoritative English engineering and contractual terminology as the primary language** alongside Taiwanese industrial Traditional Chinese, all checklists, RFP confirmation forms, exception state specifications, and SOW clauses are ready for immediate deployment in cross-border or Tier-1 SI engagements. Each document concludes with a tailored **Maturity Applicability & Calibration Matrix**.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋電子組裝／EMS、精密機械、汽車零組件及跨世代混合產線）建立全生命週期的技術治理與採購風險控管框架，涵蓋前期廠商技術評估、管理層對齊、RFP 招標規格鎖定、SOW 合約防雷條款及最終 UAT 穩定度驗收。全冊以**精準的英文工程與合約法務術語為主體**，輔以台灣製造業與系統整合（SI）實務繁體中文用語，可直接套用於跨國專案或一級系統整合商發包作業；每份文件末均附有專屬的「不同製造業成熟度適用度與參數微調對照表」。*

## Description <br>說明  

Review these 8 checkpoints during the first 15 minutes of a Kick-off or technical vendor review. Any response of *"we'll address that during implementation"* or *"out of standard scope"* triggers a **High-Risk Red Flag** that must be resolved in the SOW prior to contract execution.\
*在專案啟動會議（Kick-off）或廠商技術複審的前 15 分鐘逐條核對以下 8 項快篩指標；只要任何一項對方回答「上線階段再看」或「不在標準報價範圍」，即標記為**高風險紅燈**，必須先補入工作說明書（SOW）再行簽約。*

### Part 1: System Boundaries & Engineering Baselines (\~9 Mins) <br>第一部分：系統邊界與工程底線

| Check Item <br>檢核項目 | Live Verification Question <br>現場確認問題 | Pass Criteria (Green Light) <br>通過標準（綠燈條件） | Status <br>狀態 |
| :--- | :--- | :--- | :--- |
| **1. Data Cleansing & OT/IT Ownership**<br>*資料清洗與 OT/IT 責任邊界* | Who owns historical data cleansing, PLC/MES tag mapping, and null/outlier filtering? At what packet-loss or latency threshold does the system halt inference and raise an alarm?<br>*歷史髒資料清洗、PLC／MES 點位映射（Tag Mapping）與缺漏值／離群值過濾算誰的工時？斷訊或延遲超過多少門檻值時，系統會暫停推論並觸發警報？* | SOW explicitly assigns ETL/preprocessing ownership and defines missing-data thresholds (strictly prohibiting silent imputation with default values).<br>*SOW 明確切分資料前處理與 ETL 歸屬，並定義缺漏容忍門檻值（嚴禁以預設值靜默補齊估算）。* | ☐ |
| **2. Fault Isolation & Station Bypass**<br>*故障隔離與工作站備援機制* | If the new system crashes, lags, or outputs anomalous commands, can affected stations or lines revert to legacy/manual mode within **30 seconds** (or **$< 500\text{ ms}$** for inline Takt-critical interlocks) without stalling Takt time?<br>*若新系統服務中斷、延遲或輸出異常指令，受影響工作站或產線能否在 **30 秒內**（高速關鍵連鎖站點須* $< 500\text{ ms}$ *）無縫備援機制切換回原模式，且不拖垮生產節拍時間（Takt time）？* | Decoupled sidecar architecture with physical/logical bypass; network or service outages do not stall baseline Takt time.<br>*採用解耦外掛架構並具備實體／邏輯繞道機制（Bypass），斷網或中斷服務時不影響既有生產節拍時間。* | ☐ |
| **3. High-Mix & Shop-Floor Edge Cases**<br>*多樣化與現場例外狀態覆蓋* | Does the system natively handle our top 5 shop-floor variations from the past 6 months (frequent SKU changeovers, urgent hot-lots, manual parameter overrides, material lot swaps)?<br>*過去半年現場最常發生的 5 種常態變異（多樣化頻繁換線、急單插單、現場工程師／老師傅手動微調參數、材料換批），系統架構是否內建對應狀態機處理？* | State machine natively supports exception states and audit-logged manual overrides without post-hoc CR charges.<br>*系統狀態機原生支援例外狀態處理與人工覆寫稽核軌跡（Audit Trail），無需事後追加客製費。* | ☐ |
| **4. Objective Acceptance Baseline**<br>*客觀驗收基準線（Baseline）* | Anchored to pre-deployment baselines, which 3 quantitative KPIs must be sustained over **30 consecutive working days** with zero on-site or remote vendor tuning to pass UAT?<br>*相較於導入前簽認的基準數據（Baseline），結案時須以哪 3 項量化 KPI、在連續 **30 個工作天**「完全無廠商駐點或遠端人工校正」下達標，方視為 UAT 合格？* | Pre-deployment baseline locked before signing; UAT mandates 30 consecutive unattended working days.<br>*簽約前鎖定導入前 Baseline，UAT 強制要求連續 30 個工作天無人工干預達標。* | ☐ |
| **5. O&M Decoupling & Autonomy**<br>*維護解耦與自主配置權限* | After vendor withdrawal, can our internal engineers add equivalent machine nodes, import new SKU recipes, adjust alert thresholds, or trigger model retraining without paying consulting fees?<br>*廠商撤場後，我方內部工程師在不支付額外顧問費的前提下，能否自行新增同型號機台節點、匯入新料號參數、調整警報門檻值或執行模型重新訓練？* | White-box configuration UI, DB schema, and SOP manuals delivered; holdback release requires an autonomous internal change test.<br>*交付白盒參數配置介面、資料庫結構說明書（Schema）與操作手冊，且尾款留置金放行前提包含由我方人員獨立完成一次變更實測。* | ☐ |

### Part 2: Sales-Pitch Stress Test (\~6 Mins) <br>第二部分：業務簡報話術壓力測試

| Sales Pitch <br>業務話術包裝 | Counter-Question <br>現場反問句 | Red Flag Trigger <br>拆穿標準（紅燈警訊） | Status <br>狀態 |
| :--- | :--- | :--- | :--- |
| **6. "Plug-and-Play OPC-UA / Standard API"**<br>*「標準通訊協定／API 無痛對接」* | Are legacy PLC/CNC protocol translation, controller firmware normalization, and auto-reconnect logic included in your deliverables or pushed onto our internal OT/IT prerequisites?<br>*舊機台 PLC／CNC 通訊協定轉譯、控制器韌體版本差異處理與斷線自動重連機制，是列在你們的標準交付清單，還是推給我們內部 OT／IT 的前置作業？* | Vendor only provides raw API documentation and pushes all edge-to-cloud ETL effort onto internal teams.<br>*對方僅提供空白 API 規格書，將所有邊緣端到雲端的轉譯與介接工時全推給內部團隊。* | ☐ |
| **7. "Turnkey Industry Replication"**<br>*「同業標竿案例直接複製導入」* | In your reference deployment, what was the most severe data-vs-floor discrepancy or false-alarm spike during the first 6 months post-go-live, and how was it engineered out?<br>*你們的同業標竿案例在上線後前半年內，發生過最嚴重的一次「系統帳料與現場不符」或「誤報率飆升」是什麼原因？當時是如何透過架構修正解決的？* | Vendor cannot cite concrete post-go-live failure modes and pivots back to UI/dashboard demos.<br>*對方答不出具體的上線後異常根因，僅反覆強調戰情室看板畫面效果。* | ☐ |
| **8. "Free / Discounted PoC"**<br>*「PoC 免費／優惠概念驗證」* | If we deploy this PoC onto our highest-mix or oldest legacy line and remove your on-site engineers' manual parameter tuning, which functions degrade or fail immediately?<br>*如果把這次 PoC 搬到我們換線最頻繁或設備最老舊的產線，並拿掉你們駐點工程師的手動校正，哪些功能與準確率指標會當場失效？* | Vendor cannot quantify accuracy or stability degradation under unattended operating conditions.<br>*對方無法量化說明無駐點狀態下的模型準確率或系統穩定度降幅。* | ☐ |

### 15-Minute Decision Rules <br>15 分鐘判讀規則

* **All 8 Green / 8 項全綠燈:** System boundaries are well-defined; proceed to SOW drafting and schedule alignment. <br>*系統邊界與責任歸屬清晰，可進入正式 SOW 條款與時程確認。*
* **1–2 Red Flags (Concentrated in Items 1, 3, 6) / 1～2 項紅燈（集中於第 1、3、6 項）：** Data and workflow misalignment; require fixed-cap quotes for ETL/cleansing and exception handling before contract signing. <br>*屬於「資料與現場流程未對齊」，要求廠商在報價單內單獨列出資料清洗與例外狀態處理的固定工時上限，避免後續無限追加。*
* **Any Red Flag in Items 2, 4, 5 / 第 2、4、5 項任一紅燈：** Structural high risk; hold contract signing or restrict to offline shadow-mode testing until fallback isolation, baseline UAT, and autonomous O&M are contractually secured. <br>*屬於「結構性高風險」，在未補上備援隔離機制、客觀 Baseline 驗收與自主維護實測前，建議暫緩簽約或僅限於不影響產線的離線影子測試（Shadow Mode）。*

### Doc 01 Applicability & Calibration by Manufacturing Maturity <br>Doc 01 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier <br>製造業成熟度類型 | Applicability <br>適用度 | Core Focus Areas <br>最該保留的核心檢核 | Calibration & Adjustments <br>參數與檢核微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠射出、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Items 1, 3, 6 (Legacy dirty data cleansing, paper-to-digital gaps, manual operator overrides).<br>*重點鎖定舊機台髒資料清理、紙本轉數位斷層與老師傅手動覆寫參數。* | Use verbatim; retain the **30-second fallback** threshold.<br>*無需修改，維持 **30 秒備援機制** 門檻即可。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍時間、多樣化）* | **95% High Fit**<br>*95% 高度適用* | Items 2, 3, 8 (Station bypass under fast Takt time, high-mix SKU changeovers, unattended PoC stress test).<br>*重點鎖定高速節拍時間下的工作站繞道機制、多樣化頻繁換線與無駐點壓力測試。* | Tighten Item 2 question from 30 seconds to **$< 500\text{ ms}$ inline interlock bypass**.<br>*將第 2 題備援時間收緊為「高速關鍵連鎖站點* $< 500\text{ ms}$ *繞道機制」。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **90% High Fit**<br>*90% 高度適用* | Items 1, 5, 6 (CNC/PLC protocol translation, controller firmware differences, autonomous node expansion).<br>*重點鎖定控制器通訊協定轉譯、韌體版本差異與內部自主新增機台節點。* | Add a sub-check under Item 1 on **high-frequency sampling synchronization ($\ge 1\text{ kHz}$ vibration/current)**.<br>*在第 1 題補充「高頻採樣時間戳記同步延遲（如* $\ge 1\text{ kHz}$ *振動／電流）」確認。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **65% Selective Use**<br>*65% 選擇性適用* | Items 2, 4, 5 (Zero-scrap isolation, unattended stability, white-box rule configurability).<br>*保留零報廢隔離、無駐點穩定度與白盒規則自主配置能力。* | Skip basic ETL questions (internal CIM team owns data pipelines); replace Item 6 with **SECS/GEM concurrency & cybersecurity air-gap checks**.<br>*略過基礎資料清洗（內部 CIM 團隊自理）；第 6 題改問「SECS/GEM 高併發延遲與資安隔離規範」。* |


### Doc 01 Technical Abbreviations & Glossary <br>Doc 01 技術用語縮寫說明對照表

| Abbreviation <br>縮寫 | Full English Term <br>英文全名 | Taiwan Industrial Traditional Chinese <br>台灣製造與系統整合專業譯名 | Context & Functional Definition <br>本文件脈絡與實務定義 |
| :--- | :--- | :--- | :--- |
| **OT / IT** | Operational Technology / Information Technology | 營運技術（現場工控端）／資訊技術（企業管理端） | OT covers shop-floor PLCs, sensors, and CNCs; IT covers ERP, databases, and enterprise networks.<br>*OT 指產線機台與控制層；IT 指企業資源規劃、資料庫與辦公網路層。* |
| **PLC / CNC** | Programmable Logic Controller / Computer Numerical Control | 可程式邏輯控制器／電腦數值控制（工具機控制器） | Core industrial hardware controllers executing machine logic and motion trajectories.<br>*執行產線自動化邏輯控制與精密加工路徑的核心工業控制器。* |
| **MES** | Manufacturing Execution System | 製造執行系統 | Shop-floor software tracking work orders, WIP routing, cycle times, and quality records.<br>*管控現場工單派工、在製品流轉、週期時間與品質履歷的核心系統。* |
| **ETL** | Extract, Transform, Load | 資料擷取、轉換與載入 | Data pipeline process that pulls raw machine telemetry, cleans anomalies, and loads structured data into DBs.<br>*從機台擷取原始數據、清洗格式異常並寫入資料庫的資料處理管線。* |
| **CR** | Change Request | 需求變更單（追加變更） | Formal commercial request to alter scope, schedule, or cost after SOW execution.<br>*合約簽訂後，針對新增功能或規格調整所提出之額外計價變更申請。* |
| **KPI / UAT** | Key Performance Indicator / User Acceptance Testing | 關鍵績效指標／使用者驗收測試 | Quantifiable metrics used to validate whether the delivered system meets contractual acceptance gates.<br>*用來客觀判定系統是否符合合約結案標準的量化指標與最終驗收測試。* |
| **O&M / SOP** | Operations & Maintenance / Standard Operating Procedure | 營運與維護／標準作業程序 | Ongoing system administration, calibration, and step-by-step operational guidelines post-handover.<br>*系統交付後的日常運作管理，以及供內部人員依循執行的標準操作手冊。* |
| **SKU** | Stock Keeping Unit | 最小存貨單位（料號／產品型號） | Distinct product part number or recipe configuration produced on a manufacturing line.<br>*產線所生產的不同產品料號或對應的製程參數規格。* |
| **OPC-UA / API** | Open Platform Communications Unified Architecture / Application Programming Interface | 開放平台通訊統一架構／應用程式介面 | Standardized industrial machine-to-machine protocol and software data-exchange interface.<br>*工業設備跨平台通訊標準協定，以及軟體系統間交換資料的標準介面。* |
| **PoC** | Proof of Concept | 概念驗證（小規模試驗） | Small-scale technical trial to verify feasibility prior to full production deployment.<br>*正式全面導入前，在局部產線或離線環境驗證技術可行性的前期試驗。* |
| **CIM / SECS-GEM** | Computer-Integrated Manufacturing / SEMI Equipment Communications Standard - Generic Equipment Model | 電腦整合製造／半導體設備通訊標準協定 | Fab-level automation engineering teams and standard semiconductor tool-to-host communication protocols.<br>*晶圓廠／封測廠負責全廠自動化的資訊工程團隊，以及半導體機台標準通訊協定。* |
| **OSAT** | Outsourced Semiconductor Assembly and Test | 委外半導體封裝與測試（專業封測代工廠） | Specialized semiconductor packaging and testing facilities (e.g., ASE, SPIL).<br>*專業積體電路封裝與測試代工廠。* |

---

# License｜授權條款

![BY NC SA](../../../../img/Cc-by-nc-sa.png)     
15-Minute Project Kick-off Quick Screening Checklist (Gate 0) © 2026 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
專案啟動 15 分鐘快篩檢核表 © 2026 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

