# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  
## Doc 07｜30-Day Unattended UAT Stability Daily Tracker (Gate 5)  <br>Doc 07｜無駐點連續 30 天驗收每日追蹤紀錄表   

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../README.md)  

> **Document Purpose / 文件定位：**\
> This handbook establishes an end-to-end technical governance and procurement risk-mitigation framework for AI, Digital Twin, and automation integration initiatives across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and brownfield/greenfield mixed-generation shop floors. Drafted with **authoritative English engineering and contractual terminology as the primary language** alongside Taiwanese industrial Traditional Chinese, all checklists, RFP confirmation forms, exception state specifications, and SOW clauses are ready for immediate deployment in cross-border or Tier-1 SI engagements. Each document concludes with a tailored **Maturity Applicability & Calibration Matrix**.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋電子組裝／EMS、精密機械、汽車零組件及跨世代混合產線）建立全生命週期的技術治理與採購風險控管框架，涵蓋前期廠商技術評估、管理層對齊、RFP 招標規格鎖定、SOW 合約防雷條款及最終 UAT 穩定度驗收。全冊以**精準的英文工程與合約法務術語為主體**，輔以台灣製造業與系統整合（SI）實務繁體中文用語，可直接套用於跨國專案或一級系統整合商發包作業；每份文件末均附有專屬的「不同製造業成熟度適用度與參數微調對照表」。*

---

### Description <br>說明  

