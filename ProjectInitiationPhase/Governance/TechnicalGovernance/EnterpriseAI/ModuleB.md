# Technical Governance Expansion Handbook: Enterprise AI/SaaS Deployment & R&D Exploration <br>企業 AI／SaaS 導入與 R&D 探索期技術治理擴充手冊  

## Module B — Lightweight R&D Exploration Gates <br>模組 B — 研發探索期輕量版關卡

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../README.md)  


> **Document Purpose / 文件定位：**\
> This expansion handbook extends the core technical governance framework to two distinct operational domains: **(Module A) Enterprise AI, SaaS, and System Integrator (SI) Deployments** across non-manufacturing sectors (e.g., financial services, healthcare, corporate IT), and **(Module B) Early-Stage R&D and Proof-of-Concept (PoC) Exploration** where fixed commercial baselines do not yet exist. Each document is structured with industry-standard English technical terminology first, paired with Traditional Chinese (Taiwanese enterprise & engineering terminology), and concludes with a tailored **Industry & Scenario Applicability Matrix**.\
> _本擴充手冊為核心技術治理框架之延伸模組，涵蓋兩大應用領域：**（模組 A）非製造業之大型企業 AI、SaaS 與系統整合商（SI）導入專案**（如金融業、醫療體系、大型企業內部資訊系統），以及 **（模組 B）尚未建立固定商業基準線（Baseline）之前期研發探索與概念驗證專案（R&D / PoC）**。全書以國際標準英文技術術語為主、台灣繁體中文專業用語為輔，並於各文件末附上專屬之 **「產業／情境適用建議表」**_。  

---

## Module B-1 | Lightweight Stage-Gate Governance for R&D & PoC Exploration <br>模組 B-1｜研發探索期（R&D / PoC）輕量版 Stage-Gate 檢核機制

> **Design Principle / 設計原則：**\
> Early-stage R&D projects lack established commercial baselines. Imposing a 30-day unattended production UAT prematurely stifles experimentation, whereas zero governance invites open-ended budget burn. R&D initiatives therefore employ a lightweight **3-Gate Governance Model** anchored on **Time-Boxes, Budget Caps, and Explicit Kill Criteria**.\
> *研發探索期（R&D）尚未建立穩定的商業基準線（Baseline），若硬套「30 天無駐點上線驗收」會扼殺創新試錯；但若完全不設邊界，極易演變成無限期燒錢的無底洞。因此，R&D 專案改用 **「時限（Time-Box）＋ 預算上限 ＋ 殺止條件（Kill Criteria）」** 的 3 關卡輕量治理機制。*

| Gate <br>關卡 | Phase Name <br>階段名稱 | Time-Box & Budget Cap <br>時限與預算上限 | Core Validation Hypothesis <br>核心驗證假設（取代固定 Baseline） | Explicit Kill Criteria (Stop-Loss Triggers) <br>明確殺止條件（觸發即停損） |
| :--- | :--- | :--- | :--- | :--- |
| **R&D Gate 1** | **Data Feasibility & Signal-to-Noise Check**<br>*資料可行性與信噪比快篩* | **2 – 3 Weeks / 週**<br>Internal engineering hours or minimal fixed discovery fee.<br>*僅限內部工時或極小額固定資料探勘費。* | Using raw 3–6 month historical dirty data (not vendor-curated samples), is feature completeness and signal-to-noise ratio sufficient to support modeling?<br>*拿過去 3–6 個月的真實歷史髒資料（非廠商精選樣本），關鍵特徵的完整度與信噪比（SNR）是否足以支撐建模？* | 1\. Critical field missing rate $> 30\%$ with no low-cost remediation within 1 month;<br>2. Insufficient historical target/anomaly events ($< 10$ cases in 6 months) for statistical validation.<br>*1. 關鍵欄位缺漏率* $> 30\%$ *且無法在 1 個月內低成本補齊；<br>2. 歷史目標／異常事件樣本過少（如半年不到 10 筆），無法做統計驗證。* |
| **R&D Gate 2** | **Offline Shadow-Mode Experiment**<br>*離線影子模式對照實驗* | **4 – 6 Weeks / 週**<br>Fixed-price micro-PoC contract; strictly no open-ended T&M billing.<br>*固定總價小額 PoC 合約，嚴禁開放式按人天計費（T&M）。* | Running in **shadow mode** completely decoupled from live control/transactions, how do model predictions compare against senior human experts or simple rule-based heuristics?<br>*在**完全不接入正式生產／交易控制鏈**的前提下，將模型接上即時資料流跑「影子預測（Shadow Mode）」，對比資深專家人工判斷或簡單規則引擎的表現。* | 1\. After 2 weeks in shadow mode, core metrics remain inferior to simple rules or human heuristics;<br>2. Every SKU/scenario shift requires manual vendor parameter retuning.<br>*1. 影子測試 2 週後，核心指標仍顯著劣於現有簡單規則或人工經驗；<br>2. 每次換批號／換情境都必須由廠商工程師手動重新校正。* |
| **R&D Gate 3** | **Productionization & Graduation Gate**<br>*工程化落地成本與轉正式案評估* | **1-Week Review / 1 週評估**<br>Executive decision to **Kill, Pivot, or Graduate** to full governance (Module A / Master Handbook).<br>*決定「終止、轉向、或轉入正式模組 A／主手冊合約」。* | When factoring in 24/7 reliability, 30s fallback bypass, edge-case state machines, IAM/security, and internal O&M, does total TCO still yield positive ROI?<br>*若將此 PoC 轉為 24/7 穩定服務，補齊「30 秒備援機制、異常狀態機、資安權限與內部自主維護」所需的真實總持有成本（TCO）是否仍符合 ROI？* | 1\. Productionization effort/cost exceeds $3\times$ PoC estimates;<br>2. No viable 30-second bypass can be engineered to protect core operations.<br>*1. 工程化補洞成本超過 PoC 階段預估的* $3\times$ *以上；<br>2. 無法設計出不影響既有核心業務的 30 秒備援機制。* |

