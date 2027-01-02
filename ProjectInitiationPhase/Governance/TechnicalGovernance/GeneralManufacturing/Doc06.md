# Technical Governance Handbook for General & Smart Manufacturing Transformation <br>通用製造業與智慧製造轉型專案技術治理手冊  
## Doc 06｜Negotiation Counter-Tactics & Pushback Playbook (Gate 3)  <br>Doc 06｜談判反制策略與應對戰術指南   

[![Organizational Governance × Role Positioning](../../img/TechnicalGovernance.png)](../README.md)  

> **Document Purpose / 文件定位：**\
> This handbook establishes an end-to-end technical governance and procurement risk-mitigation framework for AI, Digital Twin, and automation integration initiatives across **general and smart manufacturing environments**—spanning discrete assembly (EMS), precision machining, automotive components, and brownfield/greenfield mixed-generation shop floors. Drafted with **authoritative English engineering and contractual terminology as the primary language** alongside Taiwanese industrial Traditional Chinese, all checklists, RFP confirmation forms, exception state specifications, and SOW clauses are ready for immediate deployment in cross-border or Tier-1 SI engagements. Each document concludes with a tailored **Maturity Applicability & Calibration Matrix**.\
> *本手冊為**通用製造業與智慧製造轉型環境**（涵蓋電子組裝／EMS、精密機械、汽車零組件及跨世代混合產線）建立全生命週期的技術治理與採購風險控管框架，涵蓋前期廠商技術評估、管理層對齊、RFP 招標規格鎖定、SOW 合約防雷條款及最終 UAT 穩定度驗收。全冊以**精準的英文工程與合約法務術語為主體**，輔以台灣製造業與系統整合（SI）實務繁體中文用語，可直接套用於跨國專案或一級系統整合商發包作業；每份文件末均附有專屬的「不同製造業成熟度適用度與參數微調對照表」。*

---

### 1. Pushback: *"Manufacturing shop floors have too many external variables; we cannot underwrite your line's raw material, tooling wear, or machine variations."*  

**業務反制：**「製造業現場變數太多，我們不能替你們產線的原料、刀具磨耗或機台異常背書。」
* **Counter-Response / 反制回應:**

  > *"Agreed—we aren't asking you to underwrite raw material defects or mechanical breakdowns. That is precisely why external disruptions (network drops, lot swaps, warm-ups/FAI) are carved out as `HOLD` or valid exception states in our UAT rules. As long as your system accurately detects and flags those states without crashing or false-alarming, it passes. We are verifying that under normal production, your system runs 30 days without your engineers babysitting the parameters."*\
  > 「完全同意，我們不會讓你們替原料變異或機台機械故障背書。所以我們在合約附件裡已經把『外部異常（如斷線、原料換批、試模暖機）』列為排除條件——只要系統能正確識別並標記這些狀態、不誤報、不當機，就算通過。我們要驗的不是產線零故障，而是**在正常生產條件下，系統不需要你們派人天天在後面手動校正也能穩定跑滿 30 天**。」

### 2. Pushback: *"30 consecutive working days is too long and delays our invoicing; standard UAT is 5 to 7 days."*

**業務反制：**「連續 30 個工作天太長了，會拖慢請款時程，通常驗收期是 5 到 7 天。」
* **Counter-Response / 反制回應:**

  > *"Seven days only proves the UI loads—it doesn't test model drift across high-mix SKU changeovers or cross-shift stability. To protect your cash flow, we can split the milestone: pay a tranche upon functional UAT sign-off, and tie the final 20% holdback to the 30-day unattended stability run. If the system is as stable as your pitch deck claims, you won't need to deploy a single engineer during those 30 days—just collect the final invoice when the clock finishes."*\
  > 「7 天只能驗證『畫面能動』，驗證不了多樣化換線後的模型漂移與跨班交接穩定度。如果你們擔心請款時程，我們可以拆付款節點：**系統功能測試通過先付一筆，後面這 30 天無駐點穩定運作期是為了放行最後的 20% 尾款留置金**。系統如果真的像簡報說的那麼穩定，這 30 天你們根本不用派人，等時間到直接請款就好。」

### 3. Pushback: *"Go-live always requires our engineers on-site for hypercare and tuning; zero intervention goes against industry practice."*

