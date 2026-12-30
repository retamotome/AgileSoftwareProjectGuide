# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../../../README.md)  

> **Document Purpose / 文件定位:**\
> This handbook provides an end-to-end technical governance framework for AI, Digital Twin, and automation integration projects across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and mixed-generation production lines. All checklists, RFP confirmation forms, exception specs, and SOW clauses are ready for immediate deployment in global or cross-border vendor engagements. Each document includes a tailored **Maturity Applicability & Calibration Matrix** at the end.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋離散組裝／EMS、精密機械、汽車零組件及跨世代混合產線）提供從初期廠商評估、高層對齊、RFP 招標、SOW 合約鎖死到最終 UAT 驗收的全生命週期技術治理框架。每份文件末均附有專屬的「不同製造業成熟度適用度與微調對照表」。*

## Doc 01｜15-Minute Project Kick-off Quick Screening Checklist (Gate 0) <br>專案啟動 15 分鐘快篩檢核表  

Review these 8 checkpoints during the first 15 minutes of a Kick-off or vendor review. Any answer of *"we'll figure that out later"* or *"out of scope"* triggers a **High-Risk Red Flag** that must be resolved in the SOW prior to contract signing.\
*在專案啟動會議或廠商提案複審的前 15 分鐘逐條核對以下 8 項指標；只要任何一項對方回答「之後再看」或「不含在本次範圍」，即標記為**高風險紅燈**，必須先補進合約再簽約。*

### Part 1: System Boundaries & Engineering Baselines (\~9 Mins) / 第一部分：系統邊界與工程底線

| Check Item / 檢核項目 | Live Verification Question / 現場確認問題 | Pass Criteria (Green Light) / 通過標準（綠燈條件） | Status / 狀態 |
| :--- | :--- | :--- | :--- |
| **1. Data Cleansing & OT/IT Ownership**<br>*資料清潔與 OT/IT 責任邊界* | Who owns historical data cleansing, PLC/MES tag mapping, and missing-value filtering? At what data-loss or latency threshold does the system halt predictions and raise an alert?<br>*歷史資料清洗、機台點位映射與缺漏值過濾算誰的工時？斷訊或延遲超過多少時，系統會暫停預測並告警？* | SOW explicitly assigns preprocessing/ETL effort and defines missing-data thresholds (strictly prohibiting silent imputation with default values).<br>*SOW 明確切分前處理歸屬，並定義缺漏容忍閾值（禁止用預設值硬算）。* | ☐ |
| **2. Fault Isolation & Station Bypass**<br>*故障隔離與工站降級旁路* | If the new system crashes, lags, or outputs bad commands, can affected stations or lines revert to legacy/manual mode within **30 seconds** (or **$< 500\text{ ms}$** for inline Takt-critical interlocks) without halting production?<br>*若新系統當機、延遲或算錯，產線能否在 **30 秒內**（高速在線聯鎖工站須 **$< 500\text{ ms}$**）無縫退回舊模式而不影響生產節拍？* | Decoupled sidecar design with physical/logical bypass; network or service outages do not stall baseline Takt time.<br>*具備物理／邏輯旁路，斷網或停服務時不拖垮既有產線節拍（Takt time）。* | ☐ |
| **3. High-Mix & Shop-Floor Edge Cases**<br>*多品種與現場例外流程覆蓋* | Does the system natively handle our top 5 shop-floor variations from the past 6 months (frequent SKU changeovers, urgent preemptions, operator overrides, material lot swaps)?<br>*過去半年最常發生的 5 種現場變化（頻繁換線、急單插單、手動微調、材料換批），系統架構有內建狀態處理嗎？* | State machine natively supports exception states and audit-logged manual overrides without post-hoc CR fees.<br>*系統狀態機內建例外處理與人工覆寫稽核日誌，非靠事後加價客製。* | ☐ |
| **4. Objective Acceptance Baseline**<br>*客觀驗收基準線（Baseline）* | Anchored to pre-deployment baselines, which 3 quantitative KPIs must be sustained over **30 consecutive working days** with zero on-site/remote vendor tuning to pass UAT?<br>*相比導入前基準數據，結案時要用哪 3 個量化指標、在連續 **30 個工作天**「無廠商駐點或遠端調參」下達標才算驗收？* | Pre-deployment baseline locked before signing; UAT requires 30 consecutive unattended working days.<br>*簽約前鎖定導入前 Baseline，驗收條件包含連續 30 個工作天無人工干預達標。* | ☐ |
| **5. O&M Decoupling & Autonomy**<br>*維運解耦與自主修改權* | After vendor withdrawal, can internal engineers add new machine nodes, adjust alert thresholds, or retrain models without paying extra consulting fees?<br>*廠商撤場後，內部工程師在不付額外顧問費的前提下，能自行新增機台節點、改告警閾值或重訓模型嗎？* | White-box config UI and SOP manuals delivered; holdback release requires an autonomous internal change test.<br>*交付白盒參數介面與手冊，尾款條件包含「由內部人員獨立完成一次變更實測」。* | ☐ |

### Part 2: Sales-Pitch Stress Test (\~6 Mins) / 第二部分：簡報話術壓力測試

