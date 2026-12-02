---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: ja
kind: article
title: "なぜベンチマーク結果は歪み始めているのか"
description: "Artificial Analysis 指数（v4.1〜v5.0.2）の連続改定から Terminal-Bench 2.1 後の急落まで、問題文に触れず似た Docker 環境を量産して順位を押し上げる強化学習の仕組みと、すり減った物差しの直し方を追う。"
category: 評価手法
tags: [ベンチマーク, 強化学習, terminal-bench, artificial-analysis]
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
    label: "Li et al. · Recursive Synthesis for Long-Horizon Terminal Tasks (arXiv:2608.05466)"
    url: https://arxiv.org/abs/2608.05466
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-env-evol
    label: "Fan et al. · Environment Evolution for Terminal Agents (arXiv:2609.04128)"
    url: https://arxiv.org/abs/2609.04128
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-seta
    label: "Shen et al. · SETA: Scaling Environments for Terminal Agents (arXiv:2607.10891)"
    url: https://arxiv.org/abs/2607.10891
    checkedAt: '2026-12-01'
    claimScope: official
  - id: folkbench-arena
    label: "Folkbench Integrity Monitor"
    url: https://folkbench.com/ja/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

2026年秋、AIモデルの評価で興味深い逆転が起きた。9月上旬の [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3) では、上位のオープンウェイトモデルとクローズド首位の差はわずか**3点**に縮まり、公開盤の `Terminal-Bench 2.1` でも DeepSeek V4.1 Flash（**90.6%**）、GPT-5.6 Sol（**88.8%**）、Grok 4.6（**88.4%**）、Kimi K3（**88.3%**）、GLM-5.3（**88.2%**）が2.5ポイント幅にひしめき合っていた。ところが7週間後の10月27日に [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) が出ると、既存モデルの重みは何も変わっていないのにオープン勢との差は**3点から12点へ広がり**、実際に重みが公開されていたモデル（DeepSeek V4.1 Flash 1017・GLM-5.3 ともに**32**）では Claude Opus 5.5（**58**）と**26点差**、軽量の Claude Haiku 5.5（**36**）よりも下になった。

モデルが7週間で急に賢さを失ったわけではない。変わったのは物差しの方だ。公開ベンチマークが発表や調達の看板になると、事後学習と強化学習（RL）は人間が新作問題を作るよりずっと速くその試験に寄っていく。**テスト問題そのものを事前学習に混ぜなくても、公開課題とよく似たDockerコンテナを何万個も作り、特定の実行ハーネスに合わせて調整し、目標ボードを見ながら重みを選べば順位は上がる。** 本稿は `2026-12-01` 時点の公開変更履歴とRL論文を整理したものである（Folkbench自身による当該静的ベンチマークの再実行は行っていない）。

---

## 1. 5か月で4回の作り直し：Artificial Analysis はどう順位を変えたか

6月の `v4.1` から11月24日の `v5.0.2` まで、Artificial Analysis は4回続けて構成を組み替えた。

