# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  
## Doc 05｜6 Anti-Risk Clauses for Statement of Work (SOW) (Gate 3)  <br>Doc 05｜SOW 6 大防雷條款   

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../README.md)  

> **Document Purpose / 文件定位：**\
> This handbook establishes an end-to-end technical governance and procurement risk-mitigation framework for AI, Digital Twin, and automation integration initiatives across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and brownfield/greenfield mixed-generation shop floors. Drafted with **authoritative English engineering and contractual terminology as the primary language** alongside Taiwanese industrial Traditional Chinese, all checklists, RFP confirmation forms, exception state specifications, and SOW clauses are ready for immediate deployment in cross-border or Tier-1 SI engagements. Each document concludes with a tailored **Maturity Applicability & Calibration Matrix**.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋電子組裝／EMS、精密機械、汽車零組件及跨世代混合產線）建立全生命週期的技術治理與採購風險控管框架，涵蓋前期廠商技術評估、管理層對齊、RFP 招標規格鎖定、SOW 合約防雷條款及最終 UAT 穩定度驗收。全冊以**精準的英文工程與合約法務術語為主體**，輔以台灣製造業與系統整合（SI）實務繁體中文用語，可直接套用於跨國專案或一級系統整合商發包作業；每份文件末均附有專屬的「不同製造業成熟度適用度與參數微調對照表」。*

---

### 1. Interface Integration & OT/IT Preprocessing Boundary Clause <br>介面整合與前處理責任邊界條款

> *"The system interfaces delivered by Vendor shall encompass complete bidirectional data acquisition, PLC/CNC/MES protocol and schema transformation, missing-value exception handling, and automatic reconnection with Buyer's existing systems (`[List ERP/MES/SCADA/Machine Models]`). Except for items explicitly designated as Buyer Prerequisites herein, all adapters, edge collectors, middleware, and ETL scripts required for normal data flow shall be deemed part of the standard base scope, and Vendor shall not claim additional customization fees therefor."*\
> 「乙方交付之系統介面，須完整包含與甲方既有系統（`[列出 ERP/MES/SCADA/機台型號]`）之雙向資料擷取、協定與格式轉換、缺漏值異常處理及斷線自動重連機制。除本表明確列為甲方前置作業之項目外，所有為達成資料正常流轉所需之轉譯程式、邊緣採集器與中介層開發，均視為本合約標準交付範圍，乙方不得另行請求客製費用。」

### 2. High-Mix & Shop-Floor Exception Base-Scope Inclusion Clause <br>現場例外狀態納入標準交付條款

> *"The system's business logic shall fully incorporate state-machine handling and audit-logged manual override controls for all scenarios specified in Exhibit 'High-Mix & Shop-Floor Exception Scenarios' (including urgent order preemption, high-mix changeovers/FAI filtering, operator overrides, material lot substitution, cross-shift rollover, and edge sensor glitches). Such exception handling constitutes core baseline functionality and shall not be treated as a Change Request (CR)."*\
> 「本系統之業務邏輯設計，須完整涵蓋附件《多樣化與產線高頻例外情境清單》所列之狀態處理與人工覆寫權限紀錄（Audit Log）。上述例外情境之狀態機處理屬核心功能，不得視為需求變更（Change Request）。」

### 3. Mandatory Fail-Safe Decoupling & Station Bypass Clause <br>系統備援與故障隔離強制條款

> *"The system shall employ a decoupled sidecar architecture equipped with a physical or logical bypass mechanism. In the event of service interruption, network latency exceeding `[X]` seconds, or anomalous outputs, the existing production line or station shall seamlessly revert to its original manual or legacy operating mode within **thirty (30) seconds** (or **under `500 ms`** for inline Takt-critical interlock stations) without Takt-time bottlenecks or loss of baseline production data. Final acceptance shall require passing a live destructive test involving physical network disconnection and forced service termination."*\
> 「本系統須採用與既有生產控制系統解耦之外掛架構，並具備實體或邏輯繞道機制（Bypass）機制。當本系統發生服務中斷、網路延遲超過 `[X]` 秒或輸出異常時，既有產線或工作站須能於 **30 秒內**（高速關鍵連鎖站點須於 **`500 ms` 內**）無縫切換回原手動或舊系統模式，且不得造成節拍時間堵塞或既有生產資料遺失。驗收時須通過現場拔除網路線及強制停止服務之破壞性測試。」

