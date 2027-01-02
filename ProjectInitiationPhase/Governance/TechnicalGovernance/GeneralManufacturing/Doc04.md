# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  
## Doc 04｜High-Mix & Shop-Floor Exception Scenarios (Gate 2–3 Exhibit) <br>Doc 04｜多樣化與產線高頻例外情境清單   

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../README.md)  

> **Document Purpose / 文件定位：**\
> This handbook establishes an end-to-end technical governance and procurement risk-mitigation framework for AI, Digital Twin, and automation integration initiatives across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and brownfield/greenfield mixed-generation shop floors. Drafted with **authoritative English engineering and contractual terminology as the primary language** alongside Taiwanese industrial Traditional Chinese, all checklists, RFP confirmation forms, exception state specifications, and SOW clauses are ready for immediate deployment in cross-border or Tier-1 SI engagements. Each document concludes with a tailored **Maturity Applicability & Calibration Matrix**.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋電子組裝／EMS、精密機械、汽車零組件及跨世代混合產線）建立全生命週期的技術治理與採購風險控管框架，涵蓋前期廠商技術評估、管理層對齊、RFP 招標規格鎖定、SOW 合約防雷條款及最終 UAT 穩定度驗收。全冊以**精準的英文工程與合約法務術語為主體**，輔以台灣製造業與系統整合（SI）實務繁體中文用語，可直接套用於跨國專案或一級系統整合商發包作業；每份文件末均附有專屬的「不同製造業成熟度適用度與參數微調對照表」。*

---


## Description <br>說明  

**Applicable Project / 適用專案:** `[Enter Project Name / 填入專案名稱]`\
**Document Status / 文件定位:**\
All 6 scenarios listed below constitute routine daily shop-floor operations in general and smart manufacturing environments. Vendor shall incorporate them into the core system state machine and business logic; **all associated development, testing, and UI implementation are included in the base contract price and shall not be billed as Change Requests (CRs).**\
*本清單所列之 6 項情境均屬製造現場日常營運之常態事件，乙方須將其納入系統核心狀態機與業務邏輯設計；**相關開發、測試與介面實作均含於本合約標準報價內，不得視為需求變更（CR）額外計費。***

### 1. Urgent Order Preemption & Mid-Run Work Order Switching <br>緊急插單與工單中途切換

* **Trigger Scenario / 現場觸發情境:** Production control suspends an active work order mid-run to process an urgent hot-lot order (different SKU), leaving WIP staged until the urgent run completes and the original work order resumes. <br>*生產進行中，生管因急單（Hot Lot）需求暫停當前工單並切換料號生產，原工單處於半成品（WIP）暫存狀態，待急單完成後恢復生產。*
* **Required System Behavior / 系統必須執行的行為:**
  * Support Work Order `Suspend` and `Resume` states, cleanly partitioning sensor telemetry, cycle counts, and yield metrics between orders without cross-contamination. <br>*支援工單「暫停（Suspend）」與「恢復（Resume）」狀態切換，自動切分兩張工單的感測器數據與良率統計，嚴禁數據混雜。*
  * Automatically trigger a configurable `Changeover Window` during setup to suppress nuisance anomaly alerts. <br>*換線期間自動啟動「換線緩衝期（Changeover Window）」，暫停異常預警推播，避免誤報。*
* **Acceptance Test / 驗收測試條件:** Simulate interrupting Order A at $50\%$ completion with Order B, then resuming Order A; verify independent data boundaries, unit counts, and OEE calculations. <br>*模擬執行工單 A 達* $50\%$ *時強制插單 B，完成後切回 A，確認數據邊界、產量與 OEE 計算完全獨立無誤。*

### 2. High-Mix Frequent Changeovers, Trial Runs & First-Article Inspection (FAI) <br>多樣化頻繁換線、試模與首件檢驗過濾

