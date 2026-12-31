# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  
## Doc 07｜30-Day Unattended UAT Stability Daily Tracker (Gate 5)  <br>Doc 07｜無駐點連續 30 天驗收每日追蹤紀錄表   

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../../../README.md)  

> **Document Purpose / 文件定位：**\
> This handbook establishes an end-to-end technical governance and procurement risk-mitigation framework for AI, Digital Twin, and automation integration initiatives across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and brownfield/greenfield mixed-generation shop floors. Drafted with **authoritative English engineering and contractual terminology as the primary language** alongside Taiwanese industrial Traditional Chinese, all checklists, RFP confirmation forms, exception state specifications, and SOW clauses are ready for immediate deployment in cross-border or Tier-1 SI engagements. Each document concludes with a tailored **Maturity Applicability & Calibration Matrix**.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋電子組裝／EMS、精密機械、汽車零組件及跨世代混合產線）建立全生命週期的技術治理與採購風險控管框架，涵蓋前期廠商技術評估、管理層對齊、RFP 招標規格鎖定、SOW 合約防雷條款及最終 UAT 穩定度驗收。全冊以**精準的英文工程與合約法務術語為主體**，輔以台灣製造業與系統整合（SI）實務繁體中文用語，可直接套用於跨國專案或一級系統整合商發包作業；每份文件末均附有專屬的「不同製造業成熟度適用度與參數微調對照表」。*

---

## Description <br>說明  

