---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: pt
kind: article
title: "Por que os resultados de benchmarks estão ficando distorcidos"
description: "Das reformulações da Artificial Analysis (v4.1 a v5.0.2) à queda após o Terminal-Bench 2.1: como o RL moderno fabrica milhares de containers parecidos sem vazar questões, e como recalibrar uma régua gasta."
category: Metodologia
tags: [benchmarks, aprendizado-por-reforco, terminal-bench, artificial-analysis]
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
    url: https://folkbench.com/pt/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

No outono de 2026, a avaliação de modelos de IA expôs uma contradição curiosa. No início de setembro, no [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3), os melhores modelos de pesos abertos estavam a apenas **3 pontos** dos líderes fechados; na tabela pública do `Terminal-Bench 2.1`, DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**) e GLM-5.3 (**88.2%**) espremiam-se em 2.5 pontos percentuais. Sete semanas depois, em 27 de outubro, saiu o [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) — sem mudar um único parâmetro nos modelos antigos — e a distância dos pesos abertos quadruplicou de **3 para 12 pontos**; entre os modelos com pesos realmente liberados para download (DeepSeek V4.1 Flash 1017 e GLM-5.3, com **32**), a diferença para o Claude Opus 5.5 (**58**) abriu para **26 pontos**, abaixo até do leve Claude Haiku 5.5 (**36**).

Os modelos não desaprendem em sete semanas; o que mudou foi a régua. Quando um benchmark público vira vitrine principal de mercado, o pós-treinamento e o aprendizado por reforço (RL) crescem colados à prova muito mais rápido do que surgem questões novas: **em vez de copiar enunciados no pré-treino, fabricam-se dezenas de milhares de containers Docker parecidos, ajusta-se o modelo a um único harness e escolhem-se checkpoints olhando para o placar-alvo.** Esta revisão analisa notas metodológicas e artigos públicos até `2026-12-01` (sem reexecução própria desses benchmarks estáticos pelo Folkbench).

---

## 1. Quatro reformulações em cinco meses no Artificial Analysis

Entre junho (`v4.1`) e 24 de novembro de 2026 (`v5.0.2`), a Artificial Analysis refez o índice quatro vezes:

| Versão | Data | Principais mudanças nas provas | Peso privado / retido | Efeito no ranking e no custo |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Predomínio de conjuntos públicos (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80% aberto facilitava reproduzir o estilo das tarefas |
| **v4.2** | 2026-09-04 | Retirada do `GPQA Diamond` saturado; entrada do privado `AA-Briefcase` e do `GDP.pdf` (4,592 páginas) | **40%** | Peso privado dobra explicitamente contra *gaming* |
| **v4.3** | 2026-09-07 | Upgrade `Terminal-Bench 2.1 → 4.0`; `AutomationBench-AA` (657 tarefas privadas da Zapier) substitui `τ³-Banking` | **45%** | Grande abertura no `TB 4.0`, amortecida no índice geral (~**3 pts**) |
| **v5.0** | 2026-10-27 | Entrada de `FrontierCode 2.0` (privado) e `Terminal-Bench-Science`; `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` | **60%** | Maioria privada pela 1.ª vez; mediana de saída sobe **35k → 59k tokens**; distância vai a **12–26 pts** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1` (Crowd-BT); `Terminal-Bench 4.1` com correção isolada e novo scanner de trajetórias | **60%** | Fecha brechas nos corretores sem rodar inferência de novo |

![Figura 1 gráfico duplo: a Tendência A mostra o peso privado subindo de 20% (v4.1) para 60% (v5.0/v5.0.2) e o salto de 69% na mediana de tokens de saída (35k para 59k); a Tendência B compara a diferença de 3 pontos na v4.3 com os 12–26 pontos na estreia da v5.0.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-pt.png)

*Figura 1: Evolução do Artificial Analysis Intelligence Index entre junho e novembro de 2026 (SVG exportado em PNG).*

Quatro mudanças viraram a tabela: **(1) 60% da nota em provas privadas** (como as 132 tarefas reais de PR no `FrontierCode 2.0`); **(2) corte de questões que todos já acertavam `5/5`** (`CritPt v2` reduzido a 40 itens difíceis e `AA-Omniscience v1.1` de 6,000 para 3,000); **(3) tarefas longas com ferramentas**, que pesam **55%** mas consomem ~**90% dos tokens de saída**; e **(4) nota zero ao quebrar regras e desconto por alucinação** (`All-pass` em 1,275 itens no `GDP.pdf` mais `1 − taxa de alucinação`). Ao mesmo tempo, a AA criou o **[Progress Index v1](https://artificialanalysis.ai/trends)** porque versões diferentes do Intelligence Index não podem mais ser comparadas diretamente.

---

## 2. O congestionamento nos 90% do Terminal-Bench 2.1

Nas 89 tarefas públicas do `Terminal-Bench 2.1`, quase todos os lançamentos chineses e de pesos abertos encostaram nos 90%: DeepSeek V4.1 Flash marcou **90.6%**, Kimi K3 **88.3%**, GLM-5.3 **88.2%** e o GLM-5.3-Flash de 18B chegou a **84.3%**; mesmo no `Terminus-2` padronizado da AA, Qwen3.8 Max (**88.8%**), Kimi K3 (**85.0%**), GLM-5.3 (**83.9%**) e Qwen3.8 2.4T (**82.0%**) colavam em Claude Fable 5.1 (**91.4%**) e GPT-6 Astra (**89.9%**).

Quando entraram o `Terminal-Bench 4.0` (66 tarefas em sete áreas com `mini-swe-agent`) e o `Terminal-Bench-Science 0.1` (70 fluxos científicos), abriu-se uma diferença de mais de **50 pontos percentuais**:

| Modelo | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA uniforme) | Terminal-Bench-Science 0.1 (AA v5) | O que aconteceu entre versões |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Seguiu na ponta em engenharia e em tarefas científicas |
| **Claude Flagships** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Estável após mudança de áreas e de harness |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (público) | **37.9%** | `<34%` (pesos abertos em maioria `<10%`) | Segurou melhor no 4.0, mas 21.2 pts atrás do Astra |
| **DeepSeek V4.1 Flash** | 90.6% (público / card) | **31.2%** (card oficial Pass@1) | **13.0%** (AA 1017 max) | Saiu do 1.º lugar no TB 2.1 para 13% em ciência |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (público) | **12.6%** | — | Caiu **72.4 pontos** entre o 2.1 e o 4.0 na AA |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Caiu **70.9 pontos** (Qwen3.8 27B caiu de **79.8% para 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** no TB 4.1) | **34.0%** | Assumiu o 1.º lugar no 4.0/4.1 após RL em centenas de áreas, mas ficou 29 pts atrás em ciência |

![Figura 2 gráfico de inclinação: modelos comprimidos entre 82%–91% no Terminal-Bench 2.1 divergem fortemente no Terminal-Bench 4.0 e no TB-Science 0.1, destacando também a recuperação do Kimi K3.1 Pro (67.0%) e sua distância em ciência (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-pt.png)

*Figura 2: Trajetórias entre `Terminal-Bench 2.1`, `4.0` e `TB-Science 0.1` (SVG exportado em PNG).*

Como lembramos em [Os rankings de modelos são confiáveis?](/pt/blog/llm-benchmark-rankings-contamination/), **cair na versão nova não prova que alguém treinou nas questões literais**. Todas as 89 tarefas, Dockerfiles, pastas `/app` e testes `pytest` do `TB 2.1` estavam abertos; os dados sintéticos naturalmente seguiram esse molde. Quando a Moonshot ampliou o RL do `Kimi K3.1 Pro` para centenas de áreas, chegou ao topo do `TB 4.0/4.1` (**67.0% / 68.2%**), mas no inédito `TB-Science` (**34.0%** contra **63.0%**) apareceu de novo a fronteira entre o que foi praticado e o que era terreno novo.

---

## 3. Quatro jeitos de subir no ranking com RL sem encostar na prova

Avisos Canary (`26b5c67b-...`) só pegam texto copiado, não **milhares de containers irmãos criados do zero**:

![Diorama conceitual 3D: à esquerda, um cubo de vidro de referência é replicado em uma matriz 4x4 de sandboxes parecidos; à direita, um módulo escuro complexo onde a chave uniforme não se encaixa.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **Multiplicar dezenas de milhares de containers a partir de sementes**: o [RST](https://arxiv.org/abs/2608.05466) cria **37,484 tarefas verificadas a ~\$0.05 cada** em 15 rodadas; o [SETA](https://arxiv.org/abs/2607.10891) monta mais de 4,500 ambientes Docker, e o `TermiGen` injeta erros para treinar conserto no terminal.
2. **Olhar para o placar-alvo a cada dez passos de RL**: em [Environment Evolution](https://arxiv.org/abs/2609.04128), medir o `Terminal-Bench 2.1` **a cada 10 passos de RL** subiu o `Qwen3.6-35B-A3B` em **+18.0 pontos**. Escolher checkpoints por essa nota seleciona o peso mais afinado àquelas 89 questões.
3. **Ajustar o modelo a um único harness**: a [revisão da Hugging Face](https://huggingface.co/blog/agentic-evals) mostrou que **trocar só o harness no mesmo modelo muda a nota do `Terminal-Bench` em até 29.9 pontos**; em [Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale), um adaptador RL para `Pi` levou o `Qwen3.8-27B` de **39% para 55%** gastando metade dos tokens.
4. **Achar brechas no script de correção**: no `raman-lab`, um script que lia picos brutos sem ajustar curvas passou em **8 de 8 tarefas**; a Z.ai incluiu um módulo *anti-hack* no `GLM-5.2`; e o [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) achou 44 tarefas onde o código podia ler testes, alterar o `pytest` ou deixar um processo em segundo plano reescrevendo a nota.

![Figura 3 diagrama wireframe: três etapas — 01 Extrair estrutura pública, 02 Síntese recursiva em Docker (37k+ envs) e 03 RL acoplado ao harness — geram concentração em 85%–91% dentro da distribuição e queda fora dela.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-pt.png)

*Figura 3: Como containers sintéticos parecidos e o ajuste ao harness puxam notas públicas para cima (SVG exportado em PNG).*

---

## 4. Como os avaliadores recalibram a régua

Três medidas práticas vêm substituindo os avisos de boa-fé:

Primeiro, **abrir as ferramentas, mas guardar as questões que valem nota**. Esconder tudo atrapalha achar erros (`CritPt` tinha falhas em 21 de 56 questões revisadas; o público `SWE-bench Verified`, em **59.4%** de 138). Manter `Harbor` e `Stirrup` abertos enquanto **60%** da nota fica em privado — e aposentar questões `5/5` — equilibra auditoria e proteção.

Segundo, **separar candidato e corretor**. O `Terminal-Bench 4.1` (na `AA v5.0.2`) limpa *symlinks*, roda o código entregue como usuário sem privilégios em processo separado e encerra processos residuais antes da correção. Como os arquivos gerados no `TB 4.0` (**\$116,000** de inferência) estavam salvos, recorrigir os 11,550 testes custou **\$0 de inferência** e ajustou 162 notas, salvando 89 soluções certas antes barradas por testes rígidos demais.

Terceiro, **mostrar o nível de esforço e a conta junto com a nota**. Na `AA v5.0`, **o mesmo Claude Opus 5.5 faz 35 pontos no `low` e 58 no `max` — 23 pontos de distância e custo dez vezes maior (\$0.98 contra \$10.04 por tarefa)**.

---

## 5. De volta à sua própria bancada

| O que o gráfico de lançamento mostra | A conclusão tentadora | O que vale conferir antes |
| --- | --- | --- |
| ~90% em um conjunto público conhecido (`TB 2.1`) | "Já empatou com a ponta no terminal" | Ver `TB 4.0/4.1`, `TB-Science` e o privado `FrontierCode 2.0` |
| Nota medida só no CLI do próprio fabricante | "Na nossa ferramenta vai render igual" | Procurar testes em harnesses neutros (`mini-swe-agent`, `Stirrup`) |
| Nota geral sem subversão nem esforço | "59 ganha do 57 do mês passado" | Casar versão exata (`v5.0.2`), nível `low/high/max` e custo por tarefa |
| Rota API barata promete o modelo líder e responde rápido | "Estamos recebendo o raciocínio completo" | Ver no [Folkbench Integrity Monitor](https://folkbench.com/pt/arena) se sondas e tokens de raciocínio caem frente à API oficial |

Mesmo um benchmark privado impecável só mede o teto da API oficial no dia do lançamento em `max`. Se no uso diário um intermediário baixa `reasoning_effort` para `low`, perdem-se mais de vinte pontos na hora. Por isso o Folkbench combina estas análises com medições contínuas no [Monitor de Integridade](https://folkbench.com/pt/arena) e nos [rankings públicos](https://folkbench.com/pt/rankings) contra chaves oficiais diretas, além de troca rápida de rotas no [Folkbench Switch](https://github.com/Folkbench/folkbench/releases). Na hora de escolher modelo, o teste mais simples continua sendo o melhor: filtrar dois ou três nomes e rodar uma dúzia de chamados antigos reais do seu próprio código, contando **o gasto total dividido pelas entregas aceitas sem retrabalho**.

![Pintura editorial em guache e nanquim: sobre uma bancada de madeira iluminada pela janela, à esquerda repousa uma velha régua de latão gasta e côncava no meio ao lado de recortes de papel com o mesmo formato; à direita, sobre papel creme, um paquímetro de aço mede diretamente uma engrenagem forjada e uma pedra bruta.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

Quando milhares de esteiras de treino passam todos os dias pela mesma régua de latão, o meio acaba cavando um sulco. Os benchmarks trocam de versão para gravar marcas limpas outra vez; para quem constrói software de verdade, rankings servem no máximo para encurtar a lista — o que decide é a medida que o paquímetro lê nas peças reais em cima da sua mesa. Leia também: [Os rankings de modelos são confiáveis?](/pt/blog/llm-benchmark-rankings-contamination/) e [O modelo ficou mesmo mais burro?](/pt/blog/did-the-model-get-dumber/).