### 4. Unattended 30-Day Continuous Run & Baseline UAT Clause <br>無駐點連續運作與基線驗收條款

> *"Final User Acceptance Testing (UAT) shall be benchmarked against the pre-deployment baseline metrics mutually signed off prior to contract execution (`[Insert Current Defect Rate / OEE / Changeover Time / False-Alarm Rate]`). Vendor's system must operate continuously and stably on live production lines for **thirty (30) consecutive working days** with **zero on-site presence or remote manual parameter tuning by Vendor personnel**, while achieving `[Insert 2–3 Quantitative KPIs]`, to be deemed accepted."*\
> 「本案最終驗收（UAT）須以簽約前雙方確認之基準數據（Baseline：`[填入現行不良率/OEE/換線工時/誤報率]`）為對照基礎。乙方系統須在**完全無乙方工程師駐點或遠端人工干預校正**之條件下，於真實產線連續穩定運作 **30 個工作天**，且達成 `[列出 2–3 項具體量化指標]`，方視為驗收合格。」

### 5. Change Request (CR) Rate Cap & Implied Inclusion Clause <br>需求變更費率上限與默認包含原則

> *"All reasonable technical implementation details necessary to achieve the agreed business objectives shall constitute Vendor's implied obligations even if not verbatim specified in the technical specifications. Any verified out-of-scope Change Request (CR) initiated by Buyer shall be priced strictly according to Exhibit 'Fixed Man-Day Rate Card', subject to a maximum effort variance cap of `15%` above the baseline estimate, and shall require Buyer's prior written authorization before execution."*\
> 「凡為達成合約約定之業務目標所必須之合理技術實作細節，縱未逐字載明於規格書，仍屬乙方當然履行義務。若確屬甲方新增之額外功能需求（CR），其計價須依本合約附件《固定人天費率表》計算，且單一變更案之工時上限不得超過預估基準之 `15%`，並須經甲方書面簽核後方得施作。」

### 6. Autonomous O&M Decoupling & Holdback Release Clause <br>自主維護解耦與內部人員獨立實測尾款條款

> *"Vendor shall deliver a complete white-box configuration interface, database schema documentation, and O&M manuals enabling Buyer's engineers—without modifying core algorithm source code—to independently add equivalent machine nodes, import new SKU/recipe parameters, adjust alert thresholds, and trigger model retraining. **Release of the final holdback payment (`20%–30%` of contract value) shall be contingent upon Buyer's internal personnel independently completing one such configuration change test solely using the delivered manuals without Vendor assistance.**"*\
> 「乙方須交付完整之白盒參數設定介面、資料庫結構說明書（Schema）及維護操作手冊，確保甲方工程師無需修改核心演算法原始碼，即可獨立完成『新增同類機台節點』、『匯入新料號／參數參數』、『調整警報門檻值』及『執行模型重新訓練』。**尾款留置金（最後 `20%–30%`）之請款前提，包含由甲方內部人員在無乙方協助下，依交付手冊獨立完成一次上述變更實測。**」

