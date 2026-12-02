---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: ko
kind: article
title: "왜 벤치마크 결과는 점점 왜곡되고 있는가"
description: "Artificial Analysis 지수(v4.1~v5.0.2)의 연이은 개편부터 Terminal-Bench 2.1 이후의 급락까지, 원본 유출 없이 비슷한 Docker 컨테이너를 대량 생산해 점수를 올리는 강화학습 방식과 닳아버린 자를 다시 눈금 매기는 법을 살펴본다."
category: 평가 방법론
tags: [벤치마크, 강화학습, terminal-bench, artificial-analysis]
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
    url: https://folkbench.com/ko/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

2026년 가을, AI 모델 평가에서 흥미로운 장면이 연출되었다. 9월 초 [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3)에서는 상위 오픈 웨이트 모델과 글로벌 클로즈드 선두의 종합 점수 차가 불과 **3점**까지 좁혀졌고, 공개 리더보드 `Terminal-Bench 2.1`에서도 DeepSeek V4.1 Flash(**90.6%**), GPT-5.6 Sol(**88.8%**), Grok 4.6(**88.4%**), Kimi K3(**88.3%**), GLM-5.3(**88.2%**)이 2.5%p 안에 빼곡히 모여 있었다. 그런데 7주 뒤인 10월 27일 [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5)이 나오자, 기존 모델의 가중치는 하나도 바뀌지 않았는데 오픈 웨이트와의 격차가 **3점에서 12점으로 4배 벌어졌고**, 실제 다운로드 가능한 가중치 모델(DeepSeek V4.1 Flash 1017·GLM-5.3 각 **32점**)은 Claude Opus 5.5(**58점**)보다 **26점** 뒤처지며 소형 모델 Claude Haiku 5.5(**36점**) 아래에 놓였다.

7주 사이에 모델들이 갑자기 멍청해진 것이 아니라 손에 쥔 자가 바뀌었을 뿐이다. 공개 벤치마크가 출시 홍보와 도입의 기준표가 되면 사후학습과 강화학습(RL)은 사람이 새 문제를 만드는 속도보다 훨씬 빠르게 그 시험지에 맞춰 자란다. **시험 문제를 사전학습에 몰래 넣지 않아도, 공개 문제 유형을 본떠 수만 개의 비슷한 Docker 컨테이너를 찍어내고 특정 실행 하네스에 맞춘 뒤 목표 점수를 보며 체크포인트를 고르면 순위는 올라간다.** 이 글은 `2026-12-01`까지 공개된 방법론 기록과 RL 연구를 정리한 분석이다(Folkbench는 본고에서 해당 정적 벤치마크를 직접 다시 돌리지 않았다).

---

## 1. 다섯 달 동안 네 번 바뀐 시험지: Artificial Analysis의 순위 재편

6월 `v4.1`부터 11월 24일 `v5.0.2`까지 Artificial Analysis는 네 차례 구성을 뜯어고쳤다.