* **Trigger Scenario / 現場觸發情境:** During daily warm-up, tooling/fixture changeovers, or NPI/first-article runs (FAI), the first $N$ units or $M$ minutes represent thermal/mechanical stabilization and setup tuning, where parameter drift and setup scrap are expected rather than process failures. <br>*每日開機暖機、換模換線或新產品導入／首件檢驗（NPI／FAI）時，前* $N$ *件產出或前* $M$ *分鐘屬於機台熱穩定與調機階段，其數據波動與調機損耗屬預期內消耗。*
* **Required System Behavior / 系統必須執行的行為:**
  * Provide a configurable `Setup / Trial / FAI Mode` toggle or automated rule (triggered by MES changeover status, duration, or first-piece count) accessible to line leaders/engineers. <br>*提供可由現場組長、工程師設定或與 MES 換線狀態聯動的「試產／首件模式」規則。*
  * Continue logging high-frequency telemetry for engineering analysis while **excluding units from official yield/OEE KPI penalties and suppressing line-stoppage alarms**. <br>*此模式下照常收集高頻數據供製程工程分析，但**不計入正式良率／OEE 扣分，亦不觸發產線異常停機警報**。*
* **Acceptance Test / 驗收測試條件:** Switch to `Trial / FAI Mode` and inject out-of-spec simulated data; verify `Trial` status display and alert suppression, followed by immediate alert restoration upon switching back to `Mass Production Mode`. <br>*切換至試產模式並輸入超標模擬數據，確認顯示「試產中」且未觸發正式警報；切回「量產模式」後立即恢復正常預警。*

### 3. Manual Parameter Tuning & Operator Override <br>現場工程師／老師傅手動微調與人工覆寫

* **Trigger Scenario / 現場觸發情境:** Due to raw material lot variations, tooling wear, or ambient shifts, process engineers or senior operators manually fine-tune temperature, pressure, RPM, or feed rate directly on the machine HMI instead of following system recommendations. <br>*因原料批次差異、刀具磨耗或環境溫濕度變化，製程工程師或資深作業員未依系統建議值，直接於機台人機介面（HMI）微調溫度、壓力、轉速或進給率。*
* **Required System Behavior / 系統必須執行的行為:**
  * System shall not lock up workflows or flood operators with nuisance alarms when actual parameters deviate from preset recommendations. <br>*系統不得因實際參數偏離預設建議值而鎖定工作流程或持續發出干擾性警報。*
  * Automatically flag the interval as `Manual Override`, log **timestamp, recommended value, overridden value, and operator/engineer ID (Audit Log)**, and tag the data slice as non-standard to prevent AI model training contamination. <br>*自動偵測並標記為「人工介入模式」，完整記錄**變更時間、原建議值、修改後數值及人員工號（Audit Log）**，並標註該段數據為非標準樣本，避免污染模型訓練集。*
* **Acceptance Test / 驗收測試條件:** Manually adjust machine parameters beyond $\pm 10\%$ of preset thresholds; verify uninterrupted operation and complete before/after audit log entries. <br>*手動調整機台參數超過預設門檻值* $\pm 10\%$ *，確認系統正常運作未當機，且稽核日誌完整記錄前後數值對照。*

### 4. Mid-Run Material Lot Substitution & Split-Lot Genealogy <br>原物料批號臨時替換與混批追溯

* **Trigger Scenario / 現場觸發情境:** Mid-way through an active work order, QA/engineering approves substituting a raw material lot, component reel, or alternate vendor batch due to stockout or quality variance without closing the work order. <br>*同一張工單執行到一半時，因庫存不足或品質變異，經品保核准更換為替代料號或不同供應商批號／料捲（Lot/Reel）繼續生產。*
* **Required System Behavior / 系統必須執行的行為:**
  * Allow scanning and binding a new `Lot ID` mid-order without closing the work order, recording the **exact switchover timestamp and machine cycle counter reading**. <br>*允許工單在不結案、不斷線的前提下掃碼綁定新材料批號，並精準記錄**批號切換時間點與機台計數器讀數**。*
  * Ensure full lot traceability distinguishing exact unit serials/counts produced under the original vs. substituted material lot. <br>*確保完整生產履歷追溯（Genealogy / Traceability），能精準區分同一張工單中哪幾件產品使用舊批號、哪幾件使用新批號。*
* **Acceptance Test / 驗收測試條件:** Perform two mid-order material lot swaps on a single work order; export the genealogy report and verify exact timestamps and output counts per lot. <br>*單一工單執行中途變更材料批號兩次，匯出該工單生產履歷報表，確認每個批號對應的起訖時間與產出數量均準確無誤。*