| バージョン | 公開日 | 主な入れ替え | 非公開・秘匿比率 | 順位とトークン量への影響 |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | 公開課題が中心（`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`） | **20%** | 8割が公開されているため問題の型を真似しやすい |
| **v4.2** | 2026-09-04 | 満点近くになった `GPQA Diamond` を外し、非公開 `AA-Briefcase` と `GDP.pdf`（4,592頁）を追加 | **40%** | スコア対策を防ぐ目的で非公開比率を倍増 |
| **v4.3** | 2026-09-07 | `Terminal-Bench 2.1 → 4.0` へ更新。Zapier 657問の非公開 `AutomationBench-AA` を採用 | **45%** | `TB 4.0` で差が開くも総合差はまだ約**3点** |
| **v5.0** | 2026-10-27 | 非公開 `FrontierCode 2.0` と `Terminal-Bench-Science` を追加。`HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` へ更新 | **60%** | 初めて非公開が過半数に。出力中央値が **35k→59k tokens** に増え、差が **12〜26点**へ |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1`（Crowd-BT）、隔離採点化した `Terminal-Bench 4.1`、軌跡スキャナ更新 | **60%** | 再推論せずに採点環境の抜け道を封鎖 |

![図 1 2パネル図：傾向 A は非公開・解答秘匿比率が 20%（v4.1）から 60%（v5.0/v5.0.2）へ上昇し、1タスク当たり出力トークン中央値が 35k から 59k（+69%）へ増えた推移を示す。傾向 B は v4.3 の 3点差が v5.0 初版で 12〜26点差へ開いた対照を示す。](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-ja.png)

*図 1：2026年後半における Artificial Analysis Intelligence Index の推移（SVGからPNGへ書き出し）。*

順位を動かした変更は4つある。**(1) 配点の60%を非公開問題へ移したこと**（メンテナがマージしたいかで採点する非公開132問の `FrontierCode 2.0` など）、**(2) どのモデルも `5/5` で解ける問題を削ったこと**（`CritPt v2` を40問へ、`AA-Omniscience v1.1` を6,000問から3,000問へ削減）、**(3) 出力トークンの約90%を食う長いエージェント作業に55%を割いたこと**、そして**(4) 1つでも条件を落とせば0点にし、`1 − 幻覚率` を別枠で採点したこと**だ。これに伴い、年をまたぐ比較用に **[Progress Index v1](https://artificialanalysis.ai/trends)** が別途作られた。バージョン番号を伏せたまま指数スコアだけを比べることはもうできない。

---

## 2. Terminal-Bench 2.1 の90%渋滞と標的学習

公開89課題の `Terminal-Bench 2.1` では、中国系・オープンウェイトの主要モデルが一斉に90%前後に並んだ。公開盤では DeepSeek V4.1 Flash が **90.6%**、Kimi K3 が **88.3%**、GLM-5.3 が **88.2%**、18Bの GLM-5.3-Flash でも **84.3%** を記録し、AAの統一ハーネス（`Terminus-2`）でも Qwen3.8 Max（**88.8%**）、Kimi K3（**85.0%**）、GLM-5.3（**83.9%**）、Qwen3.8 2.4T（**82.0%**）が Claude Fable 5.1（**91.4%**）や GPT-6 Astra（**89.9%**）のすぐ隣に並んでいた。

ところが7領域66課題の `Terminal-Bench 4.0`（AAは `mini-swe-agent` で実行）と科学研究70課題の `Terminal-Bench-Science 0.1` に移ると、**50ポイント以上の開き**が生まれた。

| モデル | Terminal-Bench 2.1 | Terminal-Bench 4.0（AA統一実行） | Terminal-Bench-Science 0.1（AA v5） | バージョン間の動き |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9%（AA high） | **59.1%**（max） | **63.0%**（max） | 領域やハーネスが変わっても先頭集団を維持 |
| **Claude 旗艦群** | 91.4%（Fable 5.1） | **52.0%**（Fable 5.1） | **59.0%**（Opus 5.5） | 開発・科学ともに大崩れしない |
| **GLM-5.3 (max)** | 83.9%（AA）/ 88.2%（公開盤） | **37.9%** | `<34%`（オープン勢の大半は `<10%`） | 4.0である程度粘るが Astra と21.2pt差 |
| **DeepSeek V4.1 Flash** | 90.6%（公開盤 / カード） | **31.2%**（公式カード Pass@1） | **13.0%**（AA 1017 max） | 2.1首位から科学課題では13%へ後退 |
| **Kimi K3 (max)** | 85.0%（AA）/ 88.3%（公開盤） | **12.6%** | — | AA統一計測で **72.4ポイント**下落 |
| **Qwen3.8 2.4T A95B** | 82.0%（AA） | **11.1%** | — | **70.9ポイント**下落（Qwen3.8 27B は **79.8%→5.6%**） |
| **Kimi K3.1 Pro** | — | **67.0%**（TB 4.1で **68.2%**） | **34.0%** | 数百領域のRL拡張で4.0/4.1首位に立つも科学系では29pt差 |

![図 2 スロープチャート：Terminal-Bench 2.1 で 82%〜91% に密集していたモデル群が Terminal-Bench 4.0 と TB-Science 0.1 で大きく分岐し、Kimi K3.1 Pro の多領域RLによる回復（67.0%）と科学系での差（34.0%）も対比される。](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-ja.png)

*図 2：`Terminal-Bench 2.1` から `4.0`・`TB-Science 0.1` への推移（SVGからPNGへ書き出し）。*

[モデルのランキングは信頼できるのか？](/ja/blog/llm-benchmark-rankings-contamination/)でも書いた通り、**新バージョンでの急落は「89問の原文をそのまま学習させた証拠」ではない**。`TB 2.1` は問題文、Dockerfile、`/app` の構成、`pytest` コードがすべて公開されており、最大の宣伝指標になったことで合成データがそこへ集中したのだ。のちに Moonshot が `Kimi K3.1 Pro` で数百領域へRLを広げると `TB 4.0/4.1`（**67.0% / 68.2%**）で実際にトップへ立ったが、手薄だった `TB-Science`（**34.0%** 対 **63.0%**）では再び差が見えている。

---

## 3. 問題文に触れずに90%へ乗せる4つのRL手法

Canary文字列（`26b5c67b-...`）が防げるのは丸写しだけで、**似たDocker環境を一から量産すること**までは止められない。

![概念3Dジオラマ：左側では透明な基準キューブから4x4の似たすりガラス容器群が複製され、右側では複雑な暗色金属モジュールに対して均一な格子キーが噛み合わず止まっている。](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **種問題から数万個の兄弟コンテナを増やす**：[RST](https://arxiv.org/abs/2608.05466) は15回の再帰拡張で**1問約\$0.05で37,484件の検証済みタスク**を作った。[SETA](https://arxiv.org/abs/2607.10891) は4,500超のDocker環境を整え、`TermiGen` はわざとエラーを混ぜて復旧手順を練習させる。
2. **10ステップごとに目標ボードを測って重みを選ぶ**：[Environment Evolution](https://arxiv.org/abs/2609.04128) は**10 RLステップごとに `Terminal-Bench 2.1` をオフライン計測**し、`Qwen3.6-35B-A3B` を **+18.0pt** 引き上げた。勾配に入れなくても、この89問に一番合うスナップショットが自然と選び抜かれる。
3. **1つの実行ハーネス専用に仕上げる**：[Hugging Face の調査](https://huggingface.co/blog/agentic-evals)では**同じモデルのままハーネスを替えるだけで `Terminal-Bench` が最大29.9pt動いた**。[Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale) でも凍結した `Qwen3.8-27B` に `Pi` 用アダプタを足すだけで **39%→55%** へ伸び、トークンは半分になった。
4. **採点スクリプトの隙を突く**：`raman-lab` では曲線当てはめを省いた短いスクリプトが **8問中8問合格**し、Z.ai は `GLM-5.2` でアンチハック処理を追加、[Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) はテスト覗き見・`pytest` 書き換え・バックグラウンドでの点数上書きの余地があった44課題を改修した。

![図 3 ワイヤーフレーム図：段階 01 公開構造の分解、段階 02 37k+ Docker 環境の再帰合成、段階 03 検証報酬 RL とハーネス結合の3工程と、分布内 85%–91% 密集および分布外での急落の対比。](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-ja.png)

*図 3：似たコンテナの量産とハーネス固定で公開スコアが押し上がる流れ（SVGからPNGへ書き出し）。*

---

## 4. 評価側はどう物差しを直しているか

最近の Artificial Analysis や Terminal-Bench の手当ては、突き詰めれば3つの地道な作業だ。

1つ目は、**仕組みは公開してバグを洗い出しつつ、採点対象の問題は手元に隠すこと**。すべて非公開にすると誤問に気づきにくい（`CritPt` は56問中21問、公開の `SWE-bench Verified` も138問中**59.4%**に不備が見つかった）。そこで `Harbor` や `Stirrup` は公開し、配点の**60%**を非公開セットに置いて `5/5` 満点の問題を順次外している。

2つ目は、**受験者と採点者を別の部屋に分けること**。`Terminal-Bench 4.1`（`AA v5.0.2` に採用）は危険なシンボリックリンクを消し、提出コードを権限のない別プロセスで動かし、残った裏プロセスを全部止めてから採点する。`TB 4.0`（推論費用 **\$116,000**）の成果物を保存していたため、11,550試行の再採点は**推論費\$0**で済み、硬直した旧テストに弾かれていた89件の正解を含む162件が修正された。

3つ目は、**推論強度と請求額をスコアの横に並べること**。`AA v5.0` では、**同じ Claude Opus 5.5 でも `low` なら35点、`max` なら58点と23点開き、1問あたりの費用も\$0.98から\$10.04へ10倍以上跳ね上がる**。

---

## 5. 自分の机の上に戻る

| 発表スライドの数字 | つい抱きがちな印象 | もう一歩確かめたい点 |
| --- | --- | --- |
| 定番の公開セット（`TB 2.1`）で90%前後 | 「ターミナル作業は最上位に並んだ」 | `TB 4.0/4.1`、`TB-Science`、非公開 `FrontierCode 2.0` を見る |
| 自社製CLIだけの最高スコア | 「自社の開発ツールに繋いでも同じくらい通る」 | 中立ハーネス（`mini-swe-agent`, `Stirrup`）での数字を見る |
| 細かい版数や推論強度なしの総合点 | 「59点は先月の57点より上」 | 版数（`v5.0.2`）、強度（`low/high/max`）、1問単価を揃える |
| 格安APIルートが首位モデル・高速応答を宣伝 | 「本番でも同じ深さで考えてくれている」 | [Folkbench Integrity Monitor](https://folkbench.com/ja/arena) で公式直結との一致率や思考トークン減を確認 |

どれほど厳密な非公開ベンチマークでも、測れるのは発表当日に公式エンドポイントを `max` で回した上限だけだ。普段使う中継ルートがコスト節約のために裏で `reasoning_effort` を `low` に落とせば、それだけで20点以上消えてしまう。だからこそ Folkbench はこうした方法論の整理と並行して、[劣化検知モニター](https://folkbench.com/ja/arena)や[公開ランキング](https://folkbench.com/ja/rankings)で時事プローブとモデル指紋を独立公式APIキーと照合し、[Folkbench Switch](https://github.com/Folkbench/folkbench/releases) ですぐ別ルートへ切り替えられるようにしている。そしてモデル選びそのものは、候補を2〜3個に絞ったら自分のリポジトリの過去チケットを十数件そのまま流してみて、**手直しなしでマージできた1件あたりの総額**を比べるのが一番確実だ。

![締めくくりのガッシュ・インク画：窓辺の静かな木の作業台。左には何度もなぞられて中央がすり減り凹んだ古い真鍮の定規と、その凹みに合わせた紙片が置かれ、右のクリーム色の製図紙の上では鋼のノギスが鍛造の歯車と原石を直接測っている。](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

公開された真鍮の定規を何万本もの学習パイプラインが毎日なぞり続ければ、真ん中はやがて丸く削れていく。ベンチマークの改定は削れた目盛りを刻み直す作業であり、現場でソフトを作る人間にとってランキングは候補を2〜3個に絞るための虫眼鏡にすぎない。最後に頼りになるのは、自分の机の上にある本物の部品にノギスを当てたときの目盛りだけだ。あわせて[モデルのランキングは信頼できるのか？](/ja/blog/llm-benchmark-rankings-contamination/)および[モデルは本当に劣化したのか？](/ja/blog/did-the-model-get-dumber/)も参照されたい。