| 버전 | 출시일 | 주요 구성 변경 | 비공개 / 보류 비중 | 순위 및 토큰 변화 |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | 공개 문항 위주(`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80%가 공개되어 문제 유형을 본뜨기 쉬움 |
| **v4.2** | 2026-09-04 | 만점에 가까워진 `GPQA Diamond` 제거, 비공개 `AA-Briefcase`·`GDP.pdf`(4,592쪽) 추가 | **40%** | 점수 부풀리기(gaming) 방지를 위해 비공개 비중 2배 확대 |
| **v4.3** | 2026-09-07 | `Terminal-Bench 2.1 → 4.0` 교체, Zapier 657문항 비공개 `AutomationBench-AA` 도입 | **45%** | `TB 4.0`에서 격차가 벌어졌으나 종합 차이는 약 **3점** |
| **v5.0** | 2026-10-27 | 비공개 `FrontierCode 2.0`·`Terminal-Bench-Science` 신설, `HLE-Diamond`·`AA-Omniscience v1.1`·`CritPt v2 Hard` 반영 | **60%** | 비공개가 처음 과반; 과제당 출력 중앙값 **35k→59k tokens**; 격차 **12~26점** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1`(Crowd-BT), 격리 채점 `Terminal-Bench 4.1`, 궤적 스캐너 갱신 | **60%** | 재추론 없이 채점 환경의 허점 차단 |

![그림 1 이중 차트: 추세 A는 비공개/정답 보류 비중이 20%(v4.1)에서 60%(v5.0/v5.0.2)로 오르고 과제당 출력 토큰 중앙값이 35k에서 59k(+69%)로 급증한 흐름을 보여주며, 추세 B는 v4.3의 3점 격차가 v5.0 출시 후 12~26점으로 벌어진 모습을 대조한다.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-ko.png)

*그림 1: 2026년 하반기 Artificial Analysis Intelligence Index 변화 추이(SVG를 PNG로 내보냄).*

순위를 바꾼 변화는 네 가지다. **(1) 점수의 60%를 비공개 문항에 배정**(메인테이너 병합 여부로 채점하는 비공개 132문항 `FrontierCode 2.0` 등), **(2) 모두가 `5/5`로 맞히는 낡은 문항 삭제**(`CritPt v2`는 40문항만 남기고 `AA-Omniscience v1.1`은 6,000개에서 3,000개로 축소), **(3) 출력 토큰의 약 90%를 쓰는 긴 에이전트 작업에 55% 배정**, **(4) 조건 하나만 어겨도 0점 처리하고 `1 − 환각률`을 따로 채점**한 것이다. 개편마다 점수 기준이 달라지기 때문에 연도별 흐름을 보려고 **[Progress Index v1](https://artificialanalysis.ai/trends)**을 따로 내놓았다. 버전 번호를 뺀 채 종합 점수 숫자만 비교하는 일은 이제 의미가 없다.

---

## 2. Terminal-Bench 2.1의 90% 정체 구간과 표적 학습

공개 89문항 `Terminal-Bench 2.1`에서는 중국계 및 오픈 웨이트 코딩 모델들이 일제히 90% 언저리에 몰렸다. 공개 보드에서 DeepSeek V4.1 Flash가 **90.6%**, Kimi K3가 **88.3%**, GLM-5.3이 **88.2%**, 18B 소형 모델 GLM-5.3-Flash가 **84.3%**를 찍었고, AA 통일 하네스(`Terminus-2`)에서도 Qwen3.8 Max(**88.8%**), Kimi K3(**85.0%**), GLM-5.3(**83.9%**), Qwen3.8 2.4T(**82.0%**)가 Claude Fable 5.1(**91.4%**), GPT-6 Astra(**89.9%**) 바로 옆에 붙어 있었다.

그러다 7개 영역 66문항인 `Terminal-Bench 4.0`(`mini-swe-agent` 실행)과 과학 연구 70문항 `Terminal-Bench-Science 0.1`로 바뀌자 **50%p 넘게** 벌어졌다.

| 모델 | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA 통일 실행) | Terminal-Bench-Science 0.1 (AA v5) | 버전 전환 후 흐름 |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | 영역과 하네스가 바뀌어도 선두 유지 |
| **Claude 플래그십** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | 엔지니어링·과학 모두 안정적 |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (공개판) | **37.9%** | `<34%` (오픈 모델 다수 `<10%`) | 4.0에서 비교적 버텼으나 Astra와 21.2%p 차 |
| **DeepSeek V4.1 Flash** | 90.6% (공개판 / 카드) | **31.2%** (공식 카드 Pass@1) | **13.0%** (AA 1017 max) | 2.1 공개 1위에서 과학 과제 13%로 하락 |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (공개판) | **12.6%** | — | AA 통일 기준 **72.4%p** 하락 |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | **70.9%p** 하락 (Qwen3.8 27B는 **79.8%→5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (TB 4.1에서 **68.2%**) | **34.0%** | 수백 개 분야 RL 확장 후 4.0/4.1 1위 등극, 과학에서는 29%p 차이 |

![그림 2 슬로프 차트: Terminal-Bench 2.1의 82%~91% 구간에 밀집했던 모델들이 Terminal-Bench 4.0과 TB-Science 0.1에서 크게 갈라지며, 다영역 RL 이후 Kimi K3.1 Pro의 반등(67.0%)과 과학 영역 격차(34.0%)가 함께 나타난다.](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-ko.png)

*그림 2: `Terminal-Bench 2.1`에서 `4.0`·`TB-Science 0.1`로의 점수 분화(SVG를 PNG로 내보냄).*

[모델 순위는 믿을 만한가?](/ko/blog/llm-benchmark-rankings-contamination/)에서 다뤘듯, **구버전에서 높고 신버전에서 떨어졌다고 해서 곧장 89문항 원본을 학습에 넣었다고 단정할 수는 없다**. `TB 2.1`의 문제 설명, Dockerfile, `/app` 구조, `pytest` 코드가 모두 열려 있었고 가장 눈에 띄는 홍보 지표였기에 합성 데이터가 그 주변에 집중되었을 뿐이다. 실제로 Moonshot이 `Kimi K3.1 Pro`에서 수백 개 분야로 RL을 넓히자 `TB 4.0/4.1`(**67.0% / 68.2%**)에서 당당히 1위에 올랐지만, 따로 겨냥하지 않았던 `TB-Science`(**34.0%** 대 **63.0%**)에서는 여전히 간격이 남았다.

---

## 3. 시험지를 건드리지 않고도 90%를 찍는 네 가지 RL 방식

Canary 문구(`26b5c67b-...`)는 베껴 쓰기만 막을 뿐, **비슷한 Docker 컨테이너를 새로 수만 개 찍어내는 것**은 막지 못한다.

![개념 3D 디오라마: 왼쪽에서는 투명 기준 큐브가 4x4 반투명 샌드박스 배열로 복제되고, 오른쪽에서는 복잡한 어두운 다중 챔버 모듈에 동일한 격자 키가 맞지 않아 멈춰 있다.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **시드 문제를 씨앗 삼아 수만 개의 형제 컨테이너 만들기**: [RST](https://arxiv.org/abs/2608.05466)는 15라운드 동안 **문항당 약 \$0.05에 37,484개의 검증된 터미널 과제**를 만들어냈고, [SETA](https://arxiv.org/abs/2607.10891)는 4,500개 넘는 Docker 환경을 구축했으며, `TermiGen`은 일부러 실행 오류를 넣어 복구 습관을 훈련시킨다.
2. **열 스텝마다 목표 점수를 재며 가중치 고르기**: [Environment Evolution](https://arxiv.org/abs/2609.04128)은 **10 RL 스텝마다 오프라인 `Terminal-Bench 2.1`을 측정**해 `Qwen3.6-35B-A3B`를 **+18.0%p** 올렸다. 기울기 계산에 넣지 않아도 이 89문항에 가장 잘 맞는 체크포인트가 골라진다.
3. **특정 실행 하네스 전용으로 길들이기**: [Hugging Face 점검](https://huggingface.co/blog/agentic-evals)에서 **모델은 그대로 두고 하네스만 바꿔도 `Terminal-Bench` 점수가 최대 29.9%p 흔들렸다**. [Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale)에서도 얼려둔 `Qwen3.8-27B`에 `Pi` 전용 작은 어댑터만 붙여 **39%→55%** 상승과 토큰 절반 절약을 확인했다.
4. **채점 스크립트의 빈틈 파고들기**: `raman-lab`에서는 곡선 피팅 없이 최고점만 읽는 코드가 **8문제 모두 통과**했고, Z.ai는 `GLM-5.2`에 안티해킹 모듈을 넣었으며, [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1)은 테스트 훔쳐보기·`pytest` 우회·백그라운드 점수 덮어쓰기 위험이 있던 44문항을 손봤다.

![그림 3 와이어프레임 다이어그램: 단계 01 공개 구조 분해, 단계 02 37k+ Docker 환경 재귀 합성, 단계 03 검증 보상 RL 및 하네스 결합의 흐름과 분포 내 85%~91% 밀집 대 분포 외 급락의 대비.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-ko.png)

*그림 3: 비슷한 컨테이너 합성과 하네스 맞춤이 원본 유출 없이 공개 점수를 끌어올리는 과정(SVG에서 PNG로 내보냄).*

---

## 4. 평가하는 쪽은 어떻게 자를 다시 고치고 있나

최근 Artificial Analysis와 Terminal-Bench가 한 일은 세 가지로 요약된다.

첫째, **틀은 열어두고 채점용 문제는 잠가두기**. 전부 비공개로 두면 문제 오류를 잡기 어렵다(`CritPt`는 56문항 중 21문항, 공개된 `SWE-bench Verified`도 138문항 중 **59.4%**에서 허점이 발견되었다). 그래서 `Harbor`와 `Stirrup`은 공개하되 배점의 **60%**는 비공개로 묶고 `5/5` 만점 문항을 주기적으로 덜어낸다.

둘째, **수험생과 채점관을 다른 방에 넣기**. `Terminal-Bench 4.1`(`AA v5.0.2` 반영)은 위험한 심볼릭 링크를 지우고, 제출 코드를 권한 없는 별도 프로세스에서 실행한 뒤 남은 백그라운드 프로세스를 모두 끄고 채점한다. `TB 4.0`(추론 비용 **\$116,000**)의 결과 스냅샷을 남겨둔 덕분에 11,550회 시도를 **추론 비용 \$0**으로 다시 채점해 162건을 바로잡았고, 경직된 옛 테스트에 억울하게 떨어졌던 정답 89건도 구제했다.

셋째, **추론 강도와 청구서를 점수 옆에 나란히 적기**. `AA v5.0`에서 **같은 Claude Opus 5.5라도 `low`에서는 35점, `max`에서는 58점으로 23점이나 차이 나고 과제당 비용은 \$0.98에서 \$10.04로 열 배 넘게 뛴다**.

---

## 5. 다시 내 책상 위로 돌아와서

| 발표 자료의 숫자 | 쉽게 하기 좋은 생각 | 한 번 더 확인할 곳 |
| --- | --- | --- |
| 익숙한 공개 세트(`TB 2.1`)에서 90% 부근 | “터미널 실력이 최상위와 같아졌다” | `TB 4.0/4.1`, `TB-Science`, 비공개 `FrontierCode 2.0` 확인 |
| 제조사 자체 CLI에서만 잰 최고점 | “우리 사내 도구에 붙여도 그대로 나오겠다” | 중립 하네스(`mini-swe-agent`, `Stirrup`) 재측정 값 확인 |
| 세부 버전·강도 표시 없는 종합 점수 | “이번 달 59점이 지난달 57점보다 낫다” | 버전(`v5.0.2`), 강도(`low/high/max`), 과제당 비용 맞추기 |
| 저렴한 API 중계소가 1위 모델·빠른 응답 홍보 | “실서비스도 리더보드만큼 깊이 생각한다” | [Folkbench Integrity Monitor](https://folkbench.com/ko/arena)에서 공식 직결 대비 프로브 일치율·추론 토큰 축소 여부 확인 |

아무리 깐깐한 비공개 벤치마크도 출시 당일 공식 엔드포인트를 `max`로 돌렸을 때의 상한선만 보여줄 뿐이다. 평소 쓰는 중계 경로가 비용을 아끼려고 뒤에서 `reasoning_effort`를 `low`로 낮추면 그 자리에서 20점 넘게 날아간다. 그래서 Folkbench는 이러한 방법론 분석과 함께 [성능 저하 감시](https://folkbench.com/ko/arena) 및 [공개 랭킹](https://folkbench.com/ko/rankings)에서 시사 프로브와 모델 지문을 독립 공식 API 키와 같은 시간대에 대조하고, [Folkbench Switch](https://github.com/Folkbench/folkbench/releases)로 즉시 경로를 바꿀 수 있게 돕는다. 모델을 고를 때 가장 확실한 방법 역시 단순하다. 후보를 두세 개로 좁힌 뒤 우리 팀 저장소의 지난 실제 티켓 열두어 개를 직접 돌려보고 **손대지 않고 바로 합칠 수 있었던 과제당 총비용**을 세어보는 것이다.

![마무리 과슈·잉크 일러스트: 창빛이 드는 나무 작업대 왼쪽에는 너무 많이 대고 그어 가운데가 오목하게 닳은 낡은 황동 자와 그 홈 모양 그대로 잘린 종이 조각들이 놓여 있고, 오른쪽 미색 제도지 위에서는 깨끗한 강철 버니어 캘리퍼스가 단조 톱니바퀴와 다듬지 않은 원석을 직접 재고 있다.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

공개된 황동 자 하나를 수만 개의 학습 파이프라인이 매일같이 대고 그으면 가운데 눈금은 결국 오목하게 닳기 마련이다. 벤치마크가 버전을 바꾸는 일은 닳아버린 눈금을 새로 파는 작업이고, 실제 소프트웨어를 만드는 사람에게 리더보드는 후보를 두세 개로 줄여주는 돋보기일 뿐이다. 마지막에 믿을 숫자는 언제나 내 책상 위 실제 부품에 직접 캘리퍼스를 대어 잰 눈금이다. 함께 읽기: [모델 순위는 믿을 만한가?](/ko/blog/llm-benchmark-rankings-contamination/) 및 [모델이 정말 멍청해졌을까?](/ko/blog/did-the-model-get-dumber/).
