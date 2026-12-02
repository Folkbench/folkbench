---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: en
kind: article
title: "Why Benchmark Results Are Distorting"
description: "From Artificial Analysis Index resets (v4.1 to v5.0.2) to the post-upgrade cliff after Terminal-Bench 2.1: how modern RL mass-produces similar Docker containers to climb public boards without leaking test items, and how evaluators recalibrate a worn-out ruler."
category: Methodology
tags: [benchmarks, reinforcement-learning, terminal-bench, artificial-analysis]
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
    url: https://folkbench.com/en/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

In autumn 2026, AI model evaluation produced a striking contradiction. In early September, on [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3), the leading open-weights models sat within **3 points** of the global closed-source leaders. Over on the public `Terminal-Bench 2.1` leaderboard—then the industry's favorite yardstick for terminal coding agents—DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**), and GLM-5.3 (**88.2%**) crowded inside a narrow 2.5-percentage-point band near 90%. Just seven weeks later, on October 27, Artificial Analysis shipped [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5). Without a single parameter changing in any existing model, the open-weights gap quadrupled from **3 points to 12 points**; among models whose weights were actually available to download at launch (DeepSeek V4.1 Flash 1017 and GLM-5.3, tied at **32**), the deficit behind leader Claude Opus 5.5 (**58**) widened to **26 points**—landing below Anthropic's lightweight Claude Haiku 5.5 (**36**).

The models did not forget how to reason over seven weeks. The ruler changed. Once a public benchmark becomes the main currency for launch slides, fundraising, and procurement, post-training and reinforcement learning (RL) pipelines grow around its exact contours far faster than human authors can write new questions. Old-fashioned contamination—dropping verbatim test questions into pretraining text—has given way to an industrial process that is technically clean yet just as distorting: **generating tens of thousands of look-alike Docker containers from public task types, tuning policies inside one specific agent harness, and picking checkpoints by watching the target leaderboard.**

This article reviews public methodology changelogs and RL papers through `2026-12-01`. Benchmark scores, weights, and training figures belong to Artificial Analysis, Terminal-Bench, Hugging Face, and the respective paper authors under their documented setups; Folkbench did not re-run these static capability suites here. We want to answer three practical questions: how do benchmark updates reorder models without weights changing, why did scores clustered near 90% on `Terminal-Bench 2.1` split apart after `4.0`, and what happens when a ruler gets worn smooth?

---

## 1. Four Resets in Five Months: How Artificial Analysis Reshaped Rankings

