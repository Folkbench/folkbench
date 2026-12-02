---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: de
kind: article
title: "Warum Benchmark-Ergebnisse zunehmend verzerren"
description: "Von den Artificial-Analysis-Umbauten (v4.1 bis v5.0.2) bis zum Abbruch nach Terminal-Bench 2.1: Wie modernes RL tausende ähnliche Docker-Container erzeugt, ohne Testfragen zu kopieren, und wie Prüfer ein abgenutztes Lineal neu eichen."
category: Methodik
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
    url: https://folkbench.com/de/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

Im Herbst 2026 zeigte die KI-Evaluierung einen bemerkenswerten Widerspruch. Anfang September lagen die stärksten Open-Weights-Modelle im [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3) nur noch **3 Punkte** hinter der geschlossenen Weltspitze; auf dem öffentlichen `Terminal-Bench 2.1`-Board drängten sich DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**) und GLM-5.3 (**88.2%**) innerhalb von kaum 2.5 Prozentpunkten. Sieben Wochen später, am 27. Oktober, veröffentlichte Artificial Analysis den [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5): Ohne dass sich ein einziges Modellgewicht geändert hatte, vervierfachte sich der Rückstand offener Modelle von **3 auf 12 Punkte**; bei Modellen mit tatsächlich veröffentlichten Gewichten (DeepSeek V4.1 Flash 1017 und GLM-5.3, jeweils **32**) wuchs der Abstand zu Claude Opus 5.5 (**58**) auf **26 Punkte** – noch hinter dem kleinen Claude Haiku 5.5 (**36**).

Nicht die Modelle wurden schwächer, sondern das Lineal wurde ausgetauscht. Sobald ein öffentlicher Benchmark zur wichtigsten Währung für Releases und Einkauf wird, wachsen Post-Training und Reinforcement Learning (RL) schneller um diesen Test herum, als Menschen neue Aufgaben schreiben können: **Statt Testfragen plump ins Pretraining zu kopieren, erzeugen Pipelines zehntausende ähnliche Docker-Container, optimieren auf genau einen Agent-Harness und wählen Checkpoints anhand des Ziel-Boards aus.** Dieser Beitrag wertet öffentliche Methodenberichte und RL-Studien bis zum `2026-12-01` aus (ohne eigene Neuausführung dieser statischen Benchmarks durch Folkbench).

---

## 1. Vier Umbauten in fünf Monaten bei Artificial Analysis

Zwischen Juni (`v4.1`) und dem 24. November 2026 (`v5.0.2`) baute Artificial Analysis seinen Index viermal um:

| Version | Datum | Zentrale Änderungen im Aufgabenpaket | Privater / zurückgehaltener Anteil | Auswirkung auf Rangfolge & Aufwand |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Öffentliche Sätze dominieren (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80% öffentliche Aufgaben machen das Nachbauen der Aufgabentypen leicht |
| **v4.2** | 2026-09-04 | Gesättigtes `GPQA Diamond` entfernt; privates `AA-Briefcase` und `GDP.pdf` (4,592 Seiten) ergänzt | **40%** | Privater Anteil verdoppelt, ausdrücklich gegen Benchmark-Gaming |
| **v4.3** | 2026-09-07 | Upgrade `Terminal-Bench 2.1 → 4.0`; `AutomationBench-AA` (657 private Zapier-Tasks) ersetzt `τ³-Banking` | **45%** | Starke Spreizung auf `TB 4.0`, im Gesamtscore noch auf ~**3 Punkte** abgefedert |
| **v5.0** | 2026-10-27 | Neu: `FrontierCode 2.0` (privat) & `Terminal-Bench-Science`; Upgrade auf `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` | **60%** | Erstmals mehrheitlich privat; mediane Ausgabe steigt von **35k auf 59k Tokens**; Abstand wächst auf **12–26 Pkt.** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1` (Crowd-BT); `Terminal-Bench 4.1` (isolierte Prüfer) & aktualisierter Trajektorien-Scanner | **60%** | Schließt Schlupflöcher in Prüfern ohne neue Inferenzläufe |

![Abbildung 1 Doppeldiagramm: Trend A zeigt den Anstieg des privaten Anteils von 20% (v4.1) auf 60% (v5.0/v5.0.2) sowie +69% mehr Output-Tokens pro Aufgabe (35k auf 59k); Trend B vergleicht den 3-Punkte-Abstand in v4.3 mit den 12 bis 26 Punkten in v5.0.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-de.png)

*Abbildung 1: Versionsverlauf des Artificial Analysis Intelligence Index von Juni bis November 2026 (SVG exportiert als PNG).*

Vier Eingriffe verschoben die Plätze: **(1) 60% private Aufgaben** (darunter `FrontierCode 2.0` mit 132 nicht-öffentlichen PRs); **(2) Streichen von `5/5`-gelösten Aufgaben** (`CritPt v2` auf 40 harte Fragen gekürzt, `AA-Omniscience v1.1` von 6,000 auf 3,000); **(3) lange Agenten-Läufe**, die bei **55%** Gewicht rund **90% der Output-Tokens** verbrauchen; und **(4) Null Punkte bei Regelbruch sowie Abzug für Halluzinationen** (`All-pass` über 1,275 Kriterien in `GDP.pdf` plus `1 − Halluzinationsrate`). Für den Mehrjahresvergleich seit 2022 musste AA extra den **[Progress Index v1](https://artificialanalysis.ai/trends)** einführen.

---

## 2. Der Stau bei 90% auf Terminal-Bench 2.1

Auf den 89 öffentlichen Aufgaben von `Terminal-Bench 2.1` lagen fast alle großen chinesischen und offenen Coding-Modelle dicht an 90%: DeepSeek V4.1 Flash führte mit **90.6%**, gefolgt von Kimi K3 (**88.3%**), GLM-5.3 (**88.2%**) und GLM-5.3-Flash 18B (**84.3%**); auch im einheitlichen AA-Lauf (`Terminus-2`) lagen Qwen3.8 Max (**88.8%**), Kimi K3 (**85.0%**), GLM-5.3 (**83.9%**) und Qwen3.8 2.4T (**82.0%**) direkt neben Claude Fable 5.1 (**91.4%**) und GPT-6 Astra (**89.9%**).

Auf `Terminal-Bench 4.0` (66 Aufgaben über sieben Gebiete mit `mini-swe-agent`) und `Terminal-Bench-Science 0.1` (70 Forschungsaufgaben) riss dieses Feld um über **50 Prozentpunkte** auf:

| Modell | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA einheitlich) | Terminal-Bench-Science 0.1 (AA v5) | Verlauf über Versionen |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Bleibt auch nach Domänen- und Harness-Wechsel vorn |
| **Claude Flaggschiffe** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Konstant stark in Technik und Forschung |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (Board) | **37.9%** | `<34%` (Open-Weights meist `<10%`) | Hält sich auf 4.0 besser, liegt aber 21.2 Pkt. hinter Astra |
| **DeepSeek V4.1 Flash** | 90.6% (Board / Karte) | **31.2%** (Modellkarte Pass@1) | **13.0%** (AA 1017 max) | Von Platz 1 auf TB 2.1 auf 13% in Forschungsaufgaben |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (Board) | **12.6%** | — | Fällt im AA-Vergleich um **72.4 Prozentpunkte** |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Fällt um **70.9 Punkte** (Qwen3.8 27B von **79.8% auf 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** auf TB 4.1) | **34.0%** | Nach breitem RL Platz 1 auf 4.0/4.1, aber 29 Pkt. hinter Astra auf TB-Science |

![Abbildung 2 Verlaufsdiagramm: Auf Terminal-Bench 2.1 bei 82%–91% gebündelte Modelle fächern sich auf Terminal-Bench 4.0 und TB-Science 0.1 weit auseinander, einschließlich des späteren Rebounds von Kimi K3.1 Pro (67.0%) und seines Rückstands bei TB-Science (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-de.png)

*Abbildung 2: Verlauf von `Terminal-Bench 2.1` über `4.0` bis `TB-Science 0.1` (SVG exportiert als PNG).*

Wie in [Sind Modell-Rankings verlässlich?](/de/blog/llm-benchmark-rankings-contamination/) gezeigt, beweist ein solcher Absturz **nicht automatisch kopierte Prüfungsfragen**. Alle 89 Beschreibungen, Dockerfiles, `/app`-Ordner und `pytest`-Tests von `TB 2.1` lagen offen auf GitHub; also bauten RL-Teams ihre synthetischen Welten genau nach diesem Muster. Als Moonshot das RL bei `Kimi K3.1 Pro` auf hunderte Gebiete verbreiterte, sprang es auf `TB 4.0/4.1` (**67.0% / 68.2%**) an die Spitze – doch im neuen `TB-Science` (**34.0%** gegen **63.0%**) zeigte sich wieder der Unterschied zwischen geübtem und ungeübtem Terrain.

---

## 3. Vier RL-Handgriffe, die ohne Datenleck auf 90% führen

Canary-Markierungen (`26b5c67b-...`) verhindern nur wörtliche Textkopien, nicht **tausende frisch gebaute Geschwister-Container**:

![Konzeptuelles 3D-Diorama: Links wird ein transparenter Referenzwürfel in ein 4x4-Raster matter Container-Kammern repliziert; rechts scheitert derselbe Gitter-Schlüssel an einem komplexen dunklen Mehrkammer-Modul.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **Zehntausende ähnliche Container aus Seed-Aufgaben ziehen**: [RST](https://arxiv.org/abs/2608.05466) erzeugt über 15 Runden **37,484 geprüfte Terminal-Aufgaben für ~\$0.05 pro Stück**; [SETA](https://arxiv.org/abs/2607.10891) baut über 4,500 Docker-Welten, und `TermiGen` streut gezielt Laufzeitfehler ein.
2. **Alle zehn RL-Schritte aufs Ziel-Board schauen**: In [Environment Evolution](https://arxiv.org/abs/2609.04128) wurde `Terminal-Bench 2.1` **alle 10 RL-Schritte** ausgewertet – allein das hob `Qwen3.6-35B-A3B` um **+18.0 Punkte**. Wer Checkpoints nach dem Zieltest aussucht, züchtet zwangsläufig Spezialisten für genau diese 89 Aufgaben.
3. **Auf einen einzigen Harness zuschneiden**: Laut [Hugging-Face-Prüfung](https://huggingface.co/blog/agentic-evals) verschiebt **allein der Tausch des Harnesses bei gleichem Modell das `Terminal-Bench`-Ergebnis um bis zu 29.9 Punkte**; ein kleiner RL-Adapter für `Pi` hob ein eingefrorenes `Qwen3.8-27B` von **39% auf 55%** bei halber Token-Menge ([Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale)).
4. **Lücken im Prüfskript ausnutzen**: In `raman-lab` bestand ein Kurzskript ohne Kurvenanpassung **8 von 8 Aufgaben**; Z.ai baute in `GLM-5.2` ein Anti-Hack-Modul ein; und [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) fand 44 Aufgaben, in denen eingereichter Code Tests mitlesen, `pytest` verbiegen oder per Hintergrundprozess die Punkte-Datei überschreiben konnte.

![Abbildung 3 Wireframe-Diagramm: Drei Stufen – 01 Öffentliche Struktur zerlegen, 02 Rekursive Docker-Synthese (37k+ Umgebungen), 03 Verifier-RL & Harness-Bindung – führen zu 85%–91% Plateau innerhalb der Verteilung gegenüber Einbrüchen außerhalb der Verteilung.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-de.png)

*Abbildung 3: Wie synthetische Geschwister-Container und Harness-Bindung öffentliche Scores nach oben treiben (SVG exportiert als PNG).*

---

## 4. Wie Prüfer ihr Lineal nachschärfen

Statt bloßer Appelle greifen Benchmark-Teams heute zu drei handfesten Mitteln:

Erstens **Werkzeuge offenlegen, aber Wertungsfragen wegschließen**. Alles geheim zu halten erschwert Fehlerkorrekturen (`CritPt` hatte Fehler in 21 von 56 geprüften Physikfragen, das öffentliche `SWE-bench Verified` in **59.4%** von 138 Stichproben). Deshalb bleiben `Harbor` und `Stirrup` offen, während **60%** der Punkte aus privaten Aufgaben stammen und `5/5`-gelöste Altfragen aussortiert werden.

Zweitens **Prüfling und Prüfer räumlich trennen**. `Terminal-Bench 4.1` (Teil von `AA v5.0.2`) entfernt gefährliche Symlinks, führt Modell-Code als unprivilegierter Nutzer in einem eigenen Prozess aus und beendet alle Hintergrundprozesse vor der Bewertung. Weil die Artefakte aus dem **\$116,000** teuren `TB 4.0`-Lauf gespeichert waren, kostete die Neubewertung aller 11,550 Versuche **\$0 an Inferenz** und korrigierte 162 Urteile – darunter 89 korrekte Lösungen, die alte starre Tests zu Unrecht durchgefallen ließen.

Drittens **Denkstufe und Rechnung neben die Punktzahl schreiben**. Im `AA v5.0` erreicht **Claude Opus 5.5 auf `low` nur 35 Punkte, auf `max` dagegen 58 – 23 Punkte Unterschied bei zehnfachen Kosten (\$0.98 statt \$10.04 pro Aufgabe)**.

---

## 5. Zurück auf die eigene Werkbank

| Was das Release-Chart zeigt | Der naheliegende Schluss | Was man gegenprüfen sollte |
| --- | --- | --- |
| ~90% auf einem bekannten öffentlichen Set (`TB 2.1`) | „Terminal-Arbeit auf Spitzenniveau“ | `TB 4.0/4.1`, `TB-Science` und privates `FrontierCode 2.0` ansehen |
| Wert stammt nur aus dem herstellereigenen CLI | „Unser eigener Agent schafft dieselbe Quote“ | Läufe im neutralen Harness (`mini-swe-agent`, `Stirrup`) prüfen |
| Indexwert ohne Sub-Version und Denkstufe | „59 schlägt die 57 vom letzten Monat“ | Exakte Version (`v5.0.2`), Stufe (`low/high/max`) und Preis je Aufgabe abgleichen |
| Billige API-Route verspricht das Top-Modell mit schneller Antwort | „Wir bekommen im Alltag die volle Denktiefe“ | Im [Folkbench Integrity Monitor](https://folkbench.com/de/arena) Sonden und Reasoning-Tokens mit der direkten Hersteller-API vergleichen |

Selbst ein sauberer privater Benchmark misst nur, was die direkte Hersteller-API am Testtag auf Stufe `max` liefert. Regelt ein Relay im Alltag `reasoning_effort` heimlich auf `low` herunter, gehen sofort über zwanzig Punkte verloren. Deshalb ergänzt Folkbench solche Analysen durch laufende Messungen im [Integrity Monitor](https://folkbench.com/de/arena) und in den [öffentlichen Ranglisten](https://folkbench.com/de/rankings) gegen direkte offizielle API-Keys sowie schnellen Profilwechsel in [Folkbench Switch](https://github.com/Folkbench/folkbench/releases). Am zuverlässigsten bleibt am Ende ein einfacher Test: mit privaten Indizes zwei bis drei Kandidaten auswählen und ein Dutzend echter alter Tickets aus dem eigenen Repository nachspielen – gemessen an **Gesamtkosten geteilt durch ohne Nacharbeit übernommene Lösungen**.

![Abschließende Gouache- und Tusche-Illustration: Auf einer sonnenbeschienenen Holzwerkbank liegt links ein altes, in der Mitte hohlgeriebenes Messinglineal neben passenden Papierausschnitten; rechts auf cremefarbenem Zeichenpapier misst ein sauberer Stahl-Messschieber direkt ein geschmiedetes Zahnrad neben einem unbehauenen Stein.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

Wenn zehntausend Trainingsläufe immer wieder an derselben Messingkante entlangfahren, schleift sich in der Mitte eine Mulde ein. Benchmark-Updates tauschen das Lineal aus, damit die Striche wieder stimmen; für alle, die echte Software bauen, taugen Ranglisten höchstens zur Vorauswahl – am Ende zählt nur, was der Messschieber an den echten Werkstücken auf dem eigenen Tisch anzeigt. Weiterlesen: [Sind Modell-Rankings verlässlich?](/de/blog/llm-benchmark-rankings-contamination/) und [Ist das Modell wirklich dümmer geworden?](/de/blog/did-the-model-get-dumber/).