### Doc 05 Applicability & Calibration by Manufacturing Maturity <br>Doc 05 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier <br>製造業成熟度類型 | Applicability <br>適用度 | Must-Have Clauses <br>絕不可刪減的核心條款 | Calibration & Adjustments <br>微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠射出、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Clauses 1, 2, 4, 6 (ETL ownership, shop-floor exceptions, 30-day unattended run, autonomous O&M test).<br>*全數保留，特別是第 1、2、4、6 條。* | Use verbatim; retain **30-second fallback** in Clause 3 and **20%–30% holdback** in Clause 6.<br>*逐字沿用；保留第 3 條「30 秒備援」與第 6 條「20%–30% 尾款實測」。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍時間、多樣化）* | **95% High Fit**<br>*95% 高度適用* | Clauses 2, 3, 4, 6 (High-mix exceptions, $< 500\text{ ms}$ station bypass, 30-day run, SKU recipe import test).<br>*重點保留第 2、3、4、6 條。* | Enforce the **`< 500 ms` inline interlock bypass** option in Clause 3 and specify **new SKU recipe import** in Clause 6.<br>*啟用第 3 條「`< 500 ms` 在線串聯繞道機制」，並在第 6 條明確要求「匯入新料號參數實測」。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **90% High Fit**<br>*90% 高度適用* | Clauses 1, 3, 5, 6 (Controller protocol adapters, hardware safety bypass, CR cap, node expansion test).<br>*重點保留第 1、3、5、6 條。* | Add **ISO 10218 / Machine Safety E-Stop Priority** wording to Clause 3.<br>*在第 3 條補充「硬體急停（E-Stop）與安全門串聯最高優先權」文字。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **75% Selective Use**<br>*75% 選擇性適用* | Clauses 3, 4, 5, 6 (Zero-scrap bypass, 30-day fab run, CR rate cap, autonomous rule config).<br>*重點保留第 3、4、5、6 條。* | Narrow Clause 1 to **SECS/GEM API integration only** and add a **Scrap / Lot-Loss Liability Cap** clause.<br>*將第 1 條限縮為「SECS/GEM 介面串接」，並增訂「晶圓／批次報廢賠償責任條款」。* |

### Doc 05 Technical Abbreviations & Glossary <br>Doc 05 技術用語縮寫說明對照表

| Abbreviation <br>縮寫 | Full English Term <br>英文全名 | Taiwan Industrial Traditional Chinese <br>台灣製造與系統整合專業譯名 | Context & Functional Definition <br>本文件脈絡與實務定義 |
| :--- | :--- | :--- | :--- |
| **SCADA** | Supervisory Control and Data Acquisition | 監控與資料擷取系統 | Industrial control software monitoring real-time PLC telemetry, alarms, and facility utilities.<br>*即時監控廠務設備、PLC 狀態與產線警報的工業監控與資料擷取系統。* |
| **ms** | Millisecond | 毫秒（千分之一秒） | Latency unit ($1\text{ s} = 1,000\text{ ms}$) governing inline station interlock bypass thresholds.<br>*時間延遲單位*（$1\text{ 秒} = 1,000\text{ 毫秒}$）*，用於規範高速在線串聯工作站的繞道機制切換上限。* |
| **Audit Log** | Audit Trail / Audit Log | 稽核軌跡日誌 | Immutable system record logging who changed what parameter, when, and from what baseline value.<br>*不可竄改的系統操作紀錄，完整留存參數修改時間、操作人員與前後數值對照。* |
| **E-Stop** | Emergency Stop | 緊急停止開關（硬體急停） | Hardware safety circuit cutting machine power/motion immediately; must override all software commands.<br>*最高優先權的硬體安全急停迴路，軟體系統絕對不得覆蓋或延遲其動作。* |
| **ISO 10218** | ISO 10218 Robotics Safety Standard | 工業機器人安全國際標準 | International safety standard governing collaborative/industrial robot cell interlocks and fail-safes.<br>*規範工業機器人與自動化單元安全串聯及失效保護機制的國際標準。* |
| **UI** | User Interface | 使用者操作介面 | Graphical front-end enabling internal engineers to configure rules and thresholds without editing code.<br>*供內部工程師無需修改原始碼即可調整規則與警報門檻值的圖形化操作介面。* |

---

# License｜授權條款

![BY NC SA](../../../../img/Cc-by-nc-sa.png)     
6 Anti-Risk Clauses for Statement of Work (SOW) (Gate 3) © 2026 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
SOW 6 大防雷條款 © 2026 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

