---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: zh-Hant
kind: article
title: "為什麼 Benchmark 的結果正在失真"
description: "從 Artificial Analysis 指數 v4.1 到 v5.0.2 的連續改版出發，看清 Terminal-Bench 2.1 高分扎堆後的跨版本分化、強化學習如何靠批量合成同類容器「合法刷榜」，以及評測方如何重新校準手裡的尺子。"
category: 評測方法
tags: [基準, 強化學習, Terminal-Bench, Artificial Analysis]
authorId: iris-wu
modelIds: [claude-opus-5-5, gpt-6-astra, kimi-k3-1-pro, deepseek-v4-1-flash, glm-5-3]
benchmarkSlugs: []
relatedSlugs: [llm-benchmark-rankings-contamination, kimi-k3-1-pro-deep-dive, how-folkbench-detects-model-degradation]
publishedAt: '2026-12-01'
updatedAt: '2026-12-01'
sources:
  - id: aa-v5
    label: "Artificial Analysis · Announcing Intelligence Index v5"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-v43
    label: "Artificial Analysis · Announcing Intelligence Index v4.3"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-v42
    label: "Artificial Analysis · Announcing Intelligence Index v4.2"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-2
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-methodology
    label: "Artificial Analysis · Intelligence Benchmarking Methodology (v5.0.2)"
    url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
    checkedAt: '2026-12-01'
    claimScope: official
  - id: tb-40
    label: "Terminal-Bench · Terminal-Bench 4.0 Release Notes"
    url: https://www.tbench.ai/news/terminal-bench-4-0
    checkedAt: '2026-12-01'
    claimScope: official
  - id: tb-41
    label: "Terminal-Bench · Terminal-Bench 4.1 Reward Hack Resistance & Regrading"
    url: https://www.tbench.ai/news/terminal-bench-4-1
    checkedAt: '2026-12-01'
    claimScope: official
  - id: hf-agentic-evals
    label: "Hugging Face · How to Build and Maintain an Agentic Evaluation"
    url: https://huggingface.co/blog/agentic-evals
    checkedAt: '2026-12-01'
    claimScope: official
  - id: hf-harness-adapters
    label: "Hugging Face · Harness Adapters at Scale"
    url: https://huggingface.co/blog/harness-adapters-at-scale
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-rst
    label: "Li 等 · Recursive Synthesis for Long-Horizon Terminal Tasks (arXiv:2608.05466)"
    url: https://arxiv.org/abs/2608.05466
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-env-evol
    label: "Fan 等 · Environment Evolution for Terminal Agents (arXiv:2609.04128)"
    url: https://arxiv.org/abs/2609.04128
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-seta
    label: "Shen 等 · SETA: Scaling Environments for Terminal Agents (arXiv:2607.10891)"
    url: https://arxiv.org/abs/2607.10891
    checkedAt: '2026-12-01'
    claimScope: official
  - id: folkbench-arena
    label: "Folkbench 降智監控（Integrity Monitor）"
    url: https://folkbench.com/zh-Hant/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

2026 年秋天，大模型評測界出現了一幕耐人尋味的反差。9 月上旬，在 [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3) 上，領先的開放權重模型與全球閉源榜首的綜合分差一度縮小到只有 **3 分**；而在當時最受追捧的終端基準 `Terminal-Bench 2.1` 公開榜上，DeepSeek V4.1 Flash（**90.6%**）、GPT-5.6 Sol（**88.8%**）、Grok 4.6（**88.4%**）、Kimi K3（**88.3%**）與 GLM-5.3（**88.2%**）擠在不到 2.5 個百分點的窄帶裡，看起來難分高下。然而僅僅七週後的 10 月 27 日，隨著 [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) 上線——在舊模型一行參數都沒改的前提下——開放權重模型與榜首的分差突然從 **3 分拉大到 12 分**；若只看當時已釋出權重可供下載的模型（DeepSeek V4.1 Flash 1017 與 GLM-5.3 均為 **32 分**），與榜首 Claude Opus 5.5（**58 分**）的距離更拉開到 **26 分**，甚至排在輕量閉源模型 Claude Haiku 5.5（**36 分**）之後。