**Project Name / 專案名稱:** `[Enter Project Name / 填入專案名稱]`\
**UAT Start Date (Day 1) / 驗收起算日:** `2026 - [MM] - [DD]` *(Starts next working day after Vendor's written handover & withdrawal declaration / 須於廠商正式書面宣告調校完成、人員撤場之次一工作日起算)*\
**Pre-Deployment Baseline / 導入前基準線:** `[Metric A: False Alarm ≤ 5% / 誤報率 ≤ 5%]` ｜ `[Metric B: Accuracy ≥ 95% / 核心準確率 ≥ 95%]` ｜ `[Metric C: Uptime ≥ 99.5% / 系統可用率 ≥ 99.5%]`

### Section 1: Counting & Reset Rules <br>一、驗收計數與重算判定規則

1. **Definition of "Unattended" / 「無駐點」定義:**\
   During UAT, Vendor engineers shall not be stationed on-site nor connect remotely to modify code, manually restart services, or tune model parameters. Any unauthorized intervention invalidates the day and triggers reset rules.\
   *驗收期間內，乙方工程師不得進駐現場，亦不得透過遠端連線修改程式碼、手動重啟服務或人工調整模型參數；若乙方因任何原因執行上述干預，該日視為無效日，且依情節觸發重算。*
2. **Daily Status Classifications / 三種單日判定狀態:**
   * **PASS (Valid Pass Day / 有效達標日):** Zero vendor intervention, no critical crashes, and all KPIs A/B/C meet baseline; cumulative count $+1$. <br>*當日無廠商人工干預、系統無重大當機，且核心指標全數達標，累計天數 $+1$。*
   * **HOLD (External Hold Day / 外部豁免暫停日):** External plant events (power outage, scheduled ERP/MES maintenance, no production scheduled) pause the counter without resetting. <br>*因甲方停電、ERP/MES 計畫性歲修、無排產或全廠網路斷線等純外部因素導致無法驗證，當日不計入 PASS 亦不歸零，順延一個工作天。*
   * **FAIL (System Failure / 系統異常觸發重算):** Triggered by any of the following <br>*發生以下任一情況，當日判定為 FAIL*：
     * Unauthorized vendor remote/on-site tuning or service restart (Code `S-02`). <br>*廠商人員擅自遠端登入或進場手動調參／重啟服務。*
     * Unplanned service crash, data loss, or failure to execute seamless fallback within **30 seconds** / **$< 500\text{ ms}$** (Code `S-01`). <br>*系統服務無預警崩潰、資料遺失，或未能於規定時間內無縫降級導致影響產線。*
     * Any core KPI falls below baseline for 2 consecutive working days (Code `S-03`). <br>*連續 2 個工作天任一核心量化指標未達 Baseline 門檻。*
3. **Reset Rule / 重算規則:**\
   Accumulating **2 FAILs** (or 1 critical production-halting failure) **resets the cumulative counter to zero**, requiring root-cause remediation before restarting the 30-day run.\
   *驗收期間內累計達 **2 次 FAIL**（或單次發生嚴重影響產線生產之異常），累計天數**歸零重算**，須由廠商排除根因後重新起算連續 30 個工作天。*

### Section 2: Daily Tracking Log (Day 1 – Day 30 Template) <br>二、每日追蹤紀錄表

| Cum. Days<br>*累計天數* | Date<br>*日期* | Zero Vendor Intervention<br>*廠商零介入確認* | Uptime / Fallback Status<br>*系統可用率／降級狀態* | Metric A: False Alarm ($\le X\%$)<br>*指標 A：誤報率* | Metric B: Accuracy ($\ge Y\%$)<br>*指標 B：準確率* | Exception Notes & Codes<br>*異常事件與處置備註* | Daily Status<br>*當日判定* | Buyer Sign-off<br>*甲方確認簽章* |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Day 1** | `[MM/DD]` | ☐ Yes ☐ No | `[99.8%]` <br>OK | `[3.2%]` | `[96.5%]` | No anomalies <br>*無異常* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **Day 2** | `[MM/DD]` | ☐ Yes ☐ No | `[100%]` <br>OK | `[2.8%]` | `[97.0%]` | E-01 Urgent preemption split OK <br>*緊急插單正常切分* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **Day 3** | `[MM/DD]` | ☐ Yes ☐ No | `[99.5%]` <br>OK | `[4.1%]` | `[95.8%]` | E-06 12s sensor glitch auto-backfilled <br>*瞬斷自動補齊* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
| **—** | `[MM/DD]` | ☐ Yes ☐ No | Plant Maintenance | — | — | X-01 Scheduled plant shutdown (Hold) <br>*全線歲修順延* | ☐ PASS<br>☐ HOLD<br>☐ FAIL |  |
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
| **Week 6 (Day 26–30)** | `[ ]` d | `[ ]` d | `[ ]` | **Cleared for Autonomous Internal Change Test / 達標放行內部人員獨立變更實測** | Buyer: ＿＿＿ / Vendor: ＿＿＿ |

### Doc 07 Applicability & Calibration by Manufacturing Maturity <br>Doc 07 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier <br>製造業成熟度類型 | Applicability <br>適用度 | Primary Validation Focus <br>30 天追蹤的核心驗證重點 | Calibration & Adjustments <br>微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠射出、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Cross-shift stability (`E-05`), operator override tolerance (`E-03`), and zero remote vendor retuning (`S-02`).<br>*重點驗證跨班穩定度、人工覆寫容錯與零遠端調參。* | Use verbatim; lock vendor VPN accounts to read-only before Day 1.<br>*無需修改；Day 1 前務必將廠商 VPN 帳號改為唯讀監控權限。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍、多品種）* | **100% Direct Use**<br>*100% 高度適用* | High-mix SKU changeover resilience (`E-02`), zero Takt-time degradation, and low false-stop rates.<br>*重點驗證多品種頻繁換線韌性、不拖慢節拍與低誤報停線率。* | Require at least **10 distinct SKU changeovers** to occur naturally during the 30-day window.<br>*規定 30 天驗證期內須自然涵蓋至少 **10 次不同料號換線**。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **95% High Fit**<br>*95% 高度適用* | Thermal drift stability across 24/7 cycles, tool-wear compensation, and edge buffer integrity (`E-06`).<br>*重點驗證連續運轉溫漂穩定度、刀具磨耗適應與邊緣緩衝完整性。* | Track **Cycle-Time Variance** and **False-Alarm Rate per 1,000 Cycles** as Metric A/B.<br>*將指標 A/B 設為「單件加工節拍變異度」與「每千次循環誤報率」。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **90% High Fit**<br>*90% 高度適用* | Multi-chamber consistency, zero wafer/lot scrap (`S-01`), and automated data-log export.<br>*重點驗證多腔體一致性、零報廢紀錄與自動日誌匯出。* | Automate the daily log directly from **MES/CIM Audit Logs** rather than manual sign-off sheets.<br>*將每日追蹤表改為「直接由 MES／CIM 系統稽核日誌自動產出」，免除人工簽核。* |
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