**Project Name / 專案名稱:** `[Enter Project Name / 填入專案名稱]`\
**UAT Start Date (Day 1) / 驗收起算日:** `2026 - [MM] - [DD]` *(Starts next working day after Vendor's written handover & withdrawal declaration / 須於廠商正式書面宣告調校完成、人員撤場之次一工作日起算)*\
**Pre-Deployment Baseline / 導入前基準線:** `[Metric A: False Alarm ≤ 5% / 誤報率 ≤ 5%]` ｜ `[Metric B: Accuracy ≥ 95% / 核心準確率 ≥ 95%]` ｜ `[Metric C: Uptime ≥ 99.5% / 系統可用率 ≥ 99.5%]`

### Section 1: Counting & Reset Rules <br>一、驗收計數與重算判定規則

1. **Definition of "Unattended" / 「無駐點」定義:**\
   During UAT, Vendor engineers shall not be stationed on-site nor connect remotely to modify code, manually restart services, or tune model parameters. Any unauthorized intervention invalidates the day and triggers reset rules.\
   *驗收期間內，乙方工程師不得進駐現場，亦不得透過遠端連線修改程式碼、手動重啟服務或人工調整模型參數；若乙方因任何原因執行上述干預，該日視為無效日，且依情節觸發重算。*
2. **Daily Status Classifications / 三種單日判定狀態:**
   * **PASS (Valid Pass Day / 有效達標日):** Zero vendor intervention, no critical crashes, and all KPIs A/B/C meet baseline; cumulative count $+1$. <br>*當日無廠商人工干預、系統無重大當機，且核心指標全數達標，累計天數* $+1$ *。*
   * **HOLD (External Hold Day / 外部豁免暫停日):** External plant events (power outage, scheduled ERP/MES maintenance, no production scheduled) pause the counter without resetting. <br>*因甲方停電、ERP/MES 計畫性預防性維護、無排產或全廠網路斷線等純外部因素導致無法驗證，當日不計入 PASS 亦不歸零，順延一個工作天。*
   * **FAIL (System Failure / 系統異常觸發重算):** Triggered by any of the following <br>*發生以下任一情況，當日判定為 FAIL*：
     * Unauthorized vendor remote/on-site tuning or service restart (Code `S-02`). <br>*廠商人員擅自遠端登入或進場手動校正／重啟服務。*
     * Unplanned service crash, data loss, or failure to execute seamless fallback within **30 seconds** / **$< 500\text{ ms}$** (Code `S-01`). <br>*系統服務無預警崩潰、資料遺失，或未能於規定時間內無縫備援導致影響產線。*
     * Any core KPI falls below baseline for 2 consecutive working days (Code `S-03`). <br>*連續 2 個工作天任一核心量化指標未達 Baseline 門檻。*
3. **Reset Rule / 重算規則:**\
   Accumulating **2 FAILs** (or 1 critical production-halting failure) **resets the cumulative counter to zero**, requiring root-cause remediation before restarting the 30-day run.\
   *驗收期間內累計達 **2 次 FAIL**（或單次發生嚴重影響產線生產之異常），累計天數**歸零重算**，須由廠商排除根因後重新起算連續 30 個工作天。*

### Section 2: Daily Tracking Log (Day 1 – Day 30 Template) <br>二、每日追蹤紀錄表

| Cum. Days<br>*累計天數* | Date<br>*日期* | Zero Vendor Intervention<br>*廠商零介入確認* | Uptime / Fallback Status<br>*系統可用率／備援狀態* | Metric A: False Alarm ($\le X\%$)<br>*指標 A：誤報率* | Metric B: Accuracy ($\ge Y\%$)<br>*指標 B：準確率* | Exception Notes & Codes<br>*異常事件與處置備註* | Daily Status<br>*當日判定* | Buyer Sign-off<br>*甲方確認簽章* |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Day 1** | `[MM/DD]` | ☐ Yes ☐ No | `[99.8%]` <br>OK | `[3.2%]` | `[96.5%]` | No anomalies <br>*無異常* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **Day 2** | `[MM/DD]` | ☐ Yes ☐ No | `[100%]` <br>OK | `[2.8%]` | `[97.0%]` | E-01 Urgent preemption split OK <br>*緊急插單正常切分* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **Day 3** | `[MM/DD]` | ☐ Yes ☐ No | `[99.5%]` <br>OK | `[4.1%]` | `[95.8%]` | E-06 12s sensor glitch auto-backfilled <br>*瞬斷自動補齊* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **—** | `[MM/DD]` | ☐ Yes ☐ No | Plant Maintenance | — | — | X-01 Scheduled plant shutdown (Hold) <br>*全線預防性維護順延* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **Day 4** | `[MM/DD]` | ☐ Yes ☐ No | `[100%]` <br>OK | `[3.5%]` | `[96.2%]` | E-03 Manual override logged cleanly <br>*手動覆寫紀錄正常* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **...** | ... | ... | ... | ... | ... | ... | ... |  |
| **Day 30** | `[MM/DD]` | ☐ Yes ☐ No | `[100%]` <br>OK | `[2.9%]` | `[97.1%]` | 30 valid working days achieved <br>*連續 30 個有效工作天達標* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |

### Section 3: Weekly Milestone Checkpoint (Every 5 Valid Working Days) <br>三、每週彙整檢核

| Week Interval <br>週次區間 | Cum. PASS<br>*累計 PASS* | Cum. HOLD<br>*累計 HOLD* | Cum. FAIL<br>*累計 FAIL* | Weekly Shop-Floor Exception Performance (E-01–E-06)<br>*本週產線例外處理表現* | Joint PM Sign-Off (Date)<br>*雙方 PM 確認簽核* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Week 1 (Day 1–5)** | `[ ]` d | `[ ]` d | `[ ]` | `[e.g., High-mix changeovers & shift handovers OK <br>換線與跨班正常]` | Buyer: ＿＿＿ / Vendor: ＿＿＿ |
| **Week 2 (Day 6–10)** | `[ ]` d | `[ ]` d | `[ ]` |  | Buyer: ＿＿＿ / Vendor: ＿＿＿ |
| **Week 3 (Day 11–15)** | `[ ]` d | `[ ]` d | `[ ]` |  | Buyer: ＿＿＿ / Vendor: ＿＿＿ |
| **Week 4 (Day 16–20)** | `[ ]` d | `[ ]` d | `[ ]` |  | Buyer: ＿＿＿ / Vendor: ＿＿＿ |
| **Week 5 (Day 21–25)** | `[ ]` d | `[ ]` d | `[ ]` |  | Buyer: ＿＿＿ / Vendor: ＿＿＿ |
| **Week 6 (Day 26–30)** | `[ ]` d | `[ ]` d | `[ ]` | **Cleared for Autonomous Internal Change Test <br>達標放行內部人員獨立變更實測** | Buyer: ＿＿＿ / Vendor: ＿＿＿ |

### Section 4: Complete S / E / X Exception Code Matrix & Precedence Rules <br>四、完整 S／E／X 異常分類編號表與複合異常優先判定規則

#### 1. Extended Classification Matrix <br>擴充異常編號對照表

| Code <br>編號 | Category <br>類別名稱 | Trigger Definition <br>現場與系統觸發定義 | UAT Verdict <br>驗收判定影響 |
| :--- | :--- | :--- | :--- |
| **S-01** | **Service Crash / Bypass Failure**<br>*核心服務崩潰或繞道機制備援逾時* | Unplanned daemon crash, memory leak, DB write failure, or failure to revert via bypass within **30s** ($< 500\text{ ms}$ inline), stalling production.<br>*服務無預警當機、記憶體溢位、資料庫寫入失敗，或未能於 **30 秒內**（行內處理時間 * $< 500\text{ ms}$ *）透過繞道機制（Bypass）還原，導致生產環境停擺。* | **Immediate FAIL** (Counts toward 2-FAIL reset; 1-FAIL reset if line stopped $> 15\text{ mins}$).<br>*直接判 **FAIL**（計入 2 次重算；若導致停線超過 15 分鐘則單次即歸零重算）。* |
| **S-02** | **Unauthorized Vendor Intervention**<br>*廠商未經授權遠端或現場介入* | Vendor logs in via VPN/jump-host or enters shop floor to tune weights, backfill missing records, or restart hung services without Buyer's written exemption.<br>*廠商人員未經甲方書面豁免，擅自透過 VPN 連線或進場調整權重、手動補資料或重啟當機服務。* | **Immediate FAIL** (Invalidates the day; counts toward 2-FAIL reset).<br>*直接判 **FAIL**（當日作廢並計入 2 次重算門檻）。* |
| **S-03** | **KPI Degradation Below Baseline**<br>*核心量化指標退化低於基準線* | False-alarm rate exceeds ceiling or model accuracy/OEE gain drops below signed Baseline across normal production shifts.<br>*正常生產班次下，系統誤報率超標，或模型準確率／OEE 改善幅度低於簽約前 Baseline。* | **1st Day:** Warning Flag;<br>**2 Consecutive Days:** **FAIL**.<br>*單日未達標記警告；**連續 2 個工作天**未達標判 **FAIL**。* |
| **S-04** | **Data Corruption / Genealogy Mismatch**<br>*帳料錯亂或生產履歷歸屬錯誤* | System misattributes unit counts, scrap, or material lot IDs across work orders/shifts due to internal logic bugs.<br>*因系統內部邏輯錯誤，導致跨工單或跨班別之產量、不良品或批號歸屬錯亂。* | **Immediate FAIL** (Requires patch & regression verification before resuming count).<br>*直接判 **FAIL**（須修復程式並通過迴歸測試後方可繼續計數）。* |
| **E-01** | **Urgent Order Preemption**<br>*緊急插單與工單中途切換* | Mid-run suspension of active work order for a hot-lot SKU and subsequent resumption (Doc 04 Scenario 1).<br>*生產進行中因急單暫停原工單並切換料號，完成後再恢復原工單。* | **PASS** if cleanly partitioned;<br>**FAIL** if data cross-contaminates.<br>*切分正確計 **PASS**；帳料混雜判 **FAIL**。* |
| **E-02** | **High-Mix Changeover / FAI Mode**<br>*多樣化頻繁換線與首件檢驗* | Daily warm-up, mold/feeder changeover, or NPI First-Article Inspection window (Doc 04 Scenario 2).<br>*每日暖機、換模換料或新產品首件檢驗（FAI）調機緩衝期。* | **PASS** if alerts suppressed & KPIs excluded;<br>**FAIL** if false alarms trigger.<br>*正確過濾計 **PASS**；誤報扣分判 **FAIL**。* |
| **E-03** | **Manual Parameter Override**<br>*現場工程師／老師傅手動覆寫* | Process engineer or senior operator manually adjusts machine parameters on HMI away from system setpoints (Doc 04 Scenario 3).<br>*現場人員於機台面板手動微調溫度、壓力、轉速或進給率。* | **PASS** if logged in Audit Trail without crash;<br>**FAIL** if workflow locks up.<br>*完整寫入稽核日誌計 **PASS**；流程卡死判 **FAIL**。* |
| **E-04** | **Material Lot / Reel Substitution**<br>*原物料批號或料捲臨時替換* | Mid-order replacement of raw material lot or component reel approved by QA (Doc 04 Scenario 4).<br>*工單執行中途經品保核准更換材料批號或料捲。* | **PASS** if genealogy splits accurately;<br>**FAIL** if lot binding breaks.<br>*履歷精準切分計 **PASS**；綁定中斷判 **FAIL**。* |
| **E-05** | **Cross-Shift & Midnight Rollover**<br>*跨班交接未結單與跨日結算* | Active work order spanning shift handovers or `00:00` midnight rollover (Doc 04 Scenario 5).<br>*未完工單跨越交接班時段或午夜 `00:00` 跨日連續生產。* | **PASS** if cumulative counts hold;<br>**FAIL** if order splits or mislogs downtime.<br>*累加無誤計 **PASS**；強制切單或誤記停機判 **FAIL**。* |
| **E-06** | **Edge Sensor Glitch / Offline Backfill**<br>*感測器瞬斷與邊緣離線補登* | Transient sensor dropout, spike noise, or scheduled upstream MES/ERP disconnect with local buffering (Doc 04 Scenario 6).<br>*感測器瞬間閃斷、雜訊跳動或上游系統例行離線後之本地緩衝機制補傳。* | **PASS** if inference pauses & backfills cleanly;<br>**FAIL** if stale values are imputed.<br>*暫停估算並自動補齊計 **PASS**；拿舊值估算判 **FAIL**。* |
| **X-01** | **Plant Power / Scheduled Maintenance**<br>*廠區停電或計畫性預防性維護停機* | Facility power outage, scheduled plant shutdown, or zero production orders scheduled by Buyer.<br>*廠區停電、全線計畫性預防性維護或甲方當日無排產工單。* | **HOLD** (Day paused; timeline extends by 1 working day without reset).<br>*判 **HOLD**（當日不計分亦不歸零，驗收期順延 1 天）。* |
| **X-02** | **Upstream ERP/MES Unplanned Outage**<br>*甲方上游核心系統非計畫性當機* | Buyer's internal ERP, MES, or core network suffers an unscheduled outage unrelated to Vendor's system.<br>*甲方既有 ERP、MES 或廠區骨幹網路發生與乙方系統無關之無預警中斷。* | **HOLD** if Vendor system buffers & recovers cleanly; **FAIL** if Vendor system crashes.<br>*乙方系統正常緩衝並自動恢復判 **HOLD**；若連帶崩潰則判 **FAIL**。* |
| **X-03** | **Customer Order Cancellation / Line Re-layout**<br>*客戶端臨時撤單或產線物理改裝* | Mid-day order cancellation by end-customer or physical tooling/hardware modification performed by Buyer.<br>*終端客戶臨時抽單取消生產，或甲方進行機台硬體改裝。* | **HOLD** (Requires joint PM note; baseline re-verified if hardware changed).<br>*判 **HOLD**（須雙方 PM 簽註；若涉及硬體改裝須重新確認基準線）。* |

#### 2. Precedence Rules for Compound Exceptions <br>複合異常優先判定規則

When multiple events occur on the same working day (e.g., an edge sensor glitch `E-06` triggers an unhandled service crash `S-01`), apply the following strict hierarchy:\
*當同一工作天內同時發生多起事件（例如感測器瞬斷 `E-06` 進而引發系統崩潰 `S-01`），依下列不可逆優先順序進行最終日結判定：*

1. **Priority 1 — `S-Code` Overrides All (`S-01` / `S-02` / `S-04`  ➜  `FAIL`):**\
   Even if triggered by a shop-floor exception (`E-01`–`E-06`) or an upstream outage (`X-02`), if Vendor's system crashes, fails to execute bypass fallback, corrupts data, or involves unauthorized vendor intervention, the day is strictly ruled **FAIL**.\
   *即使是由現場例外（`E-01`–`E-06`）或上游斷線（`X-02`）所誘發，只要乙方系統發生崩潰、無法執行備援機制（bypass fallback）、帳料錯亂或廠商擅自介入，一律優先判為 **FAIL**。*
2. **Priority 2 — `X-Code` Pauses Valid Production (`X-01`–`X-03`  ➜  `HOLD`):**\
   If no `S-Code` defect occurred, any external plant/system outage covering $> 50\%$ of scheduled shift hours rules the day **HOLD** (valid operating hours $< 50\%$ cannot be counted as a full `PASS` day).\
   *在未觸發任何 `S` 類系統缺陷的前提下，若外部停機或無排產時數超過當日排定班次之* $50\%$ *，當日判為 **HOLD**（有效運轉不足半日不得計入 `PASS`）。*
3. **Priority 3 — `E-Code` Handled Cleanly (`E-01`–`E-06`  ➜  `PASS`):**\
   When shop-floor exceptions occur during normal shifts and the system handles them per Doc 04 specifications while meeting Metric A/B/C baselines, the day is ruled **PASS**.\
   *正常生產班次中發生 `E` 類現場例外，且系統完全依 Doc 04 規格正確處理並達成指標 A/B/C 門檻時，當日計為 **PASS**。*

---

### Section 5: Shop-Floor Shift Handover 30-Second Quick-Log Card (For Line Leaders & QA) <br>五、產線組長與品保交接 30 秒速查填報卡

> **Usage Note / 現場使用說明:**\
> Print and laminate this single-page card at the line leader / QA workstation during the 30-day UAT period. Shift leaders only need 30 seconds during shift handover to pick the matching code and check one box.\
> *在 30 天驗收期間，請將此速查卡護貝貼於產線組長／品保交接站。組長與品保人員每天交接時只需花 30 秒對照現象勾選編號即可，無需撰寫長篇工程報告。*

#### Step 1: Pick the Code Matching Today's Shop-Floor Event <br>第一步：對照今日現場狀況勾選編號

| What Happened on the Line Today? <br>今日現場發生什麼事？ | Fill This Code <br>填入編號 | Check System Reaction (Line Leader <br>QA) <br>現場確認系統反應（勾選一項） |
| :--- | :---: | :--- |
| **No special events; normal production all shift.**<br>*一切正常，無任何插單、換線異常或系統警報。* | **None <br>無** | ☐ System ran smoothly  ➜  **PASS**<br>*系統運作正常 ➜ 勾 PASS* |
| **Urgent hot-lot interrupted an active work order.**<br>*生管臨時插急單，原本工單暫停後又恢復。* | **E-01** | ☐ Order counts & yield split cleanly  ➜  **PASS**<br>*訂單數量與良率區分明確  ➜  **通過***<br>☐ Counts mixed up or false alarm  ➜  **FAIL (S-04)**<br>*數量混淆或誤報  ➜  **未通過 (S-04)*** |
| **Warm-up, mold/feeder changeover, or First-Article (FAI) run.**<br>*開機暖機、頻繁換線調機或首件檢驗（FAI）。* | **E-02** | ☐ Marked "Trial/Setup", no false alarms  ➜  **PASS**<br>*標記為「測試/設定」，無誤報  ➜  **合格***<br>☐ Kept alarming during setup  ➜  **FAIL (S-03)**<br>*設定期間持續發出警報  ➜  **不合格 (S-03)*** |
| **Process engineer / senior operator manually adjusted machine settings.**<br>*工程師或老師傅在機台面板手動微調溫度／壓力／轉速。* | **E-03** | ☐ System kept running & logged override  ➜  **PASS**<br>*系統持續運作並記錄強制覆寫  ➜  **通過***<br>☐ System locked up or flooded alarms  ➜  **FAIL (S-01)**<br>*系統當機或產生大量警報  ➜  **失敗 (S-01)*** |
| **Swapped raw material lot / component reel mid-order.**<br>*工單做到一半經品保同意換料批／換料捲。* | **E-04** | ☐ New Lot ID scanned & split cleanly  ➜  **PASS**<br>*新批號 ID 掃描並順利拆分  ➜  **通過***<br>☐ Could not bind new lot / data lost  ➜  **FAIL (S-04)**<br>*無法綁定新批號 / 資料遺失  ➜  **失敗 (S-04)*** |
| **Work order carried across shift handover or midnight (`00:00`).**<br>*工單跨早晚班交接或跨午夜 `00:00` 繼續生產。* | **E-05** | ☐ Counts accumulated & handover standby OK  ➜  **PASS**<br>*累計計數完成且待交接狀態就緒  ➜  **合格 (PASS)***<br>☐ Order split or logged as breakdown  ➜  **FAIL (S-04)**<br>*訂單拆分或被記錄為拆解  ➜  **不合格 (FAIL) (S-04)*** |
| **Sensor/barcode scanner glitched briefly or network blinked.**<br>*感測器／掃碼槍瞬間斷訊跳動，或網路閃斷後恢復。* | **E-06** | ☐ Paused prediction & auto-backfilled  ➜  **PASS**<br>*暫停預測並自動回填  ➜  **通過***<br>☐ Froze screen or output wrong numbers  ➜  **FAIL (S-01)**<br>*畫面凍結或輸出錯誤數值  ➜  **失敗 (S-01)*** |
| **System crashed, stalled the line, or vendor engineer logged in remotely.**<br>*系統當機、拖慢生產節拍時間，或廠商工程師偷連進來校正參數。* | **S-01 / S-02** | ☐ Immediately check **FAIL** & notify PM<br>*立即勾選 **FAIL** 並通知專案經理* |
| **Plant power outage, scheduled PM, no orders scheduled, or ERP down.**<br>*廠區停電、全線預防性維護、今日無排產，或公司 ERP 自己當機。* | **X-01 / X-02** | ☐ Immediately check **HOLD** (Day paused)<br>*立即勾選 **HOLD**（當日順延不扣分）* |

#### Step 2: 30-Second Shift Handover Entry Examples <br>第二步：30 秒交接填寫範例（直接照抄格式）

* **Normal Day / 正常日:** `None — Normal 2-shift run; false alarms 2/120 pcs (1.6%).`  ➜  **PASS**\
  *`無異常 — 早晚班正常生產，誤報 2/120 件（1.6%）。` ➜ **PASS***
* **Exception Handled / 例外正常處理:** `E-01 & E-04 — Hot-lot inserted at 14:20 + Lot B swapped; report split OK.`  ➜  **PASS**\
  *`E-01 & E-04 — 14:20 急單插單並更換 B 批原料，系統報表切分正確。` ➜ **PASS***
* **External Pause / 外部暫停:** `X-01 — Line stopped 6 hrs for scheduled mold PM; system stood by cleanly.`  ➜  **HOLD**\
  *`X-01 — 產線執行計畫性模具預防性維護停機 6 小時，系統待機正常。` ➜ **HOLD***
* **System Failure / 系統出包:** `S-01 (triggered by E-06) — Gateway hung for 4 mins after sensor glitch; manual reboot needed.`  ➜  **FAIL**\
  *`S-01（由 E-06 誘發）— 感測器瞬斷後閘道器當機 4 分鐘未自動重連，需人工重啟。` ➜ **FAIL***

## Doc 07 Applicability & Calibration by Manufacturing Maturity <br>Doc 07 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier <br>製造業成熟度類型 | Applicability <br>適用度 | Primary Validation Focus <br>30 天追蹤的核心驗證重點 | Calibration & Adjustments <br>微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠射出、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Cross-shift stability (`E-05`), operator override tolerance (`E-03`), and zero remote vendor retuning (`S-02`).<br>*重點驗證跨班穩定度、人工覆寫容錯與零遠端校正。* | Use verbatim; lock vendor VPN accounts to read-only before Day 1.<br>*無需修改；Day 1 前務必將廠商 VPN 帳號改為唯讀監控權限。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍時間、多樣化）* | **100% Direct Use**<br>*100% 高度適用* | High-mix SKU changeover resilience (`E-02`), zero Takt-time degradation, and low false-stop rates.<br>*重點驗證多樣化頻繁換線韌性、不拖慢節拍時間與低誤報停線率。* | Require at least **10 distinct SKU changeovers** to occur naturally during the 30-day window.<br>*規定 30 天驗證期內須自然涵蓋至少 **10 次不同料號換線**。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **95% High Fit**<br>*95% 高度適用* | Thermal drift stability across 24/7 cycles, tool-wear compensation, and edge buffer integrity (`E-06`).<br>*重點驗證連續運轉溫漂穩定度、刀具磨耗適應與邊緣緩衝完整性。* | Track **Cycle-Time Variance** and **False-Alarm Rate per 1,000 Cycles** as Metric A/B.<br>*將指標 A/B 設為「單件加工節拍時間變異度」與「每千次循環誤報率」。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **90% High Fit**<br>*90% 高度適用* | Multi-chamber consistency, zero wafer/lot scrap (`S-01`), and automated data-log export.<br>*重點驗證多腔體一致性、零報廢紀錄與自動日誌匯出。* | Automate the daily log directly from **MES/CIM Audit Logs** rather than manual sign-off sheets.<br>*將每日追蹤表改為「直接由 MES／CIM 系統稽核日誌自動產出」，免除人工簽核。* |

## Doc 07 Technical Abbreviations & Glossary <br>Doc 07 技術用語縮寫說明對照表

| Abbreviation <br>縮寫 | Full English Term <br>英文全名 | Taiwan Industrial Traditional Chinese <br>台灣製造與系統整合專業譯名 | Context & Functional Definition <br>本文件脈絡與實務定義 |
| :--- | :--- | :--- | :--- |
| **PASS / HOLD / FAIL** | Valid Pass Day / External Hold Day / System Failure Day | 有效達標日／外部豁免暫停日／系統異常失敗日 | Binary daily UAT verdict classifications determining counter progression, pause, or zero-reset.<br>*決定 30 天累計天數「加一、順延或歸零重算」的三種單日驗收判定狀態。* |
| **S-01 – S-04** | System / Service Defect Codes | 系統核心缺陷或違規介入編號 | Failure codes covering daemon crashes, unauthorized vendor logins, KPI drops, and data corruption (override all other codes).<br>*涵蓋服務崩潰、廠商偷連介入、指標退化與帳料錯亂之最高優先級失敗編號。* |
| **E-01 – E-06** | Shop-Floor Exception Scenario Codes | 產線常態例外情境編號 | Operational codes corresponding to the 6 routine shop-floor variations defined in Doc 04.<br>*對應 Doc 04 六大產線日常變異（插單、換線、手動覆寫、換批、跨班、瞬斷）之分類編號。* |
| **X-01 – X-03** | External / Buyer Hold Codes | 買方或外部不可抗力豁免編號 | Non-vendor interruptions (power outage, scheduled PM, upstream ERP outage, order cancellation) triggering a HOLD.<br>*非系統責任之外部中斷事件編號（停電、預防性維護、上游系統當機、撤單），觸發驗收順延。* |
| **PM** | Project Manager / Preventive Maintenance | 專案經理／預防性保養（預防性維護） | Refers to joint Buyer/Vendor Project Managers signing off weekly checkpoints, or scheduled equipment maintenance (`X-01`).<br>*於簽核欄指雙方專案經理；於異常編號中指機台計畫性預防保養。* |
| **Jump-Host** | Bastion / Jump Server | 跳板機（資安存取中繼主機） | Audited gateway server controlling and logging all remote vendor access into internal factory networks.<br>*控管並全程錄影／留存日誌的資安中繼伺服器，用來稽核廠商是否有未經授權遠端登入。* |
| **Daemon** | Background Service Process | 背景常駐服務程式 | Continuous background software process ingesting telemetry and running inference without manual UI interaction.<br>*在伺服器或邊緣端背景持續執行資料擷取與推論的核心常駐服務程式。* |

---

# License｜授權條款

![BY NC SA](../../../../img/Cc-by-nc-sa.png)     
30-Day Unattended UAT Stability Daily Tracker (Gate 5) © 2026 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
無駐點連續 30 天驗收每日追蹤紀錄表 © 2026 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