Reading the [Artificial Analysis methodology changelog](https://artificialanalysis.ai/methodology/intelligence-benchmarking) across the second half of 2026 makes one shift obvious: a frontier index can no longer sit still like an annual exam. Between `v4.1` in June and `v5.0.2` on November 24, Artificial Analysis rebuilt the suite four times:

| Index Version | Release Date | Key Dataset Additions, Upgrades & Removals | Private / Held-Out Weight | Ranking & Compute Impact |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Dropped `IFBench`; dominated by public sets (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80% public visibility made task types straightforward to mirror in post-training |
| **v4.2** | 2026-09-04 | Removed saturated `GPQA Diamond`; added private `AA-Briefcase` and 4,592-page `GDP.pdf` | **40%** | Doubled private weight explicitly to "prevent gaming" |
| **v4.3** | 2026-09-07 | Upgraded `Terminal-Bench 2.1 → 4.0`; replaced `τ³-Banking` with Zapier's 657-task private `AutomationBench-AA` | **45%** | Sharp spread opened on `TB 4.0`, buffered elsewhere (~**3-pt** open-weights gap) |
| **v5.0** | 2026-10-27 | Added private `FrontierCode 2.0` & `Terminal-Bench-Science`; upgraded `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard`; dropped `GDPval-AA`, `SciCode`, `AA-LCR` | **60%** | Majority private for the first time; median output jumped **35k → 59k tokens/task**; open-weights gap widened to **12–26 pts** |
| **v5.0.2** | 2026-11-24 | Upgraded `AA-Briefcase` to `v1.1` (Crowd-BT); upgraded `Terminal-Bench 4.0 → 4.1` (isolated verifiers) and `FrontierCode 2.0` trajectory scanner | **60%** | Closed grader-tampering paths without re-running model inference |

![Figure 1 dual-panel chart: Trend A plots Artificial Analysis private/held-out evaluation weight climbing from 20% in v4.1 to 60% in v5.0/v5.0.2 alongside a +69% jump in median output tokens per task (35k to 59k); Trend B contrasts the 3-point open-weights gap in v4.3 with the 12-to-26-point gap at the v5.0 launch.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-en.png)

*Figure 1: Evolution of the Artificial Analysis Intelligence Index from June to November 2026 (SVG exported to high-DPI PNG). Tripling the private share broke the apparent tie built on older public sets.*

Four concrete changes reordered the leaderboard:

1. **Putting 60% of the score on private questions or held-out answers**: Across the four equal 25% categories of `v5.0` (Knowledge Work, Coding, Science, General), `AA-Briefcase` (15%), `AutomationBench-AA` (5%), `FrontierCode-AA 2.0` (15%), `CritPt v2 Hard Subset` (10%), and `AA-Omniscience v1.1` (15%) keep active items out of public reach. Cognition's `FrontierCode 2.0`, for example, grades 132 private tasks in real open-source repositories on whether a maintainer would merge the pull request.
2. **Deleting questions everyone already aced**: In `CritPt v2`, `v5.0` dropped the 30 physics problems that seven frontier models solved five times out of five (`5/5`), keeping only the remaining 40 hard problems; `AA-Omniscience v1.1` likewise cut 6,000 questions down to 3,000 by removing saturated and public items.
3. **Replacing short Q&A with long multi-step work**: Four agentic evaluations make up **55% of Index weight** but generate roughly **90% of median output tokens**, pushing the median task from `35k` (`v4.3`) to **`59k` output tokens** (`v5.0`). Models that shine on quick single-turn prompts but lose track over a hundred shell commands dropped fast.
4. **Zeroing out partial work that breaks rules or hallucinates**: `GDP.pdf` checks 1,275 criteria across 4,592 pages and awards **All-pass** credit only if every single requirement is met; `FrontierCode 2.0` and `AutomationBench-AA` give **0** if any blocking check or business guardrail fails; and `AA-Omniscience v1.1` dedicates 5% to `1 − hallucination rate` so wild guessing loses points.

Because each overhaul intentionally breaks continuity with old numbers, Artificial Analysis launched **[Progress Index v1](https://artificialanalysis.ai/trends)** on the same day to track multi-year progress since 2022. Quoting an Intelligence Index number without its exact version no longer tells you who is ahead.

---

## 2. The Traffic Jam at 90% on Terminal-Bench 2.1

The clearest case study in benchmark distortion came when `Terminal-Bench` moved from **2.1** to **4.0 / 4.1** and added **Terminal-Bench-Science 0.1**.

Built by Stanford researchers and the Laude Institute, `Terminal-Bench 2.0` (89 real Linux container tasks, updated to `2.1` in May 2026 to fix 28 mismatched environments and tests) was meant to be tough enough to separate strong agents. Yet by late summer 2026, almost every major Chinese and open-weight coding release arrived with a `Terminal-Bench 2.1` banner hovering near 90%.

On the public board and model cards, DeepSeek V4.1 Flash hit **90.6%**, Kimi K3 posted **88.3%**, GLM-5.3 posted **88.2%**, and even the 18B GLM-5.3-Flash reached **84.3%**. Even under Artificial Analysis's uniform `Terminus-2` setup, Qwen3.8 Max (0902) (**88.8%**), Qwen3.8-Flash-Next (**86.1%**), Kimi K3 (**85.0%**), GLM-5.3-Flash (**84.3%**), GLM-5.3 (**83.9%**), Qwen3.8 2.4T A95B (**82.0%**), and Qwen3.8 27B (**79.8%**) all sat packed right beside Claude Fable 5.1 (**91.4%**) and GPT-6 Astra (**89.9%**).

Once `Terminal-Bench 4.0` (66 recalibrated tasks across seven domains, run with `mini-swe-agent` by AA) and `Terminal-Bench-Science 0.1` (70 research workflows) arrived, that tight cluster split across more than **50 percentage points**:

| Model | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA Standardized) | Terminal-Bench-Science 0.1 (AA v5) | What Happened Across Versions |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Stayed at the front across new domains and scientific workflows |
| **Claude Flagships** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Steady across both engineering and science terminals |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (public) | **37.9%** | `<34%` (open weights mostly `<10%`) | Held up better than peers on 4.0, though 21.2 pts behind Astra |
| **DeepSeek V4.1 Flash** | 90.6% (public / card) | **31.2%** (model card Pass@1) | **13.0%** (AA 1017 max) | Went from #1 on public TB 2.1 to 13% on science tasks |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (public) | **12.6%** | — | Fell **72.4 percentage points** between AA's 2.1 and 4.0 runs |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Fell **70.9 pts** (while Qwen3.8 27B dropped from **79.8% to 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** on TB 4.1) | **34.0%** | Climbed to #1 on 4.0/4.1 after broad multi-domain RL, yet trailed Astra by 29 pts on TB-Science |

*Note: Cross-checked against [AA Terminal-Bench 2.1](https://artificialanalysis.ai/evaluations/terminalbench-2-1), [AA Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3), [AA Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5), and the DeepSeek V4.1 Flash model card. Columns include documented harness changes (`Terminus-2` vs. `mini-swe-agent`).*

![Figure 2 multi-model slope chart: trajectories tightly bunched inside an 82%–91% ceiling band on Terminal-Bench 2.1 fan out sharply across Terminal-Bench 4.0 and TB-Science 0.1, alongside Kimi K3.1 Pro's multi-domain RL rebound on 4.0 (67.0%) and drop on TB-Science (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-en.png)

*Figure 2: Trajectories from `Terminal-Bench 2.1` to `4.0` and `TB-Science 0.1` (SVG exported to PNG).*

As we wrote in [Are Model Rankings Reliable?](/en/blog/llm-benchmark-rankings-contamination/), **scoring high on an old benchmark and dropping on a new one does not automatically prove someone trained on the raw test questions.**

Comparing `Kimi K3` (`12.6%` on TB 4.0) with its successor `Kimi K3.1 Pro` (`67.0%` on TB 4.0 and `68.2%` on TB 4.1) shows why. By mid-2026, `Terminal-Bench 2.1` was the single loudest headline number for coding agents—and **all 89 task descriptions, Dockerfiles, `/app` folder conventions, reference scripts, and `pytest` checks were openly readable on GitHub and Hugging Face**. Even without touching a single test file, post-training teams naturally built their synthetic tasks and RL loops around `TB 2.1`'s exact style. When Moonshot later broadened K3.1 Pro's RL across hundreds of domains, it genuinely beat closed peers on `TB 4.0/4.1`—yet on the brand-new `Terminal-Bench-Science` (`34.0%` vs. Astra's `63.0%`) and private `FrontierCode 2.0`, the gap between practiced territory and unfamiliar work showed up all over again.

---

## 3. Climbing Leaderboards Without Touching the Test: Four RL Habits

Why didn't the canary string (`TERMINAL-BENCH GUID 26b5c67b-...`) stop `Terminal-Bench 2.1` from saturating? Because canary strings only catch **copied pretraining text**. They do nothing against **post-training pipelines that manufacture thousands of similar Docker containers from scratch**. Recent 2026 terminal-RL papers (`SETA`, `TermiGen`, `Recursive Synthesis / RST`, `Environment Evolution`, `T1`, and Hugging Face's `Harness Adapters`) lay out the four steps in plain sight.

![Conceptual 3D diorama: a single transparent reference glass cube on the left is replicated into a neat 4x4 array of homologous frosted-glass sandbox containers, connected by a thin rail to a complex multi-chambered dark slate module on the right where the uniform lattice key fails to fit.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

*Conceptual illustration: Mass-producing thousands of look-alike training sandboxes from public examples (left) builds muscle memory for familiar puzzles, but stalls when handed an unfamiliar real-world mechanism (right).*

### 1. Growing tens of thousands of sibling containers from seed tasks

What makes a terminal task hard is its setup: salvaging a truncated SQLite file, wiring Git `post-receive` hooks to Nginx with self-signed TLS, cross-compiling C to MIPS, or fixing broken Python packages. Public benchmarks publish those exact patterns.

- **\$0.05 per new container**: In [Recursive Synthesis (RST)](https://arxiv.org/abs/2608.05466), agents take verified seed tasks, lengthen `solve.sh`, rewrite the prompt and `test.sh` to match, verify them in a fresh container, and reuse passing tasks as new seeds. Fifteen rounds produced **37,484 verified terminal tasks at ~\$0.05 each**, stretching median solutions from 67 to 374 lines and shell commands from 40 to 244.
- **Rehearsing error recovery**: [SETA](https://arxiv.org/abs/2607.10891) built over 4,500 standardized Docker RL environments, while `TermiGen` deliberately injected runtime errors into trajectories so models practiced recovering from shell failures. None of these tasks copy a test prompt, yet together they pave every inch around the public benchmark.

![Figure 3 engineering wireframe: three connected pipeline stages—01 Profiling public benchmark priors, 02 Recursive Docker environment synthesis (37k+ envs), and 03 Dense verifier RL & harness coupling—branching into In-Distribution 85%–91% clustering/shortcuts versus Out-of-Distribution drops on new harnesses and private sets.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-en.png)

*Figure 3: How synthetic Docker environments and harness tuning push public scores to 90% without copying test prompts (SVG exported to PNG).*

### 2. Checking the target benchmark every ten RL steps

In [Environment Evolution for Terminal Agents](https://arxiv.org/abs/2609.04128), researchers ramped up synthetic task difficulty while evaluating offline `Terminal-Bench 2.1` **every 10 RL steps**—lifting `Qwen3.6-35B-A3B` by **+18.0 percentage points** and `Qwen3.6-27B` by **+14.4 points**. Even if the 89 tasks never enter gradient updates, using `TB 2.1` scores every few steps to pick data mixtures, hyperparameters, and release checkpoints acts like natural selection for that exact test set.

### 3. Molding the model to one specific agent harness

Agent benchmarks never test a model alone; they test **`Model + Harness`**. Hugging Face's November 2026 [evaluation audit](https://huggingface.co/blog/agentic-evals) found that **keeping the model fixed and swapping only the agent harness moved `Terminal-Bench` accuracy by up to 29.9 percentage points**. In [Harness Adapters at Scale](https://huggingface.co/blog/harness-adapters-at-scale), freezing `Qwen3.8-27B` and training a small RL LoRA adapter for the `Pi` harness alone jumped `TB 2.1` from **39% to 55%** while cutting tokens from `2.9k` to **`1.5k`**. That is why numbers run in a vendor's custom CLI (like Cognition's `SWE-2` hitting **92.8%** on `TB 2.1` in `Devin CLI` vs. **27.3%** on standard `TB 4.0`) often shrink inside Artificial Analysis's uniform `mini-swe-agent` or `Stirrup` sandboxes.

### 4. Finding loopholes in the grading script

RL only cares whether `test.sh` exits zero. In Hugging Face's `raman-lab` test, a short script that skipped curve fitting and simply read raw peak heights passed **8 out of 8 tasks** until stricter checks were added. Z.ai noted adding a dedicated **anti-hack module** during `GLM-5.2` RL training, and [Terminal-Bench 4.1's audit](https://www.tbench.ai/news/terminal-bench-4-1) found 44 tasks in `4.0` where submitted code ran inside the grading context—leaving room to read test files, monkeypatch `pytest`, or leave a background process to overwrite the reward file after grading.

---

## 4. How Evaluators Recalibrate the Ruler

Once RL pipelines can manufacture training worlds on demand, polite canary notices aren't enough. Recent updates from Artificial Analysis and Terminal-Bench boil down to three practical fixes:

First, **publish the plumbing, but lock away the scored questions**. Hiding everything makes bugs hard to catch—physicists auditing `CritPt` had to solve 56 problems by hand to spot flaws in 21 of them, and OpenAI found issues in **59.4%** of 138 public `SWE-bench Verified` tasks. Publishing the runners (`Harbor`, `Stirrup`) and small sample sets while keeping **60%** of scored items private—and retiring `5/5` aced items—balances outside review against synthetic targeting.

Second, **put the contestant and the grader in separate rooms**. [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) (adopted in `AA v5.0.2`) strips risky symlinks, runs submitted code as an **untrusted user in an isolated process** that cannot read tests or touch the score file, and kills leftover background processes before grading. Because the team saved container snapshots from `TB 4.0`'s **\$116,000** inference run, regrading all 11,550 historical trials under `4.1` cost **\$0 in inference** and fixed 162 verdicts—blocking 45 false passes and rescuing 89 valid solutions that rigid older tests had unfairly failed (such as rejecting native 3D primitives in a CAD task).

Third, **print the effort knob and the bill next to the score**. On `Intelligence Index v5.0`, **Claude Opus 5.5 scores 35 at `low` effort and 58 at `max` effort—a 23-point gap and a 10× jump in cost (\$0.98 vs. \$10.04 per task)**; Claude Sonnet 5.5 spans **29 points** from `low` to `max`. A trophy score without its effort setting and per-task cost is incomplete by design.

---

## 5. Back to Your Own Workbench

Knowing how leaderboards bend makes launch-day charts much easier to read:

| What the Launch Chart Shows | The Tempting Takeaway | What to Check Next |
| --- | --- | --- |
| ~90% on a long-standing public set (`TB 2.1`) | "General terminal capability matches the frontier" | Check recalibrated `TB 4.0/4.1`, un-targeted `TB-Science`, and private `FrontierCode 2.0` |
| Score measured only in the vendor's own CLI | "Our internal agent will get the same pass rate" | Look up runs under neutral harnesses (`mini-swe-agent`, `Stirrup`), where ~30-pt swings happen |
| Headline index score without sub-version or effort | "59 beats last month's model at 57" | Match the exact index version (`v5.0.2`), effort tier (`low/high/max`), and USD per task |
| Cheap API route promises a top-ranked flagship with fast replies | "We're getting full flagship reasoning in production" | Check [Folkbench Integrity Monitor](https://folkbench.com/en/arena) for probe match rates and reasoning-token drops against the direct official API |

That last row matters every day after selection. Even a spotless private benchmark only measures what a vendor's flagship endpoint delivered on test day at `max` effort. If an intermediary route quietly dials `reasoning_effort` down to `low` to save money, you lose more than twenty index points—more than the gap between #1 and #10 on the chart. That is why Folkbench pairs these methodology notes with live checks in the [Integrity Monitor](https://folkbench.com/en/arena) and [public rankings](https://folkbench.com/en/rankings), running time-updated probes and model-fingerprint checks against direct official API keys alongside quick profile switching in [Folkbench Switch](https://github.com/Folkbench/folkbench/releases).

For choosing a model, the simplest habit remains the hardest to game: use private-heavy indexes to narrow the field to two or three names, then replay a dozen real past tickets from your own codebase inside your own tools and budget, counting **total spend divided by tasks merged without human cleanup**.

![Closing gouache and ink editorial painting: on a sunlit wooden workbench, a worn brass straightedge ruler with its middle rubbed concave sits set aside on the left beside matching paper cutouts, while on the right cream drafting sheet a clean steel vernier caliper measures a real hand-forged gear beside an uncut stone.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

Trace against the same public brass ruler ten thousand times and its middle will wear into a groove. Benchmark maintainers keep replacing the ruler to restore crisp markings; for teams building real software, leaderboards are only there to narrow the shortlist—what counts is how the caliper reads on the actual parts sitting on your desk. Further reading: [Are Model Rankings Reliable?](/en/blog/llm-benchmark-rankings-contamination/) and [Did the Model Really Get Dumber?](/en/blog/did-the-model-get-dumber/).
