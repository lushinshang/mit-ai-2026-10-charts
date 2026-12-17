---
title: "2026 AI 年度回顧：模型更強了，電力、資安與監管跟得上嗎？"
subtitle: "MIT Technology Review 年度 10 張圖表深度導讀（含繁中互動圖表與來源查證）"
date: "2026-12-18"
description: "拆解 MIT Technology Review 2026 年度 10 張圖表：從模型能力與漏洞速度，到算力支出、電網反彈與美國州級法案的真實數據查證。"
---

![伺服器機櫃、電路防護盾牌與高壓電塔構成的 2026 AI 算力與基礎設施對照](images/hero-mit-2026.webp)

> **還沒讀過原文？** *MIT Technology Review* 每年年底會用圖表回顧 AI 產業，今年這篇是〈[These 10 charts show what changed in AI in 2026](https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/)〉（12/17）。想先看逐段原文翻譯，可點此讀[完整繁體中文譯本](translation-zh.html)。本文將 10 張圖表全部重繪為繁中互動圖表，並分成四條主線來看。

---

## 三十秒版

2026 年，人類專家約需 17 小時才能完成的特定軟體任務，最新 AI 模型已有 50% 機率獨立完成；同一年，美國地方政府也對資料中心發出了 933 筆暫停令紀錄。

這一年同時發生了四件互相拉扯的事：

- **能力與數學跳級**：AI 能獨立接手的任務長度約每 4 個月翻一倍；高難度數學測驗在一年半內從 5% 來到 100%，但學界對可解釋性仍有保留。
- **漏洞數量翻倍、武器化加速**：2026 年前 11 個月，全球公開登錄的軟體漏洞（CVE）達到 **107,077 筆**（2025 年全年為 48,150 筆）；另據微軟報告，其觀測到的漏洞武器化中位時間已低於 24 小時。
- **算力燒錢卻還沒見回本**：算力基礎設施投資佔美國名目 GDP 比重翻倍至 **1.49%**，部分建置靠舉債與「左手投資、右手買自家晶片」的融資方式撐場，地方電網壓力同步浮現。
- **聯邦拉鋸、各州先出招**：62% 美國受訪者更擔心政府管得不夠，各州 2026 年截至 10 月初通過的 AI 措施與決議累積達 **280 件**，是 2023 年（27 件）的十倍以上。

![2026 年 AI 雙軌失衡全景：演算法與威脅加速，算力、能源與治理同步承壓](images/fig-overview-2026-zh.svg)

---

## 一、技術與威脅的自我加速

### 1. 美中模型能力差距縮短到 3–6 個月

**美國靠閉源前沿領先，中國靠可免費下載的開放權重模型快速逼近。**

![美、中、歐 AI 模型能力評分（ECI）演進趨勢（2024–2026）](images/fig-02-china-zh.svg)

在整合超過 50 項基準測試的 Epoch 能力指數（ECI）上，2024 年 9 月美國 o1-mini 為 135.3 分、中國 Qwen2.5-72B 為 127.3 分；到了 2026 年底，美國前沿模型達 175 分，中國開放權重模型最高來到 160.9 分（10 月 Kimi K3.1 Pro；12 月 DeepSeek V4.1 Flash 為 158.9 分），大致落在美國 2026 年 3–6 個月前的水準；歐盟 Mistral Large 4 則為 154.9 分。

> **🔎 查證邊界**：開放權重（open-weight）通常不含訓練資料與完整訓練程式碼。權重一旦公開，安全限制可以被低成本微調移除，且無法從遠端撤回；但這也讓企業與政府能在完全斷網的內網環境部署模型做弱點掃描，不必把敏感原始碼傳給外部 API。

### 2. 「Claude 寫了 80% 程式碼」還談不上 AI 自我改進

**以人類專家耗時計算，模型有一半機率能獨立完成的任務長度每 4 個月翻倍，但研發加速仍靠人類主導。**

![METR 模型任務時間視界（Time Horizon 1.1）指數成長趨勢](images/fig-03-metr-zh.svg)

METR 的 Time Horizon 1.1 快照顯示，2023 年後模型在軟體工程與研究任務的 50% 成功率時間視界約每 **128.7 天**（信賴區間 104–158 天）翻一倍，到 2026 年 4 月 Claude Mythos Preview 已達 1,044.8 分鐘（約 17.4 小時）。