| Sales Pitch / 話術包裝 | Counter-Question / 現場反問句 | Red Flag Trigger / 拆穿標準（紅燈警訊） | Status / 狀態 |
| :--- | :--- | :--- | :--- |
| **6. "Plug-and-Play OPC-UA / Standard API"**<br>*「標準通訊協定／API 無痛對接」* | Are legacy PLC/CNC protocol translation, firmware version normalization, and auto-reconnect in your deliverables or our internal IT/OT prerequisites?<br>*舊機台協定轉譯、韌體版本差異處理與斷線重連，是寫在你們的交付清單，還是算我們內部的前置作業？* | Vendor only provides raw API specs and pushes all edge-to-cloud ETL effort onto internal teams.<br>*對方只提供空白 API 文件，把轉譯與介接工時全推給內部團隊。* | ☐ |
| **7. "Turnkey Industry Replication"**<br>*「同業標竿直接複製導入」* | In your reference deployment, what was the worst data-vs-floor discrepancy or false-alarm spike in the first 6 months post-go-live, and how was it resolved?<br>*同業案例上線後前半年，發生過最嚴重的一次「系統與現場帳料不符或誤報飆升」是什麼原因？當時怎麼解的？* | Vendor cannot cite concrete post-go-live anomalies and pivots back to UI/dashboard demos.<br>*對方答不出具體異常案例，只強調畫面與簡報展示效果。* | ☐ |
| **8. "Free / Discounted PoC"**<br>*「PoC 免費／優惠驗證」* | If we move this PoC to our highest-mix or oldest line and remove your on-site engineers' manual tuning, which features degrade or fail immediately?<br>*如果把這次 PoC 搬到我們換線最頻繁或最舊的產線，拿掉你們駐點工程師的手動調參，哪些功能會當場失效？* | Vendor cannot quantify accuracy or stability degradation under unattended conditions.<br>*對方無法說明無駐點狀態下的準確率與穩定度降幅。* | ☐ |

### 15-Minute Decision Rules / 15 分鐘判讀規則

* **All 8 Green / 8 項全綠燈:** Boundaries are clear; proceed to SOW drafting and schedule alignment. / *系統邊界清晰，可進入正式 SOW 條款與時程確認。*
* **1–2 Red Flags (Items 1, 3, 6) / 1～2 項紅燈（集中於第 1、3、6 項）:** Data/workflow misalignment; mandate fixed-cap quotes for ETL and edge-case handling before signing. / *資料與流程未對齊，要求廠商在報價單內單獨列出資料清洗與例外處理的固定工時上限。*
* **Any Red Flag in Items 2, 4, 5 / 第 2、4、5 項任一紅燈:** Structural high risk; hold contract signing or restrict to offline shadow-mode testing until fallback, baseline UAT, and autonomous O&M are secured. / *結構性高風險，未補上降級機制、客觀 Baseline 與自主維運測試前，建議暫緩簽約或僅限離線測試。*

### Doc 01 Applicability & Calibration by Manufacturing Maturity / Doc 01 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier / 製造業成熟度類型 | Applicability / 適用度 | Core Focus Areas / 最該保留的核心檢核 | Calibration & Adjustments / 微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Items 1, 3, 6 (Legacy dirty data cleansing, paper-to-digital gaps, manual operator overrides).<br>*重點鎖定舊機台髒資料清理、紙本轉數位斷層與老師傅手動覆寫。* | Use as-is; keep 30-second fallback threshold.<br>*無需修改，維持 30 秒降級門檻即可。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍、多品種）* | **95% High Fit**<br>*95% 高度適用* | Items 2, 3, 8 (Station bypass under fast Takt time, high-mix SKU changeovers, unattended PoC stress test).<br>*重點鎖定高速節拍下的工站旁路、多品種頻繁換線與無駐點壓力測試。* | Tighten Item 2 question from 30 seconds to **$< 500\text{ ms}$ inline interlock bypass**.<br>*將第 2 題降級時間收緊為「在線聯鎖工站 **$< 500\text{ ms}$** 旁路」。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **90% High Fit**<br>*90% 高度適用* | Items 1, 5, 6 (CNC/PLC protocol translation, firmware differences, autonomous node expansion).<br>*重點鎖定控制器協定轉譯、韌體差異與內部自主新增機台節點。* | Add a sub-check under Item 1 on **high-frequency sampling synchronization (e.g., $\ge 1\text{ kHz}$ vibration/current)**.<br>*在第 1 題補充「高頻採樣同步延遲（如 $\ge 1\text{ kHz}$ 振動／電流）」確認。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **65% Selective Use**<br>*65% 選擇性適用* | Items 2, 4, 5 (Zero-scrap isolation, unattended stability, white-box rule configurability).<br>*保留零報廢隔離、無駐點穩定度與白盒規則配置能力。* | Skip basic ETL questions (internal CIM team owns data pipelines); replace Item 6 with **SECS/GEM concurrency & cybersecurity air-gap checks**.<br>*略過基礎資料清洗（內部 CIM 團隊自理）；第 6 題改問「SECS/GEM 高併發與資安隔離」。* |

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