### Industry & Scenario Applicability Matrix (Module B-1) <br>產業與情境適用建議表

| Industry / Scenario<br>*產業與應用情境* | Applicability<br>*適用程度* | Gate Calibration & Stop-Loss Focus<br>*關卡調校與停損重點* |
| :--- | :--- | :--- |
| **New AI / ML Algorithm Exploration (All Industries)**<br>*跨產業全新 AI／機器學習演算法探索（無前例可循）* | **Highly Recommended**<br>*高度適用（必備）* | Enforce **Gate 1** strictly before signing any vendor PoC; over 60% of failed industrial/enterprise AI projects fail due to raw data signal quality, not algorithm choice.<br>*簽署任何廠商 PoC 前務必先跑完 **Gate 1**；超過 60% 的企業 AI 失敗主因在於原始資料信噪比不足，而非演算法本身。* |
| **Digital Twin & Physics/Process Simulation Pilots**<br>*數位孿生與物理／製程模擬試驗* | **Highly Recommended**<br>*高度適用* | Focus **Gate 3** on sensor latency and bi-directional integration TCO—preventing a visually impressive 3D PoC from stalling when scaling from 1 machine to 50 machines.<br>*將 **Gate 3** 聚焦於感測器延遲與雙向控制整合的 TCO，防止「單機 3D 展示很炫、擴展到 50 台機台時架構崩潰」的陷阱。* |
| **Internal Innovation Labs / Sandbox Prototyping**<br>*企業內部創新實驗室或沙盒原型開發* | **Recommended**<br>*適用（可簡化）* | Use **Gate 1 + Gate 2** as lightweight sprint review milestones to prevent internal R&D teams from over-engineering models without business validation.<br>*將 **Gate 1 ＋ Gate 2** 作為內部研發團隊的敏捷里程碑，避免工程師在缺乏業務驗證下過度追求模型複雜度。* |
| **Mature Commercial Software Replacement (e.g., ERP/CRM)**<br>*成熟商業套裝軟體替換（如標準 ERP/CRM 導入）* | **Low / Skip**<br>*不適用（請直接用模組 A）* | Do not run R&D PoCs for proven commercial software; proceed directly to **Module A** RFP boundary confirmation and SOW contracting.<br>*成熟商業軟體無須走 R&D 探索關卡，請直接採用**模組 A** 進行招標邊界確認與合約簽署。* |

---

## Module B-2 | 4 Lightweight Protection Clauses for R&D / PoC Contracts <br>模組 B-2｜R&D 探索期合約（PoC Agreement）必備 4 條輕量防護條款

### 1. Fixed-Price Time-Box Cap Clause <br>固定總價與時限上限條款

> *"This PoC engagement is executed on a strictly fixed-price, fixed-duration (`[X]` weeks) basis. Regardless of actual data cleansing, feature engineering, or model tuning effort incurred, Vendor shall not claim additional fees, and the engagement shall conclude upon delivery of the empirical evaluation report at the expiration of the time-box."*\
> 「本 PoC 專案採固定總價與固定週期（`[X]` 週）結算，無論實驗過程中資料清洗、特徵工程或模型調校耗費多少工時，乙方均不得請求追加費用；時限屆滿時依實際產出之實證評估報告結案。」