> **🔎 查證邊界**：原文把 Anthropic 6 月「Claude 寫了公司 80% 程式碼」與 METR 11 月報告並列為「AI 佔研發加速約 80%」。回頭核對 [Anthropic 原文](https://www.anthropic.com/institute/recursive-self-improvement) 與 [METR 11 月 5 日評估](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)：寫了多少行程式碼，與誰在做研究決策是兩回事；METR 估計研發速度確實提高為 **1.9 倍**（區間 1.5–2.8 倍），但僅寫明「大部分來自人類使用 AI 工具輔助」，且 Anthropic 刪除了部分高資訊量證據。若把成功率門檻從 50% 拉高到 80%，時間視界會短很多。比較實際的工程麻煩是：AI 一天產出的程式碼，人類審查員看不完，審查容易變成蓋章。

**能力在漲，但誰來審查這些產出？** 這個問題在數學基準上更明顯。

### 3. 高難度數學測驗來到 100%，但千禧年難題爭議未解

**模型在專家級數學基準的 `pass@1` 準確率一年半從 5% 來到 100%，但暴力解法讓數學界感到不安。**

![AI 在頂尖專家級數學難題上的 pass@1 準確率飆升（2025–2026）](images/fig-04-math-zh.svg)

上圖最頂端的 GPT 6.1 Sol (max) 動用了最大推論算力，且題目存在訓練資料重疊或題數限制的可能，不能與早期 o4-mini 直接劃上等號。

> **🔎 查證邊界**：原文提到 OpenAI 9 月宣稱解出千禧年大獎難題之一的納維-斯托克斯方程（Navier-Stokes），以及有研究人員 11 月宣稱用 Claude 證明黎曼猜想。核對 [OpenAI 公告](https://openai.com/index/navier-stokes-solution/) 與數學家[陶哲軒 10 月分析](https://terrytao.wordpress.com/2026/10/04/on-classical-solutions-and-singularity-formation-in-incompressible-fluids/)，OpenAI 提交的證明附帶**「平滑外力（smooth forcing）」**假設，與無外力情形不同，且兩項宣稱截至年底皆尚未獲 Clay 數學研究所正式認可。陶哲軒亦在 [Mathstodon](https://mathstodon.xyz/@tao/117207849921390904) 提醒，缺乏人類可理解性的解答若成為常態，可能動搖數學界累積直覺的根基。

### 4. 公開漏洞數一年翻倍破 10.7 萬，武器化縮到 24 小時內

**漏洞從被發現到被拿來武器化的時間窗口，已經比多數組織的修補週期還短。**

![全球公開登錄 CVE 軟體安全漏洞數量激增（2018–2026）](images/fig-05-cve-zh.svg)

2025 年全年公開登錄的 CVE 為 48,150 筆，2026 年截至 11 月來到 **107,077 筆**（可點上圖「2026 年逐月明細」查看 11 月單月即達 17,241 筆）。同期，美國 CIA、FBI、農業部（USDA）以及澳洲、加拿大、英國的關鍵民生與政府系統均傳出遭駭客滲透或被迫暫時下線服務。

> **🔎 查證邊界**：CVE 總數增加，很大一部分來自授權發號機構（CNA）擴編（例如 Linux kernel 自 2024 年起大量自行登錄 CVE），加上防守方用 AI 做模糊測試與 AI 基礎設施本身的新漏洞；美、澳、加、英事件在公開報導中也多寫「疑似（allegedly / suspected）」使用 AI 工具，最終歸因尚未全部定論。[《2026 Microsoft Digital Defense Report》](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2026-Microsoft-Digital-Defense-Report.pdf) 指出，其觀測到的漏洞武器化中位時間已壓縮至 **24 小時以內**——而政府與舊系統的變更管理往往以月計算，英國甚至得靠把服務下線來換取安全。

---

## 二、算力軍備競賽與供應鏈震盪

### 5. 算力帳單一年變成 3 到 5 倍，業者尋找新做法

**買晶片與爬公開網頁的老路越來越貴，產業開始把錢投向資料效率與推論算力。**

![Anthropic 與 OpenAI 算力支出成長對比（2022–2026）](images/fig-01-scaling-zh.svg)

Anthropic 的季度運算支出從 2025 Q3 的 81.9 億美元升至 2026 Q3 的 394.5 億美元，約為去年同期的 **4.8 倍**；OpenAI 年度支出則從 2025 年的 163 億美元來到 2026 年預測的 500 億美元，約為前一年的 **3.1 倍**（兩家分別採季度與年度口徑，僅供趨勢參考）。

> **🔎 查證邊界**：業界雖預估高品質公開文本將在數年內見底，但設備汰換速度快、建設又需要大量舉債融資，都是影響投資回收的因素。[Stanford AI100《2026 Scaling Era》](https://ai100.stanford.edu/reports/2026-report/deep-dives/deep-dive-two-scaling-era) 與 [OECD 2026 展望](https://www.oecd.org/en/publications/oecd-digital-economy-and-society-outlook-2026_022ed474-en/full-report/powering-ai-progress-the-future-of-compute_b4007d1b.html) 均認為，下一階段會把重心放在演算法效率、小模型與推論時思考（test-time compute），而不是只靠擴大預訓練集群。

### 6. 一家公司出事，整個 AI 板塊跟著晃

**10 月市值曾觸及 5.8 兆美元的 Nvidia，在 11–12 月間股價從高點重挫逾四成。**

![2026 年 11 月至 12 月 Nvidia 股價劇烈震盪走勢](images/fig-06-nvidia-zh.svg)

10 月底起，《紐約時報》等媒體報導執行長黃仁勳與一名疑似具中國情報背景人士的私人往來；11 月他宣布辭職導致股價大跌，不到兩週後董事會在川普總統敦促下[恢復其職務](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-Reinstates-Jensen-Huang-as-President-CEO-and-Board-Director/)並帶動反彈。隨後公司面臨 SEC 與司法部對會計與晶片走私指控的調查，股價從 11 月 3 日收盤高點 **206.69 美元**滑落至 12 月 15 日的 **119.22 美元**（區間跌幅約 42.3%）。

> **🔎 查證邊界**：這波重挫的導火線是公司治理與司法調查風險，晶片製造供應鏈本身並沒有斷（製造集中風險另與先進製程及 CoWoS 封裝產能相關）；但它確實顯示，核心龍頭的治理風險足以讓整個 AI 板塊劇烈擺盪。

---

## 三、電網喊停，錢還沒回來

### 7. 算力基礎設施佔美國 GDP 比重翻倍，但回本仍在拉鋸

**運算基礎設施佔美國名目 GDP 比重在 2026 Q1 來到 1.49%，但總體經濟尚未看到對等回報。**

![AI 熱潮使算力基礎設施佔美國名目 GDP 比重翻倍](images/fig-07-economy-zh.svg)

2015 年至 2023 年間，這項比重長期維持在 0.55%–0.72%，到了 2026 Q1 翻倍來到 **1.49%**，光是 AI 相關算力硬體就佔約 **0.56%**。

> **🔎 查證邊界**：資料中心採購的硬體有相當比例屬進口設備，在 GDP 計算中會被扣除，實際淨貢獻小於 1.49%，且部分建置仰賴舉債與循環交易（circular deals）。不過資本市場（如 Anthropic 11 月以約 1.5 兆美元估值完成史上最大 IPO）與樂觀派也指出，基礎技術的生產力回收往往有數年的「J 曲線」延遲，現在斷言整體永遠無法回本仍言之過早。

### 8. 地方電網吃緊，美國資料中心「暫停令」來到 933 筆

**當社區擔心電價上漲與用水消耗，地方政府開始用暫停受理或審查開發申請來煞車。**

![美國地方政府對資料中心與各類科技設施頒布暫停令（Moratorium）數量激增](images/fig-08-datacenters-zh.svg)

原圖追蹤資料集顯示，資料中心暫停令在 2022 至 2024 年每年僅個位數（2、4、8 筆），2025 年升至 63 筆，2026 年單年紀錄來到 **933 筆**（可點上圖切換對比加密挖礦 127 筆與儲能 112 筆）。

> **⚠️ 原文勘誤與背景**：地方暫停令涵蓋範圍從短期凍批審查到分區禁建不等，同時也有不少州與地方政府祭出稅收優惠搶資料中心，各州態度並不一致。另外，原文寫 IEA 預測全球資料中心用電「從 2020 到 2030 年翻倍」，但核對 IEA《[*Key Questions on Energy and AI*](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary)》執行摘要，翻倍的基準年其實是 **2025 年（485 TWh）至 2030 年（約 950 TWh）**，且屬情境推估。

---

## 四、公眾焦慮與美國州級監管落地

### 9. 跨黨派多數美國人更擔心「政府管得不夠」

**在「更擔心政府管太多還是管不夠」的選擇題中，兩黨都有過半受訪者更擔心監管不足。**

![皮尤研究中心民調——美國兩黨多數民眾皆擔憂 AI 監管不足（2024 vs 2026）](images/fig-09-worried-zh.svg)

皮尤研究中心（Pew Research Center）於 2026 年 12 月 9 日發布（實地訪問為 10 月 12–18 日）的[調查](https://www.pewresearch.org/internet/2026/12/09/americans-views-of-ai-turned-more-negative-in-2026/)顯示，72% 美國成年人認為 AI 發展太快；全體受訪者更擔心「管不夠」的比例從 2024 年的 58% 升至 **2026 年的 62%**（民主黨傾向由 64% 升至 73%，共和黨傾向則從 55% 略降至仍過半的 52%）。

> **⚠️ 原文勘誤**：比對 Pew 原報告、原文內文與原文嵌入的 Flourish 圖表（`31265163`）後，原互動圖表的圖例疑似把 `Go too far`（管太多）與 `Not go far enough`（管不夠）對調，將 62% 誤標為擔心管太多。上圖依 Pew 原報告標示。

### 10. 聯邦與州法拉鋸中，州級 AI 措施三年增逾十倍

**各州議會通過的 AI 措施與決議來到 280 件，加州司法部更表態支持算力上限法案。**

![美國各州歷年通過的 AI 監管措施數量（2023–2026）](images/fig-10-regulate-zh.svg)

美國州議會全國會議（NCSL）統計顯示，各州通過的 AI 措施與決議從 2023 年的 27 件增至 2026 年截至 10 月初的 **280 件**。12 月加州檢察長表態支持仍在審議中的 [SB 27](https://statescoop.com/california-lawmakers-propose-sweeping-new-safeguards-for-advanced-ai-systems/)（限制遞迴自我改進並設前沿訓練算力上限）與 [AB 1 / ASSURE Act](https://oag.ca.gov/node/633977)（派駐州評估員並可暫停模型訓練或發布）。

> **🔎 查證邊界**：NCSL 的 280 件包含不具約束力的決議案，不等於通過了 280 條強制法律，而加州 `SB 27` 與 `AB 1` 亦仍在提案階段。同時，聯邦層級也存在試圖透過行政命令或立法排除各州自訂 AI 法規（federal preemption）的拉鋸力量。在技術上，單靠訓練算力門檻能否管住依靠演算法效率與推論時間成長的新模型，以及駐點審計員如何不成為新的情資洩漏破口，目前都還沒有定論。

---

## 各方機構與學者的公開看法

- **Stanford AI100（2026《Scaling Era》）與 OECD（2026 展望）**：認為純靠擴張訓練算力的邊際報酬遞減正推動產業轉向資料效率與推論計算，這是路線演化，AI 並沒有撞牆（[stanford.edu](https://ai100.stanford.edu/reports/2026-report/deep-dives/deep-dive-two-scaling-era) / [oecd.org](https://www.oecd.org/en/publications/oecd-digital-economy-and-society-outlook-2026_022ed474-en/full-report/powering-ai-progress-the-future-of-compute_b4007d1b.html)）。
- **歐洲央行（ECB）2026 金融穩定報告**：已把公開漏洞數量，以及高資安能力模型釋出後的數量尖峰，列為金融穩定的觀察指標（[ecb.europa.eu](https://www.ecb.europa.eu/press/financial-stability-publications/fsr/special/html/ecb.fsrart202611_02~8cca80a3c3.ga.html)）。
- **Google Cloud 威脅情報團隊**：提醒區分「AI 找洞」與「AI 基礎設施本身的新漏洞」，強調 CVE 數量上升不能直接等同每個漏洞都已被利用（[cloud.google.com](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era)）。
- **陶哲軒（Terence Tao，數學家）**：肯定形式化證明工具（如 Lean）的價值，但也對缺乏人類可理解性的解答提出文化面警訊（[terrytao.wordpress.com](https://terrytao.wordpress.com/2026/10/04/on-classical-solutions-and-singularity-formation-in-incompressible-fluids/)）。
- **Rumman Chowdhury（Humane Intelligence 創辦人，於《The Atlantic》報導中受訪）**：將州級立法浪潮視為聯邦監管缺位下，地方政府不得不啟動的補洞機制（[theatlantic.com](https://www.theatlantic.com/technology/2026/12/ai-doomer-warnings-lawsuit/689805/)）。

---

## 名詞對照（附錄）

- **Scaling（規模擴展）**：靠加大參數量、訓練資料與算力換取模型能力提升的經驗規律。
- **ECI（Epoch Capabilities Index）**：Epoch AI 整合逾 50 項基準測試的綜合能力分數，用來追蹤模型隨時間演進的相對水準。
- **Time Horizon（任務時間視界）**：METR 定義的指標，衡量模型以 50% 成功率完成任務時，相當於人類專家多少分鐘／小時的工作量。
- **CVE（Common Vulnerabilities and Exposures）**：公開軟體安全漏洞的統一編號；登錄數增加只代表已知漏洞變多，不等於已遭攻擊數。
- **Circular Deals（循環交易）**：晶片或雲端巨頭注資 AI 公司，後者再拿資金回頭採購投資方算力的融資結構，容易墊高帳面需求。

---

> **製作說明**：本導讀圖表取自原文嵌入的原始資料檔並重繪為繁體中文互動圖表；原文 27 個引用連結與關鍵報告皆回頭查核原始出處，標註 IEA 基準年、METR 歸因與 Pew 圖例三處落差。同步提供[完整繁體中文譯本](translation-zh.html)。

---

## 來源清單

- **原文與譯本**
  - MIT Technology Review：[These 10 charts show what changed in AI in 2026](https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/)（2026-12-17）
  - 本導讀附屬譯本：[完整繁體中文譯本（非官方）](translation-zh.html)
- **能力、算力與數學**
  - Epoch AI：[Epoch Capabilities Index (ECI)](https://epoch.ai/eci?view=graph&tab=release-date)
  - Stanford AI100：[2026 Scaling Era](https://ai100.stanford.edu/reports/2026-report/deep-dives/deep-dive-two-scaling-era)
  - OECD：[Digital Economy and Society Outlook 2026](https://www.oecd.org/en/publications/oecd-digital-economy-and-society-outlook-2026_022ed474-en/full-report/powering-ai-progress-the-future-of-compute_b4007d1b.html)
  - Anthropic：[When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement)
  - METR：[Time Horizon 1.1](https://metr.org/blog/2026-01-29-time-horizon-1-1/)｜[Anthropic 研發加速評估](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)
  - OpenAI：[Navier-Stokes Solution](https://openai.com/index/navier-stokes-solution/)｜陶哲軒：[Mathstodon](https://mathstodon.xyz/@tao/117207849921390904)／[部落格](https://terrytao.wordpress.com/2026/10/04/on-classical-solutions-and-singularity-formation-in-incompressible-fluids/)
- **資安與供應鏈**
  - Our World in Data：[Published Vulnerabilities (CVE List)](https://ourworldindata.org/grapher/vulnerabilities-published-cve-list)
  - Google Cloud：[Vulnerability Discovery and Exploitation Trends in the AI Era](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era)
  - Microsoft：[2026 Microsoft Digital Defense Report (PDF)](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2026-Microsoft-Digital-Defense-Report.pdf)
  - 歐洲央行（ECB）：[2026 金融穩定分析](https://www.ecb.europa.eu/press/financial-stability-publications/fsr/special/html/ecb.fsrart202611_02~8cca80a3c3.ga.html)
  - Nvidia：[董事會復職公告](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-Reinstates-Jensen-Huang-as-President-CEO-and-Board-Director/)｜《華盛頓郵報》：[復職與市場反應報導](https://www.washingtonpost.com/business/2026/11/23/nvidia-jensen-huang/cdfaa54c-e747-11f1-8db0-6f1e3c389e7c_story.html)
- **能源、民意與立法**
  - IEA：[Key Questions on Energy and AI](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary)
  - Pew Research Center：[Americans’ views of AI turned more negative in 2026](https://www.pewresearch.org/internet/2026/12/09/americans-views-of-ai-turned-more-negative-in-2026/)
  - NCSL：[As Congress Deliberates, States Lead the Way on AI Regulation](https://www.ncsl.org/news/details/as-congress-deliberates-states-lead-the-way-on-ai-regulation)
  - 加州司法部：[支持 AB 1（ASSURE Act）與 SB 27 聲明](https://oag.ca.gov/node/633977)｜StateScoop：[加州新法案報導](https://statescoop.com/california-lawmakers-propose-sweeping-new-safeguards-for-advanced-ai-systems/)｜The Atlantic：[AI 監管與訴訟報導](https://www.theatlantic.com/technology/2026/12/ai-doomer-warnings-lawsuit/689805/)
