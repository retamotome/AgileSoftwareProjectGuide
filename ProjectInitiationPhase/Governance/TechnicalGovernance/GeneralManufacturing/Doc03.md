# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  
## Doc 03｜Technical Boundary & Delivery Commitment Confirmation Form (Gate 2) <br>Doc 03｜技術邊界與交付承諾確認表   

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../README.md)  

> **Document Purpose / 文件定位：**\
> This handbook establishes an end-to-end technical governance and procurement risk-mitigation framework for AI, Digital Twin, and automation integration initiatives across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and brownfield/greenfield mixed-generation shop floors. Drafted with **authoritative English engineering and contractual terminology as the primary language** alongside Taiwanese industrial Traditional Chinese, all checklists, RFP confirmation forms, exception state specifications, and SOW clauses are ready for immediate deployment in cross-border or Tier-1 SI engagements. Each document concludes with a tailored **Maturity Applicability & Calibration Matrix**.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋電子組裝／EMS、精密機械、汽車零組件及跨世代混合產線）建立全生命週期的技術治理與採購風險控管框架，涵蓋前期廠商技術評估、管理層對齊、RFP 招標規格鎖定、SOW 合約防雷條款及最終 UAT 穩定度驗收。全冊以**精準的英文工程與合約法務術語為主體**，輔以台灣製造業與系統整合（SI）實務繁體中文用語，可直接套用於跨國專案或一級系統整合商發包作業；每份文件末均附有專屬的「不同製造業成熟度適用度與參數微調對照表」。*

---

## Description <br>說明  

**Project Name / 專案名稱:** `[Enter Project Name / 填入專案名稱]`\
**Vendor Legal Name / 投標廠商名稱:** `[To be completed by Vendor / 由廠商填寫]`\
**Submission Date / 填表日期:** `2026 - [MM] - [DD]`

> **Instructions to Vendor / 填表說明（給廠商）：**\
> This confirmation form shall be incorporated as an integral exhibit to the formal Statement of Work (SOW). Please select one option for each of the 6 technical boundaries and 3 pre-contract deliverables below. If selecting **"B (Conditional)"** or **"C (Excluded)"**, you must specify the rationale and cost impact in the right column; otherwise, the item shall be deemed **unconditionally included in your base quote**.\
> *本確認表將作為正式合約工作說明書（SOW）之不可分割附件。請針對下列 6 項技術邊界與 3 項交付附件逐一勾選；若勾選「B（有條件）」或「C（不含）」，務必於右欄寫明原因與對應報價，否則一律視為**無條件納入本次標準報價範圍**。*

### Section 1: Core Technical Boundaries & Delivery Commitments (6 Mandatory Items) <br>一、核心技術邊界與系統交付承諾