### 2. Mandatory Shadow-Mode Isolation Clause <br>強制性影子模式隔離條款  

> *"During the PoC phase, all model outputs shall be restricted to offline dashboards or read-only shadow logs and are strictly prohibited from writing control commands or automated transactions into Buyer's live production equipment (PLC/MES) or core enterprise systems (ERP/Core)."*\
> 「PoC 期間所有模型輸出僅限於離線看板或唯讀影子日誌（Shadow Logs）比對，嚴禁直接寫入甲方正式生產設備（PLC/MES）或核心業務系統（ERP/Core）之控制指令或交易紀錄。」

### 3. Artifact & Cleansed Data Ownership Clause <br>實驗成果與髒資料清洗資產歸屬條款

> *"Upon PoC completion, Vendor shall deliver all data cleansing scripts, feature engineering documentation, and raw error analysis reports. Even if the project does not graduate to full production deployment, Buyer retains full ownership and perpetual usage rights over the cleansed datasets and derived feature logic."*\
> 「PoC 結束時，乙方須交付完整之資料清洗腳本、特徵工程邏輯說明及原始錯誤分析報告（Error Analysis）；即使本案未進入正式導入階段，甲方仍保有上述清洗後資料集與衍生特徵邏輯之完整所有權與永久使用權。」

### 4. No Automatic Lock-In for Production Phase Clause <br>無自動續約承諾條款

> *"Successful completion of this PoC creates no legal or commercial obligation for Buyer to award the production deployment contract to Vendor. Should Buyer elect to proceed to production, Vendor must re-quote and contract under the full technical boundaries and SOW clauses of Module A (or the Master Manufacturing Governance Handbook)."*\
> 「本 PoC 驗證通過並不構成甲方必須與乙方簽訂正式導入合約之法律或商業義務；若甲方決定進入正式導入階段，乙方須依據本手冊模組 A（或製造業主手冊）之完整技術邊界與 SOW 條款重新報價與議約。」

### Industry & Scenario Applicability Matrix (Module B-2) <br>產業與情境適用建議表

| Industry <br>Scenario<br>*產業與應用情境* | Applicability<br>*適用程度* | Legal & IP Calibration Notes<br>*法務與智慧財產權調校建議* |
| :--- | :--- | :--- |
| **Paid Vendor PoCs / External AI Startups**<br>*付費委託外部 AI 新創或技術廠商進行概念驗證* | **Highly Recommended**<br>*高度適用（必備）* | Enforce **Clause 3 (Cleansed Data Ownership)** and **Clause 4 (No Lock-In)** strictly—many AI startups price PoCs cheaply to lock in high-margin production contracts.<br>*務必嚴格執行**第 3 條（清洗後資料資產歸屬）與**第 4 條（無自動綁約）——許多外部 AI 廠商以低價 PoC 搶進，目的在於綁定後續高毛利正式合約。* |
| **University / Research Institute Collaborations (產學合作)**<br>*大專院校或研究機構（如工研院等）技術合作案* | **Highly Recommended**<br>*高度適用（須微調 IP）* | Retain **Clause 1** and **Clause 2**; modify **Clause 3** to distinguish between Buyer's proprietary data/feature logic (Buyer IP) and academic background algorithms (Shared/Licensed IP).<br>*保留**第 1 條**與**第 2 條**；**第 3 條**可微調為「甲方資料與特徵工程歸甲方所有，學研單位既有基礎演算法採非專屬授權」。* |
| **Free / Zero-Cost Vendor Trials**<br>*廠商免費提供之試用或概念展示* | **Recommended**<br>*適用（重點在 NDA 與隔離）* | Even for free PoCs, enforce **Clause 2 (Shadow Isolation)** and **Clause 3 (Data Ownership/Deletion)** so proprietary shop-floor or customer data does not leak.<br>*即使是免費試用，仍須簽署**第 2 條（影子隔離）與**第 3 條（資料歸屬與銷毀義務），防止廠內機敏製程或客戶資料外流。* |
| **Joint Venture / Strategic Co-Creation**<br>*策略聯盟或合資共同開發新產品* | **Moderate / Adapt**<br>*部分適用（須改寫 IP 條款）* | Replace **Clause 3** and **Clause 4** with revenue-sharing or joint-IP commercialization agreements.<br>*需將**第 3 條**與**第 4 條**替換為雙方共同商業化之利潤分配或智慧財產權共有協議。* |

---

# License｜授權條款

![BY NC SA](../../../../img/Cc-by-nc-sa.png)     
Lightweight R&D Exploration Gates © 2027 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
研發探索期輕量版關卡 © 2027 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

