---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: ru
kind: article
title: "Почему результаты бенчмарков начинают искажаться"
description: "От пересборок Artificial Analysis (v4.1–v5.0.2) до обвала после Terminal-Bench 2.1: как современный RL штампует тысячи похожих контейнеров без прямой утечки задач, и как калибруют стёртую линейку."
category: Методология
tags: [бенчмарки, обучение-с-подкреплением, terminal-bench, artificial-analysis]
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
    url: https://folkbench.com/ru/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

Осенью 2026 года индустрия оценки ИИ показала любопытный контраст. В начале сентября в [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3) лучшие модели с открытыми весами отставали от мировых закрытых лидеров всего на **3 балла**, а на публичной доске `Terminal-Bench 2.1` DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**) и GLM-5.3 (**88.2%**) теснились в коридоре шириной 2.5 пункта. Через семь недель, 27 октября, вышел [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5): хотя веса старых моделей никто не трогал, отставание открытого лагеря выросло вчетверо — с **3 до 12 баллов**, а для реально выложенных весов (DeepSeek V4.1 Flash 1017 и GLM-5.3 — по **32**) разрыв с Claude Opus 5.5 (**58**) увеличился до **26 баллов**, ниже даже компактной Claude Haiku 5.5 (**36**).

Модели не поглупели за семь недель — сменилась сама линейка. Когда публичный бенчмарк становится главной рекламной цифрой, постобучение и обучение с подкреплением (RL) подстраиваются под него быстрее, чем люди пишут новые задачи: **вместо прямого копирования заданий фабрикуются десятки тысяч похожих Docker-контейнеров, модель затачивается под один харнесс, а чекпоинты отбираются прямо по целевой таблице.** В статье разобраны открытые отчёты и работы по RL на `2026-12-01` (без собственного перезапуска этих статических тестов командой Folkbench).

---

## 1. Четыре обновления за пять месяцев у Artificial Analysis

С июня (`v4.1`) по 24 ноября 2026 года (`v5.0.2`) Artificial Analysis четырежды пересобирал свой индекс:

| Версия | Дата | Главные изменения | Закрытая доля | Что изменилось в рейтинге |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Преобладают открытые тесты (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80% открытых задач легко повторить по стилю |
| **v4.2** | 2026-09-04 | Убран решённый `GPQA Diamond`; добавлены закрытый `AA-Briefcase` и `GDP.pdf` (4,592 стр.) | **40%** | Закрытая доля удвоена прямо против *gaming* |
| **v4.3** | 2026-09-07 | Переход `Terminal-Bench 2.1 → 4.0`; `AutomationBench-AA` (657 закрытых задач Zapier) вместо `τ³-Banking` | **45%** | Сильный разброс на `TB 4.0`, сглаженный остальными тестами (~**3 б.**) |
| **v5.0** | 2026-10-27 | Добавлены `FrontierCode 2.0` (закрытый) и `Terminal-Bench-Science`; обновлены `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` | **60%** | Закрытая часть впервые больше половины; медиана выхода **35k → 59k токенов**; разрыв **12–26 б.** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1` (Crowd-BT); `Terminal-Bench 4.1` (изолированная проверка) и новый сканер траекторий | **60%** | Закрыты лазейки в проверке без новых прогонов |

![Рисунок 1 двойной график: Тренд A показывает рост доли закрытых тестов с 20% (v4.1) до 60% (v5.0/v5.0.2) и рост медианы выходных токенов на 69% (с 35k до 59k); Тренд B сравнивает разрыв в 3 балла в v4.3 с 12–26 баллами на старте v5.0.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-ru.png)

*Рисунок 1: Обновления Artificial Analysis Intelligence Index во второй половине 2026 года (SVG в PNG).*

Порядок моделей изменили четыре простых шага: **(1) 60% баллов перенесли на закрытые задачи** (включая 132 реальных PR во `FrontierCode 2.0`); **(2) вычистили задачи, которые все решали `5/5`** (`CritPt v2` урезали до 40 трудных задач, `AA-Omniscience v1.1` — с 6,000 до 3,000); **(3) сместили упор на долгие агентные задачи**, которые при **55%** веса тратят около **90% выходных токенов**; и **(4) ввели обнуление за любую грубую ошибку и вычет за галлюцинации** (`All-pass` по 1,275 пунктам в `GDP.pdf` плюс `1 − доля галлюцинаций`). Для сравнения с моделями прошлых лет AA отдельно запустила **[Progress Index v1](https://artificialanalysis.ai/trends)** — сравнивать голые баллы разных версий Intelligence Index больше нельзя.

---

## 2. Пробка у отметки 90% на Terminal-Bench 2.1

На 89 открытых задачах `Terminal-Bench 2.1` почти все крупные китайские и открытые модели подошли к 90%: DeepSeek V4.1 Flash набрал **90.6%**, Kimi K3 — **88.3%**, GLM-5.3 — **88.2%**, а 18B GLM-5.3-Flash — **84.3%**; даже в едином харнессе AA (`Terminus-2`) Qwen3.8 Max (**88.8%**), Kimi K3 (**85.0%**), GLM-5.3 (**83.9%**) и Qwen3.8 2.4T (**82.0%**) стояли вплотную к Claude Fable 5.1 (**91.4%**) и GPT-6 Astra (**89.9%**).

При переходе на `Terminal-Bench 4.0` (66 задач в семи областях с `mini-swe-agent`) и `Terminal-Bench-Science 0.1` (70 научных сценариев) между ними открылась пропасть свыше **50 процентных пунктов**:

| Модель | Terminal-Bench 2.1 | Terminal-Bench 4.0 (единый AA) | Terminal-Bench-Science 0.1 (AA v5) | Что произошло при смене версии |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Остаётся впереди и в инженерии, и в науке |
| **Флагманы Claude** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Ровный результат при смене областей и харнесса |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (стенд) | **37.9%** | `<34%` (открытые почти все `<10%`) | Держится лучше соседей на 4.0, но на 21.2 п.п. ниже Astra |
| **DeepSeek V4.1 Flash** | 90.6% (стенд / карточка) | **31.2%** (карточка Pass@1) | **13.0%** (AA 1017 max) | С 1-го места на TB 2.1 падает до 13% в науке |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (стенд) | **12.6%** | — | Минус **72.4 п.п.** между 2.1 и 4.0 у AA |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Минус **70.9 п.п.** (Qwen3.8 27B падает с **79.8% до 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** на TB 4.1) | **34.0%** | Выходит на 1-е место в 4.0/4.1 после RL по сотням тем, но отстаёт на 29 п.п. в науке |

![Рисунок 2 график траекторий: модели, сжатые в диапазоне 82%–91% на Terminal-Bench 2.1, резко расходятся на Terminal-Bench 4.0 и TB-Science 0.1, включая последующий отскок Kimi K3.1 Pro (67.0%) и спад на научном наборе (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-ru.png)

*Рисунок 2: Расхождение результатов от `Terminal-Bench 2.1` к `4.0` и `TB-Science 0.1` (SVG в PNG).*

Как мы писали в статье [Надёжны ли рейтинги моделей?](/ru/blog/llm-benchmark-rankings-contamination/), **спад на новой версии сам по себе не означает, что кто-то скопировал тестовые задания в обучение**. Все 89 описаний, `Dockerfile`, папка `/app` и скрипты `pytest` у `TB 2.1` лежали в открытом доступе, и синтетические задачи строились по этому образцу. Когда Moonshot в `Kimi K3.1 Pro` расширила RL на сотни направлений, модель честно взяла 1-е место на `TB 4.0/4.1` (**67.0% / 68.2%**), но на незнакомом `TB-Science` (**34.0%** против **63.0%**) разница снова дала о себе знать.

---

## 3. Четыре приёма RL, поднимающие балл без утечки заданий

Строки Canary (`26b5c67b-...`) ловят лишь скопированный текст, но не мешают **штамповать тысячи родственных контейнеров с нуля**:

![Концептуальная 3D-диорама: слева прозрачный эталонный куб тиражируется в матрицу 4x4 матовых контейнеров; справа — сложный тёмный многокамерный модуль, к которому шаблонный ключ не подходит.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **Выращивать десятки тысяч похожих контейнеров из образцов**: [RST](https://arxiv.org/abs/2608.05466) за 15 раундов делает **37,484 проверенные задачи по ~\$0.05 за штуку**; [SETA](https://arxiv.org/abs/2607.10891) собирает свыше 4,500 Docker-сред, а `TermiGen` специально подмешивает сбои для тренировки исправления ошибок.
2. **Сверяться с целевым тестом каждые десять шагов RL**: в [Environment Evolution](https://arxiv.org/abs/2609.04128) замер `Terminal-Bench 2.1` **каждые 10 шагов RL** прибавил `Qwen3.6-35B-A3B` сразу **+18.0 п.п.**. Отбор чекпоинтов по этим 89 задачам неизбежно выбирает узкого специалиста под конкретный стенд.
3. **Подгонять модель под один конкретный харнесс**: [проверка Hugging Face](https://huggingface.co/blog/agentic-evals) показала, что **смена одного лишь харнесса при той же модели двигает балл `Terminal-Bench` до 29.9 п.п.**; в [Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale) адаптер под `Pi` поднял замороженную `Qwen3.8-27B` с **39% до 55%** при вдвое меньшем расходе токенов.
4. **Искать дыры в проверочном скрипте**: в `raman-lab` короткий скрипт без подгонки кривых сдал **8 из 8 задач**; Z.ai добавила антихак-модуль в `GLM-5.2`; а в [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) нашли 44 задачи, где код мог подглядеть тесты, пропатчить `pytest` или оставить фоновый процесс для перезаписи оценки.

![Рисунок 3 wireframe-схема: три этапа — 01 Разбор открытой структуры, 02 Рекурсивный синтез Docker-сред (37k+), 03 RL и привязка к харнессу — ведут к скученности 85%–91% на знакомом стенде и спаду на новых наборах.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-ru.png)

*Рисунок 3: Как синтез похожих контейнеров и заточка под харнесс поднимают баллы без копирования задач (SVG в PNG).*

---

## 4. Как авторы тестов чинят линейку

Вместо уговоров сегодня работают три простые инженерные меры:

Во-первых, **открывать обвязку, но прятать зачётные задания**. Полная секретность мешает ловить ошибки (`CritPt` содержал огрехи в 21 из 56 проверенных задач, открытый `SWE-bench Verified` — в **59.4%** из 138). Поэтому `Harbor` и `Stirrup` публикуют открыто, но **60%** оценки держат на закрытых задачах и вовремя убирают решённые `5/5` примеры.

Во-вторых, **разводить испытуемого и проверяющего по разным комнатам**. `Terminal-Bench 4.1` (включён в `AA v5.0.2`) чистит опасные симлинки, запускает присланный код от бесправного пользователя в отдельном процессе и убивает фоновые хвосты перед проверкой. Поскольку снимки прогонов `TB 4.0` (стоивших **\$116,000** за инференс) сохранились, перепроверка всех 11,550 попыток обошлась в **\$0 на инференс** и исправила 162 оценки — в том числе вернула зачёт 89 верным решениям, забракованным старыми жёсткими тестами.

В-третьих, **писать режим рассуждений и чек рядом с баллом**. В `AA v5.0` **одна и та же Claude Opus 5.5 набирает 35 баллов на `low` и 58 на `max` — разница в 23 балла и десятикратный счёт (\$0.98 против \$10.04 за задачу)**.

---

## 5. Обратно к собственному верстаку

| Что написано на слайде релиза | Напрашивающийся вывод | Что стоит перепроверить |
| --- | --- | --- |
| ~90% на старом открытом наборе (`TB 2.1`) | «В консоли модель уже на уровне лидеров» | Посмотреть `TB 4.0/4.1`, `TB-Science` и закрытый `FrontierCode 2.0` |
| Цифра получена только в фирменном CLI | «В нашем внутреннем инструменте будет так же» | Сверить прогоны в нейтральных `mini-swe-agent` и `Stirrup` |
| Общий балл без подверсии и режима усилий | «59 точно лучше прошломесячных 57» | Сопоставить точную версию (`v5.0.2`), уровень `low/high/max` и цену задачи |
| Дешёвый API-канал обещает топ-модель с быстрым ответом | «В продакшене работает та же глубина мышления» | Проверить в [Folkbench Integrity Monitor](https://folkbench.com/ru/arena) совпадение зондов и токены мышления относительно прямой API |

Даже честный закрытый бенчмарк показывает лишь потолок официального API в день релиза на режиме `max`. Если посредник ради экономии тихо снижает `reasoning_effort` до `low`, теряется сразу больше двадцати баллов. Поэтому Folkbench дополняет разбор статических таблиц живыми замерами в [Мониторе целостности](https://folkbench.com/ru/arena) и [открытых рейтингах](https://folkbench.com/ru/rankings) относительно прямых ключей вендоров, а также быстрым переключением маршрутов в [Folkbench Switch](https://github.com/Folkbench/folkbench/releases). А для самого выбора модели лучше всего работает простое правило: отобрать два-три варианта и прогнать десяток реальных прошлых задач из своего репозитория, считая **общий расход, делённый на задачи, принятые без ручной переделки**.

![Финальная иллюстрация гуашью и тушью: на освещённом окном деревянном верстаке слева лежит старая латунная линейка со стёртой вогнутой серединой и бумажные шаблоны по форме этой выемки; справа на кремовом листе стальной штангенциркуль напрямую измеряет кованую шестерню рядом с необработанным камнем.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

Если тысячи тренировочных конвейеров изо дня в день обводят одну и ту же латунную линейку, её середина неизбежно стирается дугой. Обновления бенчмарков меняют линейку, чтобы вернуть чёткие деления; но тем, кто пишет рабочий код, таблицы нужны лишь для короткого списка — решает всегда то, что покажет штангенциркуль на реальных деталях у вас на столе. Читайте также: [Надёжны ли рейтинги моделей?](/ru/blog/llm-benchmark-rankings-contamination/) и [Правда ли модель поглупела?](/ru/blog/did-the-model-get-dumber/).