| No. <br>編號 | Check Item <br>檢核項目 | Mandatory Technical Baseline <br>本案具體規格與底線要求 | Vendor Commitment (Select One)<br>*廠商承諾表態（單選）* | Vendor Remarks <br>Conditions & Pricing (Required if B or C)<br>*廠商說明／例外條件與對應報價* |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Data Ingestion & OT/IT Preprocessing**<br>*資料介接與前處理責任* | Includes bidirectional data acquisition, protocol/schema translation, missing-value filtering, and auto-reconnect with existing ERP/MES/machines (`[List Models/Protocols]`); defines missing-data thresholds to halt inference and alert rather than imputing defaults.<br>*含與既有 ERP/MES/機台之資料擷取、協定與欄位轉譯、缺漏過濾及斷線重連；定義缺漏容忍門檻值，超標須警報並暫停推論（嚴禁以預設值估算）。* | ☐ A. Fully Included in Base Quote<br>*完全納入標準報價*<br>☐ B. Conditionally Included<br>*有條件納入（詳右欄）*<br>☐ C. Excluded from Base Quote<br>*不含於本次報價* |  |
| **2** | **High-Mix & Shop-Floor Exception Coverage**<br>*多樣化與現場例外狀態覆蓋* | Architecture natively supports state handling and audit logs for all 6 scenarios in Exhibit "High-Mix & Shop-Floor Exception Scenarios" (urgent preemption, frequent changeovers, operator overrides, material lot swaps, cross-shift rollover, edge glitches) at zero extra CR cost.<br>*系統架構須內建附件《多樣化與產線高頻例外情境清單》之狀態機處理與人工覆寫權限紀錄，不另計客製費。* | ☐ A. Fully Included in Base Quote<br>*完全納入標準報價*<br>☐ B. Conditionally Included<br>*有條件納入（詳右欄）*<br>☐ C. Excluded from Base Quote<br>*不含於本次報價* |  |
| **3** | **Fault Isolation & Seamless Bypass**<br>*故障隔離與無縫備援機制* | Decoupled sidecar architecture with physical/logical bypass; existing lines/stations revert seamlessly to legacy/manual mode within **30 seconds** ($< 500\text{ ms}$ for inline Takt-critical interlocks) upon failure; verified via live unplug/kill test.<br>*採外掛解耦架構並具繞道機制機制；異常時既有產線須於 **30 秒內**（高速關鍵連鎖站點* $< 500\text{ ms}$ *）無縫切換回原模式，且須通過現場拔線／中斷服務破壞性測試。* | ☐ A. Fully Included in Base Quote<br>*完全納入標準報價*<br>☐ B. Conditionally Included<br>*有條件納入（詳右欄）*<br>☐ C. Excluded from Base Quote<br>*不含於本次報價* |  |
| **4** | **30-Day Unattended UAT Stability Run**<br>*無駐點連續 30 天驗收* | Anchored to pre-deployment baselines; system must run on live production for **30 consecutive working days** with zero on-site or remote vendor tuning while achieving target KPIs to pass UAT.<br>*鎖定導入前 Baseline，系統須在無廠商駐點或遠端人工校正下，於真實產線連續穩定運作 **30 個工作天**並達成預設量化指標。* | ☐ A. Fully Included in Base Quote<br>*完全納入標準報價*<br>☐ B. Conditionally Included<br>*有條件納入（詳右欄）*<br>☐ C. Excluded from Base Quote<br>*不含於本次報價* |  |
| **5** | **Change Request (CR) Rate & Effort Cap**<br>*需求變更（CR）費率上限* | All reasonable implementation details required to achieve agreed business objectives are included; verified out-of-scope CRs follow fixed man-day rates with a maximum effort variance cap of `15%`.<br>*凡達成合約業務目標之合理實作細節均屬標準交付；確屬新增需求者依固定費率表計價，且單案工時上限不超過預估基準之 `15%`。* | ☐ A. Fully Included in Base Quote<br>*完全納入標準報價*<br>☐ B. Conditionally Included<br>*有條件納入（詳右欄）*<br>☐ C. Excluded from Base Quote<br>*不含於本次報價* |  |
| **6** | **Autonomous O&M & Holdback Release Test**<br>*自主維護解耦與尾款實測* | Deliver white-box config UI, DB schema, and SOP manuals; final holdback (`20%–30%`) release requires Buyer's internal engineers to independently execute a machine-node addition, SKU parameter import, or threshold update test without Vendor assistance.<br>*交付白盒參數介面、資料庫 Schema 與操作手冊；尾款留置金（`20%–30%`）請款前提包含由我方工程師在無廠商協助下獨立完成一次變更實測。* | ☐ A. Fully Included in Base Quote<br>*完全納入標準報價*<br>☐ B. Conditionally Included<br>*有條件納入（詳右欄）*<br>☐ C. Excluded from Base Quote<br>*不含於本次報價* |  |

### Section 2: Mandatory Pre-Contract Exhibits (3 Gates) <br>二、簽約前必附文件確認

| No. <br>編號 | Required Exhibit <br>必附文件名稱 | Required Contents <br>文件具體內容要求 | Submission Status <br>廠商提供狀態 | Target Date <br>Remarks <br>預計補齊日期與備註 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Project RACI Matrix**<br>*專案責任矩陣* | Explicitly assigns Responsible (R) and Accountable (A) owners for data cleansing, OT network cabling, firewall/access provisioning, and troubleshooting.<br>*逐項切分「資料清洗、OT 網路拉線、防火牆權限開通、異常排除」由雙方何人負責與核准，避免責任模糊。* | ☐ Attached <br>*已檢附*<br>☐ Before Negotiation <br>*議價前補齊* |  |
| **2** | **Pre-Deployment Baseline Sheet**<br>*導入前基準數據確認表* | Jointly audited 3-month historical production metrics (yield, changeover time, OEE, false-alarm rate) serving as the sole UAT benchmark.<br>*雙方共同盤點並簽認過去 3 個月真實產線基準值，作為 UAT 驗收唯一對照基準。* | ☐ Agreed to Audit Pre-Sign <br>*同意盤點*<br>☐ Alternative Proposed <br>*另有建議* |  |
| **3** | **Fixed Rate Card & O&M Cap Quote**<br>*固定人天費率與保固維護報價表* | Locks engineering man-day rates for the project and 2 years post-warranty, plus an annual maintenance cap (recommended $\le 10\%–15\%$ of contract value).<br>*鎖定專案期間及保固後 2 年內人天單價，以及年度維護費上限（建議不超過合約總價 `10%–15%`）。* | ☐ Attached <br>*已檢附*<br>☐ Before Negotiation <br>*議價前補齊* |  |

### Section 3: Vendor Authorized Sign-Off <br>三、廠商授權代表簽署確認

The undersigned hereby certifies that all selections and statements above are accurate and agrees that these commitments shall be incorporated directly into the formal SOW. In the event of any conflict between the SOW and this form, the provision more favorable to the Buyer shall prevail.\
*茲確認本表所填寫之勾選項目與說明均屬實，並同意上述承諾事項將直接轉載納入正式合約工作說明書（SOW）條文；若正式合約條文與本表有衝突，以對買方較有利之約定為準。*

* **Vendor Authorized Signature & Stamp / 廠商授權代表簽章:** `______________________`
* **Title & Contact Phone / 職稱與聯絡電話:** `______________________`
* **Date / 簽署日期:** `2026 - [MM] - [DD]`