**業務反制：**「剛上線一定需要我們的工程師在場『陪跑與優化』，完全不介入不符合導入常理。」
* **Counter-Response / 反制回應:**

  > *"We welcome your engineers on-site during the initial hypercare/stabilization window (e.g., first 2 weeks), which does not count toward the 30 days. However, hypercare must end—the **30-day unattended countdown starts the day you formally declare tuning complete and hand over the system**."*\
  > 「上線初期（例如前 2 週的 Stabilize 階段）我們非常歡迎你們工程師進場調校，這段期間不算進 30 天。但陪跑總有結束的一天——**30 天無駐點倒數，是從你們宣布『調校完成、正式交付使用』的那一天才開始算**。」

### 4. Pushback: *"Our algorithms and core architecture are proprietary IP; we cannot expose source code for client modification."*

**業務反制：**「演算法模型屬於我們的智慧財產權（IP），不可能開放原始碼給客戶自己改。」
* **Counter-Response / 反制回應:**

  > *"We have zero interest in your proprietary algorithm source code. What we are testing is **white-box configuration capability (Configuration, not Coding)**—adding an identical machine node, importing a new SKU recipe, and adjusting alert thresholds. If changing a threshold requires a paid CR for your developers to edit source code, the architecture is overly coupled."*\
  > 「我們對你們的核心演算法原始碼完全沒興趣，也不需要你們交出來。我們要驗的是**白盒配置能力（Configuration, not Coding）**——我們必須能自己新增一台同型號機台、匯入新料號參數、調整警報上下限。如果連調個門檻值都要寫變更單請你們工程師改 code，那代表這套系統的架構耦合度有問題。」

### 5. Pushback: *"Once your staff attend training, we issue completion certificates; nobody tests the client's engineers during UAT."*

**業務反制：**「只要你們人員有來上教育訓練，我們就會發結業證書，沒人在驗收時考客戶工程師的。」
* **Counter-Response / 反制回應:**

  > *"We aren't testing our engineers—we are **auditing the usability of your O&M interface and SOP manuals**. If our qualified engineers cannot add a sensor/machine node following your manuals without your consultants stepping in, knowledge transfer has failed, and we cannot release the holdback."*\
  > 「這不是在考我們的工程師，這是在**驗收你們交付的『操作手冊與維護介面』到底能不能用**。如果在你們顧問完全不出手、只靠你們給的 SOP 手冊的情況下，連我們有背景的工程師都跑不通『新增一個感測器或機台節點』，那代表知識移轉根本還沒完成，這筆尾款我們沒辦法放行。」

### 6. Pushback: *"If your internal staff misconfigure parameters and degrade model accuracy, who bears warranty liability?"*

**業務反制：**「萬一你們內部人員自己改參數改壞了、導致模型不準，保固責任算誰的？」
* **Counter-Response / 反制回應:**

  > *"That's easily solved by including **Configuration Versioning and One-Click Rollback** in the system. If our team misconfigures a setting, we roll back to your UAT-certified baseline snapshot and warranty remains intact—protecting both parties."*\
  > 「我們在系統裡加上**參數版控（Configuration Versioning）與一鍵還原（Rollback）機制**就好。我們自己改壞了，一鍵還原回你們驗收時的基準版本，保固照算；這剛好也列進你們系統的必備防呆功能裡，對雙方都有保障。」

### Doc 06 Applicability & Calibration by Manufacturing Maturity <br>Doc 06 不同製造業成熟度的適用度與微調對照