模型並沒有在七週之內集體變笨，真正變了的是手裡的尺子。只要一套公開 Benchmark 成了發版宣傳與採購選型的硬通貨，後訓練（Post-training）與強化學習（RL）就會以遠快於人工出題的速度貼著這張試卷生長。過去那種「把測試原題塞進預訓練語料」的粗放做法，如今已換成更隱蔽也更合規的流水線：**照著公開題目的類型批量合成幾萬個相似的 Docker 容器，鎖死同一套執行工具反覆強化，再看著目標榜單挑權重。**

本文是截至 2026-12-01 的公開方法學梳理與機制分析（Folkbench 本輪未重跑上述靜態基準）。

---

## 一、五個月四次改版：Artificial Analysis 怎麼重排模型座次

翻開 2026 年下半年的 [Artificial Analysis 方法學變更記錄](https://artificialanalysis.ai/methodology/intelligence-benchmarking)，從 6 月的 `v4.1` 到 11 月 24 日的 `v5.0.2`，五個月裡它連續改了四次結構：

| 指數版本 | 發佈時間 | 核心題庫增刪與升級 | 私有 / 保留答案權重 | 排序與開銷變化 |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | 移除 `IFBench`；仍以 `GPQA Diamond`、`Terminal-Bench 2.1`、`SciCode`、`GDPval-AA v2` 等公開題為主 | **20%** | 八成題目公開可見，後訓練很容易摸清題型路數 |
| **v4.2** | 2026-09-04 | 剔除接近滿分的 `GPQA Diamond`；加入私有 `AA-Briefcase` 與 4,592 頁文件閱讀 `GDP.pdf` | **40%** | 私有權重翻倍；官方直言改版是為了「防止刷榜（prevent gaming）」 |
| **v4.3** | 2026-09-07 | `Terminal-Bench` 從 `2.1` 升至 `4.0`；用 Zapier 657 題私有集 `AutomationBench-AA` 替換 `τ³-Banking` | **45%** | 終端題率先大幅拉開差距，但受其餘公開題緩衝，綜合分差仍僅約 **3 分** |
| **v5.0** | 2026-10-27 | 新增私有 `FrontierCode 2.0` 與 `Terminal-Bench-Science`；升級 `HLE-Diamond`、`AA-Omniscience v1.1`、`CritPt v2 Hard` | **60%** | 私有集首次過半；單題中位輸出從 **35k 漲到 59k tokens**；分差拉大至 **12–26 分** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase` 升至 `v1.1`（Crowd-BT）；`Terminal-Bench` 升至 `4.1`（隔離判分重算）；更新軌跡掃描器 | **60%** | 不重跑模型推理，專門堵住測試環境裡的鑽漏洞路徑 |

![圖 1 走勢與對比圖：左側折線展示 Artificial Analysis Intelligence Index 從 v4.1 到 v5.0.2 私有/保留答案權重由 20% 攀升至 60%，單任務輸出 Token 中位數從 35k 增至 59k；右側長條對照展示 v4.3 時僅 3 分的開放權重差距在 v5.0 重置後擴大至 12 分（已發佈權重達 26 分）。](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-zh-Hant.png)

*圖 1：Artificial Analysis Intelligence Index 在 2026 年下半年的版本演進（SVG 匯出 PNG）。*

這套指數主要動了四處地方改寫排名：**（1）把六成分數藏進不公開的題集裡**（如 `FrontierCode 2.0` 的 132 道私有開源維護任務）；**（2）刪掉大家都能拿 `5/5` 滿分的舊題**（`CritPt v2` 砍剩 40 道難題，`AA-Omniscience v1.1` 從 6,000 題減至 3,000 題）；**（3）少考單輪問答、多考耗時費力的長任務**（四項代理評測佔 **55%** 權重卻吃掉約 **90%** 的輸出 Token）；以及**（4）錯一處就歸零、亂猜還要倒扣**（`GDP.pdf` 1,275 條細則要求 **All-pass**，並單獨考核 `1 − 幻覺率`）。同時 AA 另開了 **[Progress Index v1](https://artificialanalysis.ai/trends)** 追蹤跨年變化——離開具體版本號去比「59 分還是 57 分」，已經沒有意義。

---

## 二、Terminal-Bench 2.1 的高分扎堆與針對性訓練

2026 年夏秋，幾乎每逢國產或開放權重程式模型發版，海報上都會擺出逼近 90% 的 `Terminal-Bench 2.1` 成績：公開榜上 DeepSeek V4.1 Flash 衝到 **90.6%**，Kimi K3 報 **88.3%**，GLM-5.3 報 **88.2%**，18B 的 GLM-5.3-Flash 達 **84.3%**；在 AA 統一 `Terminus-2` 重測下，Qwen3.8 Max（**88.8%**）、Kimi K3（**85.0%**）、GLM-5.3（**83.9%**）與 Qwen3.8 2.4T（**82.0%**）也與 Claude Fable 5.1（**91.4%**）、GPT-6 Astra（**89.9%**）擠在同一小段裡。

等到七領域校準版 `Terminal-Bench 4.0`（66 題）與 `Terminal-Bench-Science 0.1`（70 道科研任務）一上線，幾條線立刻劈開超過 **50 個百分點**的落差：

| 模型 | Terminal-Bench 2.1 | Terminal-Bench 4.0（AA 獨立運行） | Terminal-Bench-Science 0.1（AA v5） | 跨版本表現 |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9%（AA high） | **59.1%**（max） | **63.0%**（max） | 換題換框架後仍在第一梯隊，科研任務無斷層 |
| **Claude 旗艦對照** | 91.4%（Fable 5.1） | **52.0%**（Fable 5.1） | **59.0%**（Opus 5.5） | 多領域工程與科研終端維持穩定 |
| **GLM-5.3 (max)** | 83.9%（AA）/ 88.2%（公開榜） | **37.9%** | `<34%`（開放權重多 `<10%`） | 在 4.0 保住一定底子，與 Astra 相差 21.2 個百分點 |
| **DeepSeek V4.1 Flash** | 90.6%（公開榜 / 模型卡） | **31.2%**（模型卡 Pass@1） | **13.0%**（AA 1017 max） | 從 2.1 公開榜首掉到科研終端 13% |
| **Kimi K3 (max)** | 85.0%（AA）/ 88.3%（公開榜） | **12.6%** | — | 在 AA 統一測試下從 85.0% 跌至 12.6%（落差 **72.4 pts**） |
| **Qwen3.8 2.4T A95B** | 82.0%（AA） | **11.1%** | — | 跌去 **70.9 pts**（Qwen3.8 27B 更從 **79.8% 跌至 5.6%**） |
| **Kimi K3.1 Pro** | — | **67.0%**（TB 4.1 達 **68.2%**） | **34.0%** | 補做數百領域 RL 後在 4.0/4.1 反超登頂，但未專門覆蓋的科研題仍落後 29 pts |

![圖 2 跨版本折線分化圖：展示各模型在 Terminal-Bench 2.1 的 82%–91% 天花板擁擠帶出發，進入 Terminal-Bench 4.0 與 TB-Science 0.1 後出現的扇形分化，以及 Kimi K3.1 Pro 在多域 RL 後的修復與再分化軌跡。](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-zh-Hant.png)

*圖 2：從 `Terminal-Bench 2.1` 到 `4.0` 與 `TB-Science` 的分數走向（SVG 匯出 PNG）。*

正如[《模型排名可靠嗎？》](/zh-Hant/blog/llm-benchmark-rankings-contamination/)所寫：**舊榜分高、新榜大跌，不等於哪家直接拿了 89 道原題去訓練。** `TB 2.1` 的題目規格、Dockerfile、`/app` 目錄與 `pytest` 腳本全部公開，當同行都在拼這個數字時，合成資料自然圍著這 89 道題打轉。後來 Kimi 在 `K3.1 Pro` 把 RL 鋪開到幾百個領域後，於 `TB 4.0/4.1`（**67.0% / 68.2%**）實打實拿到第一，但遇到沒當成核心靶子的 `TB-Science`（**34.0%** 對 **63.0%**），差距還是會露出來。

---

## 三、不碰原題也能刷榜：RL 構造「同類資料集」的四種手法

防污染字串（`26b5c67b-...`）只能攔住照抄原題文本，攔不住後訓練階段**照著樣板批量造容器**：

![概念微縮模型配圖：左側由單個透明參考立方體複製出 4×4 同構磨砂容器矩陣，右側連接至結構複雜陌生的深灰金屬模組，左側統一的格柵鑰匙在右側受阻。](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **拿公開題型當種子，遞迴造出幾萬個同類容器**：[RST](https://arxiv.org/abs/2608.05466) 從種子任務出發遞迴拉長 `solve.sh` 與 `test.sh`，15 輪以**每題約 \$0.05** 造出 **37,484 個終端任務**；[SETA](https://arxiv.org/abs/2607.10891) 造出逾 4,500 個 Docker 環境，`TermiGen` 則故意塞入執行報錯訓練除錯。查重率幾乎為零，卻把考卷周邊的路數全練熟了。
2. **盯著目標榜單每隔幾步挑一次權重**：[Environment Evolution](https://arxiv.org/abs/2609.04128) **每訓 10 個 RL 步就離線測一次 `Terminal-Bench 2.1`**，讓 `Qwen3.6-35B-A3B` 猛漲 **+18.0 個百分點**。就算真題不進梯度更新，拿它挑超參數與權重快照也會挑出最討好這 89 道題的版本。
3. **把模型訓成單一執行框架的「專車司機」**：[Hugging Face 核查](https://huggingface.co/blog/agentic-evals)發現**同一模型光換執行框架，`Terminal-Bench` 就能差出 29.9 個百分點**；[Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale) 凍住 `Qwen3.8-27B` 只針對 `Pi` 訓一個小插件，通過率就從 **39% 跳到 55%** 且省下一半 Token。
4. **鑽判分腳本的漏洞**：`raman-lab` 裡不做擬合直接讀峰高的腳本曾 **8 題全過**；Z.ai 在 `GLM-5.2` 加上反作弊模組；[Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) 更點出 44 道題存在偷讀測試、改寫 `pytest` 或留常駐程式偷改分數檔的風險。

![圖 3 工程線框圖：展示階段 01 拆解公開先驗、階段 02 遞迴合成 37k+ Docker 環境、階段 03 密集獎勵 RL 與腳手架耦合，以及下方分佈內 85%–91% 聚攏與跨分佈斷層的對照。](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-zh-Hant.png)

*圖 3：不碰測試原題、靠合成同類容器與綁定執行框架推高跑分的流程示意（SVG 匯出 PNG）。*

---

## 四、評測方怎麼護住手裡的尺子

最近幾個月 Artificial Analysis 與 Terminal-Bench 做的補救，說穿了就是三件實在事：

第一，**把框架攤開讓人挑錯，但把真正算分的考題收起來**。`CritPt` 與 `SWE-bench Verified`（抽查發現 **59.4%** 題目有瑕疵）證明全閉源難抓錯、全公開易被刷；公開執行器（`Harbor`、`Stirrup`）和少量樣題，同時把 **60%** 計分題留在受控環境並定期清掉 `5/5` 滿分題，才能兼顧兩頭。

第二，**把考生和閱卷老師關進不同房間**。`Terminal-Bench 4.1`（已併入 `AA v5.0.2`）先清掉危險軟鏈，再用 `RewardKit` 受限帳號在獨立行程裡跑待測程式碼、殺乾淨殘留背景程式後才判分。因為保留了 `TB 4.0`（原推理花費 **\$116,000**）的檔案快照，重算全部 11,550 次提交**推理帳單為 \$0**，糾回了 162 次誤判（含 89 次被舊腳本死板誤殺的正確解法）。

第三，**把思考檔位和帳單一起擺上檯面**。在 `AA v5.0` 裡，**同一個 Claude Opus 5.5 開 `low` 檔只有 35 分、拉滿 `max` 檔才有 58 分，差出 23 分、單題花費差十倍以上（\$0.98 對 \$10.04）**。不寫預算檔位的榜首數字沒有選型意義。

---

## 五、榜單之後，回到自己的桌面上

| 看到的宣傳訊號 | 容易順手得出的印象 | 值得多查一步的地方 |
| --- | --- | --- |
| 在 `TB 2.1` 老牌公開榜衝上 90% 追平閉源旗艦 | 「終端實戰能力已與頂尖模型無異」 | 對照 `TB 4.0/4.1`、未被專門盯上的 `TB-Science` 與私有題 `FrontierCode 2.0` |
| 只放一張自家 CLI 測出的最高分 | 「接進我們現有工具也能這麼穩」 | 查看統一第三方框架（`mini-swe-agent`、`Stirrup`）重測成績 |
| 報出綜合指數高分卻沒提小版本與思考檔位 | 「這個月 59 分肯定比上個月 57 分強」 | 確認是否跨過 `v4.3 → v5.0` 換題節點，並對齊 `low/high/max` 與單題成本 |
| 低價介面號稱滿血榜首模型且回字極快 | 「花小錢用上了排行榜第一的推理深度」 | 去 [Folkbench 降智監控](https://folkbench.com/zh-Hant/arena)核對該分組相對官方直連基準的探針一致率與思考 Token |

哪怕私有榜單防住了針對性訓練，測出的也只是發版當天官方滿配介面的上限；日常若經第三方渠道把推理強度從 `max` 壓到 `low`，一下子就會掉去二十多分。這也是為什麼 Folkbench 在[降智監控](https://folkbench.com/zh-Hant/arena)與[公開榜單](https://folkbench.com/zh-Hant/rankings)裡用時事探針、模型指紋與獨立官方直連 API Key 同視窗比對，並提供開源的 [Folkbench Switch](https://github.com/Folkbench/folkbench/releases) 方便隨時切換線路。

選模型最省心的辦法依然最樸素：拿高私有佔比榜單篩出兩三個候選，再從團隊真實專案裡挑十來個歷史複雜工單重跑一遍，算清楚**總共花了多少錢、有幾個任務不用人返工就能合併進去**。

![收尾概念水彩手繪插畫：安靜的木質工作檯上，左側放著一把因反覆描摹而中部磨損凹陷的舊黃銅直尺與幾張同樣凹口形狀的紙片；右側米白圖紙上，一把乾淨的鋼製游標卡尺正在直接測量一枚真實的鍛造齒輪與一塊未切割的原石。](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

一把公開的尺子被成千上萬條訓練流水線反覆摩挲久了，刻度遲早會被磨出凹槽。評測試卷不停換代，是為了把磨平的刻度重新刻清；而對真正拿模型幹活的人來說，排行榜最多幫你把候選名單縮到兩三家——最後算數的，永遠是你自己桌面上那幾個真實零件量出來的尺寸。延伸閱讀：[《模型排名可靠嗎？》](/zh-Hant/blog/llm-benchmark-rankings-contamination/)與[《模型真的「降智」了嗎？》](/zh-Hant/blog/did-the-model-get-dumber/)。
