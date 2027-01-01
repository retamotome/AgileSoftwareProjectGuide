# Project Initiation Phase  <br>專案啟動階段  

[![Project Initiation Phase](./img/ProjectInitiationPhase.png)](../README.md)  

## Overview｜概述

The initiation phase establishes the foundation for a successful Agile software project. Key activities include defining the project vision, assembling the team, and setting up initial plans and practices.  
啟動階段為成功的敏捷軟體專案奠定基礎。主要活動包括定義專案願景、組建團隊，以及建立初始計畫與實務運作方式。



## Initial planning｜初始規劃

* Develop a high-level roadmap and identify major milestones.  
  建立高階產品路線圖並定義主要里程碑。
* Establish core Agile practices such as sprint planning, daily stand-ups, sprint reviews, and retrospectives.  
  建立核心敏捷實務，例如 Sprint 規劃、每日站立會議（Daily Stand-up）、Sprint Review 與回顧會（Retrospective）。
* Define a clear project vision and measurable objectives to align stakeholders and the team on expected outcomes and success criteria.  
  定義清晰的專案願景與可衡量的目標，以確保利害關係人與團隊對預期成果與成功標準達成共識。

<details>
<summary>News and Reference｜參考資訊</summary>

> + Here is an informative **manga** about project management: [マンガでわかるプロジェクトマネジメント](https://www.amazon.co.jp/%E3%83%9E%E3%83%B3%E3%82%AC%E3%81%A7%E3%82%8F%E3%81%8B%E3%82%8B%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%83%9E%E3%83%8D%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88-%E5%BA%83%E5%85%BC%E4%BF%AE-ebook/dp/B00LAZPL6C). Although this edition is based on an older PMI PMBOK Guide **without** Agile concepts, its Project Management Knowledge Areas remain valuable references.  
> 這是一部關於專案管理的實用**漫畫**：[マンガでわかるプロジェクトマネジメント](https://www.amazon.co.jp/%E3%83%9E%E3%83%B3%E3%82%AC%E3%81%A7%E3%82%8F%E3%81%8B%E3%82%8B%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%83%9E%E3%83%8D%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88-%E5%BA%83%E5%85%BC%E4%BF%AE-ebook/dp/B00LAZPL6C). 雖然此版本基於較舊的PMI PMBOK指南，**未**包含敏捷概念，但其專案管理知識領域仍是寶貴的參考資料。   
>     + Chinese version 中文版: [世界第一簡單專案管理](https://www.books.com.tw/products/0010620993)   
> 
> + [Agile Product Management with Scrum: Creating Products that Customers Love](https://www.amazon.com/Agile-Product-Management-Scrum-Addison-Wesley/dp/0321605780)  
>     + Chinese version 中文版: [Scrum 敏捷產品管理：打造客戶喜愛的產品](https://www.tenlong.com.tw/products/9789864345601)  
> 
> + 2026-06-10 [前台積電主管親選！讀完這 6 本書，您也能帶出高績效團隊](https://www.managertoday.com.tw/columns/view/72320)  
> + 2026-05-29 [「我們確實落後！」皮蔡的誠實告白：Google 在 AI 賽道上做了哪些取捨？](https://www.managertoday.com.tw/articles/view/72229)  

</details>  

## Management Policy｜管理政策   

* [Agile Code of Conduct｜敏捷準則](./Policy/Agile-Code-of-Conduct.md)   
* [Team Collaboration Principles｜團隊協作原則](./Policy/Team-Collaboration-Principles.md)  
* [Software Security Management Policy｜軟體安全管理政策](./Policy/Software-Security-Management/Software-Security-Management-Policy.md)   
  * [Software Security Management Implementation Guidelines｜軟體安全管理施行細則](./Policy/Software-Security-Management/Software-Security-Management-Action.md)   

| Handbook 手冊 | Description 說明 | 
|:-----|:-------|
| <a href="./Governance/Technical%20Governance/README.md" target="_blank"><image src="./Governance/img/TechnicalGovernance.png" width="200"></a> | [Technical Governance & Vendor Risk Mitigation Handbooks <br>技術治理與廠商風險控管手冊](./Governance/Technical%20Governance/README.md) <br>This governance suite is a practical, end-to-end operational toolkit designed to bridge the gap between executive vision and engineering reality in digital transformation, AI, and enterprise system integration projects. Rather than relying on abstract project management theory, these two handbooks provide concrete checklists, contractual guardrails, negotiation playbooks, and objective acceptance metrics to prevent scope creep, vendor lock-in, and "demo-ware" failures.<br>本套技術治理文件是一組兼具實務性與全生命週期視角的營運工具，旨在消弭數位轉型、AI 導入與企業系統整合專案中「高階管理層願景」與「底層工程實務」之間的落差。本系列不涉及抽象的專案管理理論，而是直接提供可執行的檢核表、合約工作說明書（SOW）風險防範條款、議價談判應對策略以及客觀驗收指標，協助專案團隊於簽約前明確界定技術範圍，有效防範無限期追加客製費用、廠商綁定（Vendor Lock-in）以及「概念驗證展示成功、正式上線無法運作」之專案風險。  <br>☑️ English ☑️ Chinese  |

## Environment Setup｜環境建置

* Conduct a feasibility analysis of initial candidate solutions.  
  對初步候選方案進行可行性分析。
* When possible, provide a virtual environment so developers can implement and validate solutions without relying on physical hardware.  
  在可行情況下提供虛擬環境，使開發人員能在不依賴實體硬體的情況下進行實作與驗證。

**Tutorials｜教學**

* GitLab 
  * [Draw.io Integration with GitLab](./Environment/GitLab/drawio-Integration.md)   
  * [GitLab Container Registry Quick Setup](./Environment/GitLab/Enable-Container-Registry.md)    
* CI/CD  
  * [Automated Precheck Source Code](./Environment/CICD/Precheck-Source-Code.md)    

## Team formation and roles｜團隊組成與角色

* Identify required roles and assemble a cross-functional team with the necessary skills and experience.  
  辨識所需角色並組建具備必要技能與經驗的跨職能團隊。
* Provide explicit role descriptions, decision-making authorities, and escalation paths to ensure clarity and accountability.  
  提供明確的角色說明、決策權責與升級（escalation）流程，以確保責任清楚與可追溯。

| Guidance 指南 | Description 說明 | 
|:-----|:-------|
| <a href="./Governance/OrganizationalRole.md" target="_blank"><image src="./Governance/img/OrganizationalRole.png" width="200"></a> | [Organizational Governance × Role Positioning: Collaboration Strategy & Exit Signals<br>組織治理結構 × 角色定位：合作策略與離場訊號](./Governance/OrganizationalRole.md) <br>This note cross-references underlying **organizational governance** (system-driven vs. relationship/founder-driven) with individual **role positioning** (delivery vs. calibration), establishing a universal evaluation and risk-control framework.<br>本筆記將組織底層的**治理結構**（制度流程驅動 vs. 核心人物關係驅動）與個人的**角色定位**（交付型角色 vs. 校準型角色）交叉比對，建立一套通用評估與風險控管框架。  <br> ☑️ English ☑️ Chinese  |

| Series 系列 | Description 說明 |
|:--|:----------|
| <a href="https://github.com/retamotome/SelfDirectedTraining/blob/main/OpenCourseware/CorporateWorld/README.md" target="_blank"><image src="https://github.com/retamotome/SelfDirectedTraining/raw/main/OpenCourseware/CorporateWorld/img/Corporate.png" width="200"></a> | [The "Inner Circle" Playbook Trilogy｜伯樂 × 千里馬 攻防三部曲](https://github.com/retamotome/SelfDirectedTraining/blob/main/OpenCourseware/CorporateWorld/README.md) <br>Decoding how traditional and multinational managers evaluate "insiders," how professionals maintain boundaries without taking sides or overexposing themselves, and how leaders partner with un-co-optable independent advisors.<br>拆解傳產與外商主管挑選「自己人」的真實盤算、部屬「不站隊／不交心」的生存邊界，以及如何與無法被收編的獨立軍師共舞。<br>☑️ Chinese Only  |

### Agile Team｜敏捷團隊

**Companion Video 參考影片**:  

| Video 影片 | Description 說明 |
|:--|:----------|
| <a href="https://github.com/retamotome/SelfDirectedTraining/blob/main/Management/2026-02-22_AgileTeam/README.md" target="_blank"><image src="https://github.com/retamotome/SelfDirectedTraining/raw/main/Management/2026-02-22_AgileTeam/img/Thumbnail.png" width="200"></a> | [Agile Team — Identification and Management｜敏捷團隊：識別與管理](https://github.com/retamotome/SelfDirectedTraining/blob/main/Management/2026-02-22_AgileTeam/README.md) <br>Four Team Types Mapped to Four ARCI Management Models, Applicable to Five Task Assignment Scenarios: Build and Manage Agile Teams Effectively!<br>４大團隊類型，對應４種 ARCI 管理模型，適用５大情境任務指派。正確地打造與管理敏捷團隊！<br> ☑️ English ☑️ Chinese   |

This video introduces:  
本影片介紹：

* **Authority Matrix Framework** — tailored to team maturity levels.  
  **權責矩陣（Authority Matrix）架構** — 依據團隊成熟度進行調整。
* **ARCI(RACI) Models** — clarifying roles and responsibilities across different team maturity stages.  
  **ARCI（或 RACI）模型** — 釐清不同成熟度階段的角色與責任。
* **Cynefin Framework** — five situational domains to help managers understand complexity, assign tasks effectively, and match team capabilities to context.  
  **Cynefin 架構** — 五種情境領域，協助管理者瞭解複雜度、有效分派任務並匹配團隊能力。


#### Agile Team Maturity｜敏捷團隊成熟度

Only teams with a **high level of maturity** can truly operate as Agile teams. Maturity is reflected not only in technical competence but also in the **attitudes and behaviors** expected of the right people for Agile work. Respect, accountability, openness to feedback, and a commitment to continuous improvement are essential.  
只有具備**高度成熟度**的團隊，才能真正以敏捷方式運作。成熟度不僅體現在技術能力上，也包含適合敏捷工作的**態度與行為**，例如尊重、負責任、樂於接受意見，以及持續改善的承諾。

For detailed expectations regarding team conduct and professional standards, please refer to the [Agile Code of Conduct](./Policy/Agile-Code-of-Conduct.md).  
有關團隊行為與專業標準的詳細規範，請參考 [敏捷準則](./Policy/Agile-Code-of-Conduct.md)。



#### ARCI(RACI) Model for Agile Team｜敏捷團隊的 ARCI（RACI）模型

**ARCI(RACI) Models** — Used to clarify roles and responsibilities, especially as teams evolve from low to high maturity.  
**ARCI（RACI）模型** — 用於釐清角色與責任，特別適用於團隊從低成熟度轉型至高成熟度的過程。   
In early-stage or hierarchical teams, ARCI can help define ownership explicitly; however, in mature Agile teams, responsibility becomes more collective and less role-centric.  
在初期或階層式組織中，ARCI 有助於明確定義責任歸屬；但在成熟的敏捷團隊中，責任會更偏向團隊共同承擔，而非單一角色。  

**Important note 重要說明：**  
In Agile contexts, there is typically **no fixed “A” (Accountable) role assigned to a single individual**. Instead:  
在敏捷情境下，通常**不會將「A（最終負責）」固定指派給單一個人**，而是：

* Accountability is **shared at the team level**, reflecting collective ownership of outcomes.  
  責任由**團隊共同承擔**，體現對成果的集體擁有權。
* Decision-making authority is often **distributed**, guided by team agreements rather than rigid role assignment.  
  決策權通常採**分散式**，由團隊共識而非僵化角色分工來引導。
* Roles such as Product Owner may facilitate decisions, but they do not act as a single point of accountability in the traditional RACI sense.  
  雖然 Product Owner 等角色可協助決策，但在傳統 RACI 意義下並非唯一責任承擔者。

Therefore, ARCI should be applied **adaptively**:  
因此 ARCI 應採取**彈性應用**：

* **Low maturity teams:** Use ARCI more explicitly to reduce ambiguity and clarify expectations.  
  **低成熟度團隊：** 明確使用 ARCI，以降低模糊性並釐清期望。
* **High maturity Agile teams:** Use ARCI lightly or as a discussion tool, ensuring it does not undermine team autonomy or shared accountability.  
  **高成熟度敏捷團隊：** 輕量使用 ARCI 或作為討論工具，避免影響團隊自主性與共同責任。   


---

# License｜授權條款

![BY NC SA](../img/Cc-by-nc-sa.png)     
Project Initiation Phase © 2023 by Jen Yuan Pan is licensed under the  `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
專案啟動階段 © 2023 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice｜AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  