| Manufacturing Maturity Tier <br>製造業成熟度類型 | Applicability <br>適用度 | Most Frequent Vendor Pushbacks <br>最常遇到的業務反制 | Calibration & Adjustments <br>微調重點 |
| :--- | :--- | :--- | :--- |
| **Traditional Manufacturing**<br>*傳統製造業（金屬加工、塑膠射出、紡織、食品、化工）* | **100% Direct Use**<br>*100% 原封不動適用* | Pushbacks #1, #3, #5 ("Too many shop-floor variables", "Needs continuous hypercare", "Training certificate is enough").<br>*最常遇到「現場變數太多」、「需要長期陪跑」、「發訓練證書就好」。* | Use verbatim; emphasize milestone payment splits (#2) to overcome CFO/sales cash-flow objections.<br>*逐字沿用；善用第 2 題「拆段付款」化解業務對請款時程的抗拒。* |
| **Discrete Assembly / EMS / Auto Parts**<br>*電子組裝／EMS／汽車零組件（高節拍時間、多樣化）* | **95% High Fit**<br>*95% 高度適用* | Pushbacks #1, #2, #4 ("Frequent SKU changeovers cause drift", "30 days is too long", "IP protection").<br>*最常遇到「頻繁換線導致模型漂移」、「30 天太長」、「IP 保護不能開介面」。* | Emphasize **self-service SKU/recipe onboarding** in Pushback #4 so NPI launches aren't bottlenecked by vendor CRs.<br>*在第 4 題強調「新產品導入（NPI）自助式上架機制」，避免因供應商的變更請求（CR）而受阻。* |
| **Precision Machining & Robotics**<br>*精密機械／工具機／工業機器人應用* | **90% High Fit**<br>*90% 高度適用* | Pushbacks #4, #5, #6 ("Controller parameters are proprietary", "Warranty voided if client modifies thresholds").<br>*最常遇到「控制器參數屬專有技術」、「客戶自行調整門檻值不予保固」。* | Pair Pushback #6 with **Role-Based Access Control (RBAC)** separating Process Engineer vs. Operator permissions.<br>*將第 6 題結合「製程工程師與作業員分級權限（RBAC）」來化解保固爭議。* |
| **Highly Automated / Semiconductor Fab / OSAT**<br>*晶圓代工／先進封測／高度自動化無人工廠* | **80% Selective Use**<br>*80% 選擇性適用* | Pushbacks #2, #4, #6 ("Cleanroom/fab UAT windows are tight", "Black-box AI IP", "Multi-chamber drift liability").<br>*最常遇到「無塵室驗證窗口緊湊」、「黑盒演算法 IP」、「多腔體漂移責任歸屬」。* | Reframe Pushback #3 around **Remote-Access Air-Gap Rules** (vendors cannot VPN into fab tools during the 30-day run).<br>*將第 3 題聚焦在「資安斷網隔離（驗收期間禁止遠端 VPN 連入機台）」。* |

### Doc 06 Technical Abbreviations & Glossary <br>Doc 06 技術用語縮寫說明對照表

| Abbreviation <br>縮寫 | Full English Term <br>英文全名 | Taiwan Industrial Traditional Chinese <br>台灣製造與系統整合專業譯名 | Context & Functional Definition <br>本文件脈絡與實務定義 |
| :--- | :--- | :--- | :--- |
| **IP** | Intellectual Property | 智慧財產權 | Proprietary vendor algorithms, source code, and compiled models (distinct from user-facing configuration UIs).<br>*廠商專有的演算法原始碼與模型架構（與白盒參數設定介面明確區隔）。* |
| **RBAC** | Role-Based Access Control | 角色型存取權限控管（分級權限） | Security mechanism restricting who can modify system thresholds (Process Engineers) vs. read-only viewing (Operators).<br>*依職務角色切分系統操作權限（如製程工程師可調門檻值、作業員僅能檢視）的資安機制。* |
| **VPN** | Virtual Private Network | 虛擬私人網路（遠端連線通道） | Encrypted remote-access tunnel used by vendors to connect to plant servers; must be locked/audited during UAT.<br>*廠商從外部遠端連入廠區伺服器的加密通道；30 天驗收期間須鎖定或設為唯讀稽核。* |
| **CFO** | Chief Financial Officer | 財務長 | Executive stakeholder concerned with milestone cash-flow pacing and CapEx/OpEx budget predictability.<br>*關注分期付款節奏與資本／營運預算可控性的企業財務決策高層。* |
| **Hypercare** | Post-Go-Live Hypercare Window | 上線初期陪跑與密集調校期 | Defined stabilization period immediately after go-live where vendor engineers tune parameters prior to UAT start.<br>*系統剛上線時的集中調校穩定階段，須在宣告結案並起算 30 天無駐點驗收前正式結束。* |
| **Rollback** | Configuration Rollback / Snapshot Restore | 參數版控與一鍵還原機制 | Ability to revert modified thresholds or recipes back to a certified UAT baseline snapshot with one click.<br>*當內部人員誤調參數時，可一鍵還原至驗收基準快照並維持保固有效的防呆機制。* |


---

# License｜授權條款

![BY NC SA](../../../../img/Cc-by-nc-sa.png)     
Negotiation Counter-Tactics & Pushback Playbook (Gate 3) © 2026 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
談判反制策略與應對戰術指南 © 2026 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