### Doc 03 Applicability & Calibration by Manufacturing Maturity <br>Doc 03 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier <br>製造業成熟度類型 | Applicability <br>適用度 | Highest-Leverage Checkboxes <br>最關鍵的必答勾選項目 | Calibration & Adjustments <br>微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠射出、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Items 1, 2, 6 (Legacy data preprocessing, manual override states, autonomous parameter updates).<br>*重點鎖定舊機台資料前處理、人工覆寫狀態與自主參數更新。* | Use verbatim; vendors most frequently mark Option B/C on Item 1 (Data Cleansing).<br>*無需修改；傳產比價時廠商最常在第 1 項（資料清洗）勾選 B 或 C。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍時間、多樣化）* | **95% High Fit**<br>*95% 高度適用* | Items 2, 3, 6 (High-mix changeover states, $< 500\text{ ms}$ station bypass, self-service SKU recipe import).<br>*重點鎖定多樣化換線狀態、* $< 500\text{ ms}$ *工作站繞道機制與自助匯入新料號參數。* | Specify exact MES/SMT/AOI protocol names (e.g., IPC-CFX, Hermes, Modbus) in Item 1.<br>*在第 1 項明確填入產線通訊協定名稱（如 IPC-CFX、Hermes、Modbus）。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **90% High Fit**<br>*90% 高度適用* | Items 1, 3, 6 (CNC/robot controller protocol adapters, hardware safety interlock bypass, adding new machine nodes).<br>*重點鎖定控制器協定轉譯、硬體安全串聯繞道機制與新增機台節點實測。* | Add **Edge Hardware BOM & Spare-Part Warranty** to Section 2 Pre-Contract Exhibits.<br>*在第二部分必附文件中增列「邊緣運算硬體清單（BOM）與備品保固表」。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **70% Selective Use**<br>*70% 選擇性適用* | Items 3, 4, 5 (Zero-scrap fail-safe bypass, 30-day unattended fab run, CR rate cap).<br>*重點鎖定零報廢繞道機制、30 天無駐點運轉與 CR 費率上限。* | Replace Item 1 (Data Cleansing) with **SECS/GEM / EAP Interface Spec & Data-Retention Compliance**.<br>*將第 1 項替換為「SECS/GEM／EAP 介面規範與資安留存合規要求」。* |

### Doc 03 Technical Abbreviations & Glossary <br>Doc 03 技術用語縮寫說明對照表

| Abbreviation <br>縮寫 | Full English Term <br>英文全名 | Taiwan Industrial Traditional Chinese <br>台灣製造與系統整合專業譯名 | Context & Functional Definition <br>本文件脈絡與實務定義 |
| :--- | :--- | :--- | :--- |
| **ERP** | Enterprise Resource Planning | 企業資源規劃系統 | Top-level corporate software managing purchasing, inventory, work-order release, and financials.<br>*掌管採購、庫存、工單開立與財務結算的企業核心資源管理系統。* |
| **DB Schema** | Database Schema | 資料庫結構說明書 | Blueprint defining tables, fields, data types, and relationships required for internal engineers to query or extend data.<br>*定義資料表、欄位格式與關聯性的架構文件，確保內部人員能自主擴充與查詢。* |
| **RACI** | Responsible, Accountable, Consulted, Informed | 專案責任分工矩陣（執行／當責／諮詢／知會） | Governance matrix assigning clear ownership for every task across Buyer and Vendor teams.<br>*明確劃分甲乙雙方每項任務由誰執行（R）與誰負最終責任（A）的治理工具。* |
| **SMT / AOI** | Surface-Mount Technology / Automated Optical Inspection | 表面黏著技術／自動光學檢測 | High-speed PCB assembly lines and automated vision inspection stations common in EMS factories.<br>*電子組裝廠常見的高速貼片產線與自動光學瑕疵檢測工作站。* |
| **IPC-CFX / Hermes** | IPC Connected Factory Exchange / The Hermes Standard | 工業電子互聯交換標準／赫爾墨斯板流通訊協定 | Open-standard M2M communication protocols for smart SMT assembly lines.<br>*智慧電子組裝產線通用的標準設備互聯（IPC-CFX）與上下游機台板流交握協定（Hermes）。* |
| **BOM** | Bill of Materials | 物料清單（硬體設備規格清單） | Detailed itemized list of edge servers, IPCs, sensors, and spare parts supplied under the contract.<br>*合約內交付之邊緣運算伺服器、工業電腦（IPC）、感測器與備品的詳細規格清單。* |
| **EAP** | Equipment Automation Program | 機台自動化控制程式 | Middleware software in automated fabs bridging SECS/GEM equipment interfaces with MES.<br>*高度自動化廠房中負責串接機台 SECS/GEM 介面與上層 MES 的自動化中介程式。* |


---

# License｜授權條款

![BY NC SA](../../../../img/Cc-by-nc-sa.png)     
Technical Boundary & Delivery Commitment Confirmation Form (Gate 2) © 2026 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
技術邊界與交付承諾確認表 © 2026 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