### 5. Cross-Shift Handover & Midnight Rollover <br>跨班交接未結單與系統跨日結算

* **Trigger Scenario / 現場觸發情境:** Incomplete work orders carry over seamlessly across shifts (2-shift or 3-shift operations) or span across midnight (`00:00`), with brief shift-handover standby windows (e.g., 07:50–08:10). <br>*前班未完工單直接由接班人員繼續生產，或交接班期間機台處於待機確認狀態；部分工單跨午夜 `00:00` 跨日連續生產。*
* **Required System Behavior / 系統必須執行的行為:**
  * Support continuous cumulative tracking across shifts and midnight rollovers without forcibly splitting or closing active work orders. <br>*支援「同工單、跨班別／跨日期」連續累積計算，不因跨日（`00:00`）或換班強制切斷工單狀態。*
  * Provide dual reporting views (by Total Work Order vs. by Shift/Calendar Day) and classify handover windows as `Shift Handover Standby` rather than unplanned machine downtime. <br>*報表統計同時支援「依工單總計」與「依班別／日期切分」，交接待機時間獨立歸類為「交接待機」，不誤算為機台故障停機。*
* **Acceptance Test / 驗收測試條件:** Run a test work order spanning `00:00` and a shift change; verify continuous count accumulation and accurate standby classification. <br>*建立跨越 `00:00` 及換班時段的測試工單，驗證換班前後產量正確累加，且交接時段未誤記為機台異常停機。*

### 6. Edge Sensor Glitch, Protocol Timeout & Offline Backfill <br>感測器瞬斷、通訊逾時與邊緣離線補登

* **Trigger Scenario / 現場觸發情境:** Transient OT network drops, loose sensor connectors causing single-point spikes, high-frequency sampling jitter, or scheduled 30-minute upstream ERP/MES maintenance windows. <br>*廠區 OT 網路瞬間閃斷、感測器接頭鬆動導致單筆雜訊跳動，或上游 ERP/MES 例行預防性維護離線 30 分鐘後重新連線。*
* **Required System Behavior / 系統必須執行的行為:**
  * Include signal filtering and local edge buffering: auto-reconnect on dropouts $< [X]$ seconds; for dropouts $> [X]$ seconds, raise a `Sensor / PLC Offline` alert and halt AI inference for that machine (strictly prohibiting forward-filling stale values). <br>*內建訊號濾波與邊緣本地緩衝（Local Buffer）：斷訊低於 `[X]` 秒自動重連；超過 `[X]` 秒發出「感測器／PLC 離線」警報並暫停該機台 AI 推論（嚴禁用前一筆舊數據無限複製估算）。*
  * Automatically flush buffered edge telemetry and reconcile timestamps once upstream ERP/MES connectivity is restored. <br>*外部系統恢復連線後，自動依時間戳記完成歷史佇列補傳與資料對齊。*
* **Acceptance Test / 驗收測試條件:** Physically unplug the edge gateway network cable for 5 minutes and reconnect; verify zero local data loss, automatic backfill, and explicit `Signal Lost / Inference Paused` status during the outage. <br>*實際拔除邊緣閘道器網路線 5 分鐘後插回，確認本地數據未遺失、恢復連線後自動補齊，且斷線期間明確顯示「訊號中斷／暫停推論」。*

