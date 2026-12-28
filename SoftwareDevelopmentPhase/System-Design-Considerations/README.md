# Practical System Design Considerations  <br>系統設計實務考量  

[![Practical System Design Considerations](./../img/PracticalSystemDesignConsiderations.png)](../../README.md)  

## Overview | 概要  

This section provides a concise overview of key reliability strategies and general considerations essential during the Requirement Analysis phase of software engineering and project management, along with practical tips based on my real-world experience.   
本章節提供在軟體工程與專案管理的需求分析階段中，關鍵可靠性策略與一般考量的簡要概述，並附上我在實務經驗中的一些實用建議。

### Open Resources | 開放資源  

| Course 課程 | Description 說明 | 
|:-----|:-------|
| <a href="https://github.com/retamotome/SelfDirectedTraining/blob/main/OpenCourseware/SystemDesignPhilosophy/README.md" target="_blank"><image src="https://github.com/retamotome/SelfDirectedTraining/raw/main/OpenCourseware/SystemDesignPhilosophy/img/SystemDesignPhilosophy.png" width="200"></a> | [以四大關鍵思維看系統設計哲學](https://github.com/retamotome/SelfDirectedTraining/blob/main/OpenCourseware/SystemDesignPhilosophy/README.md)<br>☑️ Chinese Only<br>This course explores system design through systems thinking, software engineering principles, and interdisciplinary perspectives. By challenging conventional assumptions, analyzing trade-offs, learners will develop the ability to identify root causes, simplify complexity, and discover effective solutions that optimize the system as a whole. <br>本課程結合系統思維、軟體工程原則與跨領域觀點，探索系統設計的核心。透過挑戰既有假設、分析取捨，培養學習者洞察問題根源、化繁為簡，並尋找能夠最佳化整體系統的有效解決方案之能力。  |  


## Prerequisites ｜ 前置條件

Effective system design is built upon a solid understanding of business requirements. Prior to entering the system architecture and functional design phases, business requirements should be clearly elicited, analyzed, and documented. A well-defined set of business requirements provides a consistent foundation for decision-making throughout the design process and helps reduce project risks, rework efforts, and long-term maintenance costs. For detailed concepts, processes, and practical techniques related to business requirement definition, please refer to [Business Requirement Definition](https://github.com/retamotome/SelfDirectedTraining/blob/main/AgileSoftwareEngineering/2025-12-08_BusinessReqDef/README.md).   
系統設計的品質高度依賴需求分析的完整性。在進入系統架構與功能設計階段之前，應先充分釐清並定義商業需求，以建立一致且明確的設計基礎，降低後續開發與維護成本。關於商業需求定義的概念、流程與實務方法，請參考 [Business Requirement Definition 商業需求定義](https://github.com/retamotome/SelfDirectedTraining/blob/main/AgileSoftwareEngineering/2025-12-08_BusinessReqDef/README.md)。   

For guidance on writing requirements, see [Writing Requirements Effectively](../../BusinessDevelopmentPhase/BusinessRequirementDefinition/Writing-Requirements-Effectively.md).   
關於撰寫需求的實作指引，請參閱 [撰寫需求的高效方法](../../BusinessDevelopmentPhase/BusinessRequirementDefinition/Writing-Requirements-Effectively.md)。   


## System Analysis | 系統分析  

Both the [Business Development Phase](../../BusinessDevelopmentPhase/README.md) and the System Analysis Phase share the following three key stages:  
[商業(需求)發展階段](../../BusinessDevelopmentPhase/README.md) 與 系統分析階段 皆包含以下三項核心階段：  

1. Gather direct functional requirements and expectations from customers and stakeholders.  
蒐集來自客戶與利害關係人的直接功能需求與期望。  
2.  Collect and analyze considerations not only from customers and stakeholders, but also from our organization, competitors, partners, regulatory constraints, and market conditions.  
蒐集並分析不僅來自客戶與利害關係人的考量，也包含組織本身、競爭對手、合作夥伴、法規限制以及市場環境等相關因素。  
3.  Integrate all identified considerations, evaluate business value against development and operational costs, and refine the solution scope to maximize return on investment (ROI) throughout the entire product lifecycle.  
整合所有已識別的考量因素，評估商業價值與開發、維運成本之間的平衡，並根據整體產品生命週期的投資報酬率（ROI）來調整與收斂產品範圍。  

System analysis is not merely a process of translating customer requests into technical specifications. It requires balancing business objectives, stakeholder expectations, market competitiveness, technical feasibility, risks, and lifecycle costs to determine the most valuable and sustainable solution.  
系統分析不只是將客戶需求轉換成技術規格的過程，更需要在商業目標、利害關係人期望、市場競爭力、技術可行性、風險以及生命週期成本之間進行權衡，以找出最具價值且可持續發展的解決方案。  

For practical examples and exercises related to Business Development and System Analysis, please refer to the following resources:   
有關商業發展與系統分析的實務案例與演練，請參考以下資源：  

| Stage Case<br>階段範例 | Stage 1<br>階段 1 | Stage 2<br>階段 2 | Stage 3<br>階段 3 | 
| :--- |:--- |:--- |:--- |
| [Business Requirement Definition<br>商業需求定義](https://github.com/retamotome/SelfDirectedTraining/blob/main/AgileSoftwareEngineering/2025-12-08_BusinessReqDef/README.md) | Identification<br>需求識別 | General Considerations<br>通用考量項目 | Requirement Prioritization<br>需求優先排序 | 
| [Peach Blossom Formation Case Study<br>從桃花陣到桃花海陣](https://github.com/retamotome/SelfDirectedTraining/blob/main/OpenCourseware/SystemDesignPhilosophy/2026-08-26.md)<br>☑️ Chinese Only | <a href="https://github.com/retamotome/retamotome/blob/main/reference/CharacterBible.md"><image src="https://github.com/retamotome/retamotome/raw/main/reference/img/Orion.png" width="50"></a><br>Presented by [Orion](https://github.com/retamotome)<br>由 [Orion](https://github.com/retamotome) 解說<br>Technical Excellence<br>技術最佳解 | <a href="https://github.com/retamotome/retamotome/blob/main/reference/CharacterBible.md"><image src="https://github.com/retamotome/retamotome/raw/main/reference/img/August.png" width="50"></a><br>Presented by [August](https://github.com/retamotome)<br>由 [August](https://github.com/retamotome) 解說<br>Business Optimization<br>全局最佳解 | <a href="https://github.com/retamotome/retamotome/blob/main/reference/CharacterBible.md"><image src="https://github.com/retamotome/retamotome/raw/main/reference/img/Thomas.png" width="50"></a><br>Presented by [Thomas](https://github.com/retamotome)<br>由 [Thomas](https://github.com/retamotome) 解說<br>Lean / Simplicity<br>精實簡約最佳解 |


## System Architecture | 系統架構  

In software engineering, a system is often broadly divided into two parts: User Space (or Application Space) and Kernel Space.   
在軟體工程中，系統通常可大致區分為兩個部份：使用者空間（或應用程式空間）與核心（Kernel）空間。  

When designing in **User Space**, factors like **variability** and **scalability** should be considered from the user's perspective. In **Kernel Space**, **stability** is the top priority, as it is the most critical requirement for the kernel.   
在設計 **使用者空間** 時，應從使用者的觀點考量像是 **多樣性** 與 **可擴充性** 等因素；而在 **核心空間** ，**穩定性** 通常是首要考量，因為它是核心最關鍵的需求。  

There is **no** universal system architecture that fits all scenarios. In reality, **system architecture is influenced by user behavior, hardware constraints, physical environment, contractual limitations, compliance policies, and more**.  
一套放諸四海皆準的系統架構並不存在；實務上系統架構會受到使用者行為、硬體限制、實體環境、合約限制、合規政策等多種因素影響。 

<details>
<summary>News and Reference｜參考資訊</summary>

+ [Fundamentals of Software Architecture: An Engineering Approach, 2020](https://www.amazon.com/Fundamentals-Software-Architecture-Comprehensive-Characteristics/dp/1492043451)  
  + [軟體架構原理｜工程方法, 2021](https://www.tenlong.com.tw/products/9789865026615)  
+ [Software Architecture Metrics: Case Studies to Improve the Quality of Your Architecture, 2022](https://www.amazon.com/Software-Architecture-Metrics-Studies-Improve/dp/1098112237)  
  + [軟體架構指標｜改善架構品質的案例研究, 2022](https://www.tenlong.com.tw/products/9786263243583)  
+ [Foundations of Scalable Systems, 2022](https://www.oreilly.com/library/view/foundations-of-scalable/9781098106058/)  
  + [建構可擴展系統｜設計分散式架構, 2025](https://www.books.com.tw/products/0011032670)   

</details>

## Build a Trouble-Shootable System | 建置可排障的系統  

Troubleshooting is never easy, often because "ease of troubleshooting" is rarely considered during the requirement analysis phase. Software engineering is not just about processes, procedures, management, and quality assurance—it also provides mechanisms and methods to build systems that are easier to troubleshoot, especially when issues occur and logs are missing.   
除錯與排障向來不容易，常見原因是「排錯便利性」這類需求在需求分析階段往往未被充分列入考量。軟體工程除了流程、行程、管理與品質保證外，也應提供讓系統在遇到問題或缺乏日誌時仍能較容易排查的機制與作法。  

### Diagnostic Framework | 診斷框架設計
Please refer to the [MCU Diagnostic Framework Design Specification](./Logging-Architecture/MCUDiagnosticFramework.md) for details.  
詳細內容請參考 [MCU 診斷框架設計規格書](./Logging-Architecture/MCUDiagnosticFramework.md)。  

### Logging Architecture | 日誌架構設計
Please refer to the [Logging Architecture](./Logging-Architecture/README.md) and [Audit Log and System Log](./Logging-Architecture/AuditLog-SystemLog.md) for details.   
詳細內容請參考 [日誌架構設計](./Logging-Architecture/README.md) 以及 [稽核日誌 與 系統日誌](./Logging-Architecture/AuditLog-SystemLog.md)。     

### Resource Usage | 資源使用  

Do **not** assume logs will always be saved when errors occur—especially during critical failures such as crashes, power outages, segmentation faults, or sudden reboots.  
切勿假設在錯誤發生時日誌一定會被保存——尤其是在發生崩潰、斷電、段錯（segfault）或突然重啟等關鍵故障時。  

Fortunately, Linux provides several mechanisms to capture system state (e.g., kernel dumps, memory dumps, process dumps) when a crash or segfault happens and there is no time to write logs.   
幸運的是，Linux 提供多種機制在系統崩潰或段錯且無法即時寫入日誌時擷取系統狀態（例如核心傾印、記憶體傾印、行程傾印等）。  

Always ensure that **at least 30% of system resources** (CPU, memory, disk, etc.) **remain available**, and **implement timely dumps** when sudden failures occur.   
務必確保至少保留 **30% 的系統資源**（CPU、記憶體、磁碟等）可用，並在突發故障時觸發及時的傾印機制。  


> [!note]  
> Data sync operations do **not** guarantee that information is permanently written to disk. Many enterprise‑grade high‑performance drives employ **volatile DRAM in write‑back caching** to accelerate transfers. While this improves throughput, it also introduces risk: if a power failure occurs before cached data is flushed to non‑volatile storage, the data in DRAM is lost, resulting in potential corruption or incomplete writes.  
> 資料同步（Data sync）操作並 **不** 保證資訊會永久寫入磁碟。許多企業級高效能硬碟採用 **具揮發性的 DRAM 寫回快取（write‑back caching）**  來加速傳輸。雖然這能提升效能，但也帶來風險：若在快取資料尚未刷新到非揮發性儲存之前發生斷電，DRAM 中的資料將會遺失，導致潛在的資料毀損或寫入不完整。  
> Please refer to the [Data Processing Strategy](./Data-Processing-Strategy.md) for details.    
> 詳細內容請參考 [資料處理策略](./Data-Processing-Strategy.md)。  


### Memory Dump Strategy | 記憶體傾印策略

- Perform memory dumps **after processing large datasets in memory**, particularly when the system is under heavy load or showing performance degradation.  
  在記憶體處理大量資料集或系統負載高、性能下降時，執行記憶體傾印。  
- Dumps provide a **snapshot of the system state**, helping prevent data loss and enabling detailed post‑mortem analysis.  
  傾印提供系統狀態的快照，有助於防止資料遺失並支援詳細的事後分析。  
- They are essential for diagnosing **memory leaks, bottlenecks, and hidden issues** that may not be visible through logs alone.  
  傾印對於診斷 **記憶體洩漏、效能瓶頸與隱藏問題**（單靠日誌可能無法察覺）非常重要。  
- Regularly scheduled or event‑triggered dumps improve **system reliability and troubleshooting efficiency**.  
  定期排程或事件觸發的傾印能提升系統可靠度與排障效率。  
- Ensure dumps are securely stored and accessible for analysis, while considering **data sensitivity and compliance requirements**.  
  確保傾印檔案以安全方式儲存且可供分析，同時顧及資料敏感性與合規性要求。  

## Build a Quality-Assurable System | 建立可品質保證的系統   

### System Mode and State | 系統模式與狀態   
Please refer to the [System Mode and State](./System-Mode-and-State.md) for details.  
詳細內容請參考 [系統模式與狀態](./System-Mode-and-State.md)。

### System Health Monitoring｜系統健康監控
Please refer to the [System Health Monitoring](./Healthy-Monitoring/README.md) for details.  
詳細內容請參考 [系統健康監控](./Healthy-Monitoring/README.md)。  

## Failure Tolerance Strategy | 失效容忍策略   

### Overview | 概述  
Please refer to the [From Error Handling to Robustness: Understanding Fault Tolerance, Resilience, and Graceful Degradation](RobustnessOverview.md) for details.  
詳細內容請參考 [從 錯誤處理 到 魯棒性：瞭解 容錯能力、韌性 與 優雅降級](RobustnessOverview.md)。   

| Video 影片 | Description 說明 |
|:----|:----------|
| <a href="https://github.com/retamotome/SelfDirectedTraining/blob/main/OpenCourseware/SystemDesignPhilosophy/2026-07-30.md" target="_blank"><image src="https://github.com/retamotome/SelfDirectedTraining/raw/main/OpenCourseware/SystemDesignPhilosophy/img/2026-07-30.png" width="200"></a> | [碧海潮生曲的系統架構學 -- 從《射鵰英雄傳》看《易經》、五音、五行到狀態機](https://github.com/retamotome/SelfDirectedTraining/blob/main/OpenCourseware/SystemDesignPhilosophy/2026-07-30.md)<br>:bookmark:《碧海潮生曲》呈現一種典型且常見的系統陣亡模式：正回授共振崩潰。<br> ☑️ Chinese |

### Redundancy and Failover | 冗餘與故障切換  

Provide **high availability** and **service continuity** by ensuring critical components can automatically recover or switch to backup systems when failures occur.  
透過確保關鍵元件能在故障時自動復原或切換至備援系統，以提供 **高可用性** 與 **服務持續性**。  

* Deploy **hot standby / failover systems** for critical services  
  為關鍵服務部署 **熱備援 / 故障切換系統**  
* Use **replication mechanisms** (sync or async based on RPO requirements)  
  使用 **複製機制**（依據 RPO 要求選擇同步或非同步）  
* Ensure failover nodes have **independent power sources**  
  確保故障切換節點具備 **獨立電源來源**  


### Packaging Modules in Docker Images | 將模組封裝於 Docker 映像檔  

Most systems do not implement full redundancy due to cost and complexity. Instead, a **containerized architecture** is used, where each module runs as an independent Docker container.  
多數系統因成本與複雜度未實作完整冗餘，而是採用 **容器化架構**，讓每個模組以獨立的 Docker 容器執行。  

* Failures are **isolated per module**  
  故障會被 **隔離在單一模組**  
* Only the affected container needs to be **restarted**  
  僅需 **重新啟動受影響的容器**  

### Power Failure Handling | 電力故障處理

Please refer to the [Power Failure Handling](./Power-Failure-Handling.md) for details.    
詳細內容請參考 [電力故障處理](./Power-Failure-Handling.md)。

## Upgrade Strategy | 系統升級策略

### Overview | 概述  

Please refer to the [System Upgrade Strategy](Upgrade/UpgradeStrategyICS.md) for details.  
詳細內容請參考 [系統升級策略](Upgrade/UpgradeStrategyICS.md)。    

### A/B Update Mechanism | A/B 更新機制  

To ensure safe updates and prevent system corruption, the A/B Update strategy uses two identical volumes managed by an Update Manager.  
為了確保更新安全並避免系統損壞，A/B 更新機制使用由更新管理器控制的兩個相同但獨立的磁碟區。  

* If booting from volume B fails, the system automatically reverts to volume A, erases volume B, and restores it from volume A.  
  若從磁碟區 B 開機失敗，系統會自動回復至磁碟區 A，清除磁碟區 B，並由 A 還原。  
* If booting from volume B succeeds, volume A is erased and synchronized with the contents of volume B.  
  若從磁碟區 B 開機成功，磁碟區 A 會被清除並與 B 的內容同步。  

Please refer to the [Android Virtual A/B Overview](https://source.android.com/docs/core/ota/virtual_ab) for details.    
詳細內容請參考 [Android 虛擬 A/B 版本總覽](https://source.android.com/docs/core/ota/virtual_ab?hl=zh-tw)。

## Load Balancing Strategy | 負載平衡策略  

### CPU Affinity | CPU 親和性  

To prevent heavy processes from overwhelming shared CPU resources and starving other critical services, **CPU affinity should be carefully designed and enforced**.  
為了避免高負載行程壓垮共享 CPU 資源並使其他關鍵服務資源不足，必須 **謹慎設計並強制執行 CPU 親和性**。  

* Assign CPU cores explicitly to high-load or real-time processes to ensure predictable performance.  
  明確分配 CPU 核心給高負載或即時行程，以確保可預測的效能。  
* Isolate critical services from non-critical workloads to avoid resource contention.  
  將關鍵服務與非關鍵工作負載隔離，以避免資源競爭。  
* Avoid unrestricted process scheduling, which may lead to CPU saturation, increased latency, or system stalls.  
  避免不受限制的行程排程，因為這可能導致 CPU 飽和、延遲增加或系統停滯。  
* Consider NUMA awareness (if applicable) to further optimize performance on multi-socket systems.  
  在多插槽系統中，若適用，應考慮 NUMA 感知以進一步最佳化效能。  

Proper CPU affinity planning helps achieve **deterministic execution**, improved system stability, and better overall resource utilization.  
良好的 CPU 親和性規劃有助於達成 **確定性執行**、提升系統穩定性並改善整體資源利用率。  

### NIC Binding (Network Interface Bonding / Teaming) | 網路介面綁定  

NIC binding combines multiple network interfaces to improve both **bandwidth availability** and **fault tolerance**.  
網路介面綁定能結合多個網路介面，以提升 **頻寬可用性** 與 **故障容忍度**。  

* **Increased bandwidth**: Traffic can be distributed across multiple NICs, reducing bottlenecks.  
  **增加頻寬**：流量可分散至多個網路介面，降低瓶頸。  
* **High availability**: If a single network interface fails, traffic is automatically redirected to remaining interfaces.  
  **高可用性**：若某一網路介面故障，流量會自動導向其他介面。  
* **Improved reliability**: Reduces the risk of connection loss due to single point of failure.  
  **提升可靠性**：降低因單點故障導致連線中斷的風險。  

Depending on the system design, NIC binding can be configured in modes such as:  
依系統設計不同，網路介面綁定可設定為以下模式：  

* Active-backup (failover-focused)  
  主備模式（以故障切換為主）  
* Load balancing (throughput-focused)  
  負載平衡模式（以吞吐量為主）  
* LACP (Link Aggregation Control Protocol, IEEE 802.3ad) for dynamic link aggregation  
  LACP（鏈路聚合控制協定，IEEE 802.3ad）動態鏈路聚合  

This ensures **resilient and scalable network performance**, especially in high-throughput or mission-critical environments.  
這能確保 **具備彈性且可擴展的網路效能**，特別適用於高吞吐量或任務關鍵的環境。  


## Data Processing Strategy | 資料處理策略    
Please refer to the [Data Processing Strategy](./Data-Processing-Strategy.md) for details.  
詳細內容請參考 [資料處理策略](./Data-Processing-Strategy.md)。

## Security Consideration | 安全性考量   
Please refer to the [Security Consideration](./Security-Consideration.md) for details.    
詳細內容請參考 [安全性考量](./Security-Consideration.md)。

### Open Resources | 開放資源  

| Guidance 指南 | Description 說明 | 
|:-----|:-------|
| <a href="https://github.com/retamotome/SecurityGovernance" target="_blank"><image src="https://github.com/retamotome/SecurityGovernance/raw/main/img/cover01.png" width="200"></a> | [AUSPICIOUSNESS SECURITY LAB](https://github.com/retamotome/SecurityGovernance) <br>This lab provides comprehensive coverage of cybersecurity, system security, information security, functional safety, and their governance frameworks. It introduces risk analysis methodologies, risk assessment techniques, and security management strategies to help participants understand and address security and safety challenges in modern systems and organizations.<br>本實驗室涵蓋網路安全（Cybersecurity）、系統安全（System Security）、資訊安全（Information Security）、功能安全（Functional Safety）及其治理架構（Governance Frameworks）等領域，並介紹風險分析方法、風險評估技術與安全管理策略，協助學員瞭解並有效因應現代系統與組織所面臨的安全與風險挑戰。<br> ☑️ English ☑️ Chinese  |

---

# License｜授權條款

![BY NC SA](../../img/Cc-by-nc-sa.png)  
Practical System Design Considerations © 2018 by Jen Yuan Pan is licensed under the `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.  
系統設計實務考量 © 2018 作者 潘貞元（Reta Pan），依 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際版` 授權。  

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/AgileSoftwareProjectGuide/blob/main/LICENSE.md)》。您使用本作品，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。     

---

> [!note]  
> **AI Translation Notice | AI 翻譯說明**  
> The Chinese content of this document has been generated through AI-based translation and is presented using Traditional Chinese characters and terminology commonly used in Taiwan to ensure clarity, localization, and readability.  
> 本文之中文內容係由人工智慧（AI）翻譯產出，並採用正體中文及台灣常用語彙進行表述，以確保內容符合在地語言之使用與閱讀習慣。  