### Doc 04 Applicability & Calibration by Manufacturing Maturity <br>Doc 04 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier <br>製造業成熟度類型 | Applicability <br>適用度 | Most Critical Scenarios <br>最常觸發的關鍵例外情境 | Calibration & Adjustments <br>微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠射出、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Scenarios 1, 3, 5 (Urgent order preemption, senior operator manual tuning, cross-shift rollover).<br>*最常觸發緊急插單、老師傅手動微調與跨班未結單交接。* | Use verbatim; keep manual parameter override logging (`Scenario 3`) mandatory.<br>*無需修改；務必保留第 3 項「老師傅手動覆寫紀錄」。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍時間、多樣化）* | **100% Direct Use**<br>*100% 高度適用* | Scenarios 2, 4, 6 (Frequent SKU/feeder changeovers & FAI, component reel swaps, high-speed sensor/scanner glitches).<br>*最常觸發頻繁換線與首件檢驗、料捲／批號替換、高速掃碼／感測器瞬斷。* | Link `Scenario 2` directly to **MES/SMT automatic recipe-download signals** rather than manual toggles.<br>*將第 2 項試產／換線模式改為「自動連動 MES／SMT 換線訊號」，減少人工切換。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **90% High Fit**<br>*90% 高度適用* | Scenarios 2, 3, 6 (Tooling/fixture warm-up, CNC feed-rate overrides, high-frequency spindle vibration glitches).<br>*最常觸發換刀／暖機試切、CNC 進給率手動覆寫、主軸高頻振動採樣瞬斷。* | Add **Tool-Change / Spindle Warm-up Cycle Thresholds** to `Scenario 2` and **$\ge 1\text{ kHz}$ buffer alignment** to `Scenario 6`.<br>*在第 2 項明確定義換刀暖機轉數／時間，第 6 項加入高頻採樣緩衝對齊。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **75% Selective Use**<br>*75% 選擇性適用* | Scenarios 1, 4, 6 (Hot-lot prioritization, wafer/substrate lot splitting, SECS/GEM communication timeouts).<br>*最常觸發急件（Hot Lot）插單、晶圓／載板分批追溯、SECS/GEM 通訊逾時重連。* | Replace `Scenario 3` (Operator Manual Tuning) with **Chamber Preventive Maintenance (PM) & Golden-Tool Calibration Mode**.<br>*將第 3 項（人工微調）替換為「機台預防性維護（PM）與黃金機台校準模式」。* |

### Doc 04 Technical Abbreviations & Glossary <br>Doc 04 技術用語縮寫說明對照表

| Abbreviation <br>縮寫 | Full English Term <br>英文全名 | Taiwan Industrial Traditional Chinese <br>台灣製造與系統整合專業譯名 | Context & Functional Definition <br>本文件脈絡與實務定義 |
| :--- | :--- | :--- | :--- |
| **WIP** | Work in Process / Work in Progress | 在製品（半成品） | Partially finished goods staged between stations when an active work order is suspended or awaiting processing.<br>*工單暫停或流轉於各製程工作站之間的半成品。* |
| **FAI** | First-Article Inspection | 首件檢驗（首件確認） | Mandatory quality verification of the initial pieces produced after mold/fixture changeover or new setup.<br>*換模、換線或新機種開線後，針對最初幾件產出執行之全尺寸／功能品質確認。* |
| **HMI** | Human-Machine Interface | 人機介面（機台操作面板） | Local touchscreen or control panel where operators/engineers monitor status and manually tune parameters.<br>*現場作業員或工程師用來監看狀態與手動調整參數的機台操作螢幕面板。* |
| **RPM** | Revolutions Per Minute | 每分鐘轉速 | Rotational speed metric of spindles, motors, or screws commonly tuned on CNC and molding machines.<br>*工具機主軸、馬達或射出機螺桿每分鐘旋轉圈數。* |
| **QA** | Quality Assurance | 品質保證（品保部門） | Engineering function responsible for material lot substitution approvals, FAI sign-off, and traceability audits.<br>*負責核准替代料批號更換、首件檢驗放行與生產履歷稽核之品保單位。* |
| **Lot / Reel ID** | Material Lot / Component Reel Identifier | 原物料批號／電子元件料捲條碼 | Unique tracking code identifying a specific batch of raw material or SMT component reel for genealogy.<br>*用於生產履歷追溯的特定原料批次編號或表面黏著元件料捲條碼。* |
| **PM** | Preventive Maintenance | 預防性保養（機台預防性維護） | Scheduled machine or chamber maintenance window excluded from unplanned downtime penalties.<br>*計畫性執行之設備或腔體保養維護時段，不計入非計畫性停機扣分。* |



---

# License｜授權條款

![BY NC SA](../../../../img/Cc-by-nc-sa.png)     
High-Mix & Shop-Floor Exception Scenarios (Gate 2–3 Exhibit) © 2026 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
多樣化與產線高頻例外情境清單 © 2026 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

