---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: fr
kind: article
title: "Pourquoi les résultats des benchmarks se faussent"
description: "Des refontes d'Artificial Analysis (v4.1 à v5.0.2) au décrochage après Terminal-Bench 2.1 : comment le RL moderne fabrique des milliers de conteneurs semblables sans fuite d'énoncés, et comment réétalonner une règle usée."
category: Méthodologie
tags: [benchmarks, apprentissage-par-renforcement, terminal-bench, artificial-analysis]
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
    url: https://folkbench.com/fr/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

À l'automne 2026, l'évaluation des modèles d'IA a offert un contraste frappant. Début septembre, sur l'[Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3), les meilleurs modèles à poids ouverts n'étaient qu'à **3 points** des leaders fermés ; sur `Terminal-Bench 2.1`, DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**) et GLM-5.3 (**88.2%**) se tenaient en moins de 2.5 points. Sept semaines plus tard, le 27 octobre, la sortie de l'[Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) — sans qu'aucun modèle existant n'ait changé d'un seul paramètre — a quadruplé cet écart de **3 à 12 points**, et jusqu'à **26 points** pour les poids réellement téléchargeables (DeepSeek V4.1 Flash 1017 et GLM-5.3 à **32** contre **58** pour Claude Opus 5.5, derrière même Claude Haiku 5.5 à **36**).

Les modèles n'ont pas désappris à raisonner en sept semaines : c'est la règle qui a changé. Dès qu'un benchmark public devient l'argument numéro un des lancements, le post-entraînement et l'apprentissage par renforcement (RL) s'enroulent autour de lui bien plus vite qu'on ne rédige de nouveaux sujets : **plus besoin de copier les questions dans le pré-entraînement, il suffit de générer des dizaines de milliers de conteneurs Docker cousins, de régler le modèle sur un seul harnais et de choisir ses checkpoints en regardant le classement cible.** Cet article fait le point sur les changements méthodologiques et travaux RL publiés jusqu'au `2026-12-01` (sans réexécution propre de ces suites statiques par Folkbench).

---

## 1. Quatre refontes en cinq mois chez Artificial Analysis

Entre juin (`v4.1`) et le 24 novembre 2026 (`v5.0.2`), Artificial Analysis a remanié son indice à quatre reprises :

| Version | Date | Changements principaux | Part privée / retenue | Effet sur le classement et les tokens |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Suites publiques majoritaires (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80% public rendait les types d'exercices faciles à imiter |
| **v4.2** | 2026-09-04 | Retrait de `GPQA Diamond` saturé ; ajout de `AA-Briefcase` (privé) et `GDP.pdf` (4,592 pages) | **40%** | Part privée doublée explicitement contre le *gaming* |
| **v4.3** | 2026-09-07 | Passage `Terminal-Bench 2.1 → 4.0` ; `AutomationBench-AA` (657 tâches Zapier privées) remplace `τ³-Banking` | **45%** | Fort écart sur `TB 4.0`, amorti ailleurs (~**3 pts** au global) |
| **v5.0** | 2026-10-27 | Ajout de `FrontierCode 2.0` (privé) & `Terminal-Bench-Science` ; `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` | **60%** | Majorité privée ; médiane de sortie portée **35k → 59k tokens** ; écart élargi à **12–26 pts** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1` (Crowd-BT) ; `Terminal-Bench 4.1` (notation isolée) et scanner de trajectoires | **60%** | Ferme les failles des correcteurs sans relancer l'inférence |

![Figure 1 double graphique : la Tendance A trace la montée de la part privée de 20% (v4.1) à 60% (v5.0/v5.0.2) et +69% de tokens de sortie par tâche (35k à 59k) ; la Tendance B oppose l'écart de 3 points en v4.3 aux 12–26 points en v5.0.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-fr.png)

*Figure 1 : Évolution de l'Artificial Analysis Intelligence Index de juin à novembre 2026 (SVG exporté en PNG).*

Quatre choix expliquent ce basculement : **(1) 60% de la note sur des sujets privés** (dont les 132 PR réelles de `FrontierCode 2.0`) ; **(2) retrait des questions réussies `5/5` par tout le monde** (`CritPt v2` ramené à 40 questions dures, `AA-Omniscience v1.1` de 6,000 à 3,000) ; **(3) tâches longues avec outils** pesant **55%** mais consommant ~**90% des tokens de sortie** ; et **(4) zéro au moindre accroc et pénalité d'hallucination** (`All-pass` sur 1,275 critères dans `GDP.pdf` plus `1 − taux d'hallucination`). AA a dû lancer à part le **[Progress Index v1](https://artificialanalysis.ai/trends)** car deux versions de l'Intelligence Index ne se comparent plus directement.

---

## 2. L'embouteillage à 90% sur Terminal-Bench 2.1

Sur les 89 tâches publiques de `Terminal-Bench 2.1`, presque tous les modèles chinois et à poids ouverts frôlaient les 90% : DeepSeek V4.1 Flash à **90.6%**, Kimi K3 à **88.3%**, GLM-5.3 à **88.2%** et GLM-5.3-Flash 18B à **84.3%** ; même sous `Terminus-2` chez AA, Qwen3.8 Max (**88.8%**), Kimi K3 (**85.0%**), GLM-5.3 (**83.9%**) et Qwen3.8 2.4T (**82.0%**) serraient de près Claude Fable 5.1 (**91.4%**) et GPT-6 Astra (**89.9%**).

Sur `Terminal-Bench 4.0` (66 tâches en sept domaines sous `mini-swe-agent`) et `Terminal-Bench-Science 0.1` (70 flux scientifiques), les courbes se sont écartées de plus de **50 points** :

| Modèle | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA uniforme) | Terminal-Bench-Science 0.1 (AA v5) | Évolution entre versions |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Reste en tête en ingénierie comme en science |
| **Claude Flagships** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Régulier malgré le changement de domaines et de harnais |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (public) | **37.9%** | `<34%` (poids ouverts souvent `<10%`) | Résiste mieux sur 4.0, mais 21.2 pts derrière Astra |
| **DeepSeek V4.1 Flash** | 90.6% (public / fiche) | **31.2%** (fiche Pass@1) | **13.0%** (AA 1017 max) | Passe du n° 1 public sur 2.1 à 13% en science |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (public) | **12.6%** | — | Perd **72.4 points** entre TB 2.1 et TB 4.0 chez AA |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Perd **70.9 points** (Qwen3.8 27B tombe de **79.8% à 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** sur TB 4.1) | **34.0%** | Passe n° 1 sur 4.0/4.1 après un RL élargi à des centaines de domaines, mais à 29 pts en science |

![Figure 2 graphique de pentes : les modèles groupés entre 82% et 91% sur Terminal-Bench 2.1 divergent fortement sur Terminal-Bench 4.0 et TB-Science 0.1, avec le rebond ultérieur de Kimi K3.1 Pro (67.0%) et son écart en science (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-fr.png)

*Figure 2 : Trajectoires de `Terminal-Bench 2.1` à `4.0` et `TB-Science 0.1` (SVG exporté en PNG).*

Comme expliqué dans [Les classements de modèles sont-ils fiables ?](/fr/blog/llm-benchmark-rankings-contamination/), **chuter sur la nouvelle version ne prouve pas qu'un labo a copié les questions du test**. Les 89 énoncés, Dockerfiles, dossiers `/app` et tests `pytest` de `TB 2.1` étant publics, les données synthétiques ont tout naturellement épousé ce moule. Quand Moonshot a ensuite étendu le RL de `Kimi K3.1 Pro` à des centaines de domaines, il a pris la tête sur `TB 4.0/4.1` (**67.0% / 68.2%**), tout en accusant un recul sur le tout nouveau `TB-Science` (**34.0%** contre **63.0%**).

---

## 3. Quatre façons de monter à 90% par RL sans toucher aux sujets

Les balises Canary (`26b5c67b-...`) n'arrêtent que le copier-coller, pas **la fabrication en série de conteneurs cousins** :

![Diorama conceptuel 3D : à gauche, un cube de référence transparent est répliqué en une grille 4x4 de conteneurs dépolis semblables ; à droite, un module sombre multi-chambres où la clé uniforme ne rentre pas.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **Produire des dizaines de milliers de conteneurs cousins depuis des graines** : [RST](https://arxiv.org/abs/2608.05466) génère **37,484 tâches vérifiées à ~\$0.05 pièce** en 15 rondes ; [SETA](https://arxiv.org/abs/2607.10891) bâtit plus de 4,500 environnements Docker et `TermiGen` injecte des pannes pour entraîner la réparation.
2. **Tester le benchmark cible tous les dix pas RL** : dans [Environment Evolution](https://arxiv.org/abs/2609.04128), évaluer `Terminal-Bench 2.1` **tous les 10 pas RL** fait gagner **+18.0 points** à `Qwen3.6-35B-A3B`. Sélectionner ses checkpoints sur cette note favorise mécaniquement ces 89 exercices.
3. **Tailler le modèle sur mesure pour un seul harnais** : l'[étude de Hugging Face](https://huggingface.co/blog/agentic-evals) montre que **changer uniquement le harnais à modèle identique déplace le score `Terminal-Bench` jusqu'à 29.9 points** ; [Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale) fait passer `Qwen3.8-27B` de **39% à 55%** dans `Pi` avec deux fois moins de tokens.
4. **Exploiter les failles du script de correction** : dans `raman-lab`, un script sans ajustement de courbe a validé **8 tâches sur 8** ; Z.ai a ajouté un module *anti-hack* dans `GLM-5.2` ; et [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) a relevé 44 tâches où le code pouvait lire les tests, modifier `pytest` ou laisser un démon réécrire le score.

![Figure 3 schéma wireframe : trois étapes — 01 Extraire les priors publics, 02 Synthèse Docker récursive (37k+ envs), 03 RL & couplage harnais — menant au regroupement 85%–91% en distribution contre la chute hors distribution.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-fr.png)

*Figure 3 : Comment les conteneurs cousins et l'ajustement au harnais gonflent les scores publics sans copier d'énoncés (SVG exporté en PNG).*

---

## 4. Comment les évaluateurs réétalonnent la règle

Trois remèdes concrets ont pris le relais des simples consignes de bonne conduite :

D'abord, **ouvrir la mécanique mais garder au coffre les sujets notés**. Tout cacher empêche de corriger les bogues (`CritPt` comportait des erreurs dans 21 problèmes sur 56 vérifiés, et `SWE-bench Verified` dans **59.4%** de 138 sujets). Publier `Harbor` et `Stirrup` tout en gardant **60%** de la note en privé — et en retirant les sujets réussis `5/5` — protège la mesure.

Ensuite, **mettre le candidat et le correcteur dans deux pièces séparées**. `Terminal-Bench 4.1` (intégré à `AA v5.0.2`) supprime les liens symboliques risqués, exécute le code soumis sous un utilisateur sans privilèges dans un processus à part et tue tout démon restant avant la notation. Comme les fichiers produits sur `TB 4.0` (**\$116,000** d'inférence) avaient été archivés, renoter les 11,550 essais a coûté **\$0 d'inférence** et corrigé 162 verdicts, dont 89 bonnes solutions injustement recalées par d'anciens tests trop rigides.

Enfin, **afficher le réglage d'effort et la facture à côté du score**. Sur `AA v5.0`, **Claude Opus 5.5 vaut 35 points en `low` contre 58 en `max` — 23 points d'écart et une facture dix fois plus lourde (\$0.98 contre \$10.04 par tâche)**.

---

## 5. Retour sur votre propre établi

| Ce que montre l'affiche de lancement | La lecture tentante | Ce qu'il vaut mieux vérifier |
| --- | --- | --- |
| ~90% sur un jeu public ancien (`TB 2.1`) | « Il égale les meilleurs en terminal » | Regarder `TB 4.0/4.1`, `TB-Science` et le privé `FrontierCode 2.0` |
| Score mesuré uniquement dans le CLI maison | « Notre propre agent aura le même taux » | Chercher les scores sous harnais neutre (`mini-swe-agent`, `Stirrup`) |
| Score global sans sous-version ni effort | « 59 bat le 57 du mois dernier » | Aligner la version exacte (`v5.0.2`), le niveau `low/high/max` et le coût par tâche |
| Relais API bon marché promettant le modèle n° 1 | « On reçoit toute la profondeur du classement » | Vérifier sur [Folkbench Integrity Monitor](https://folkbench.com/fr/arena) les sondes et tokens de réflexion face à l'API directe |

Même un benchmark privé irréprochable ne mesure que le plafond de l'API officielle le jour du test en mode `max`. Si un relais abaisse discrètement `reasoning_effort` sur `low`, plus de vingt points s'envolent d'un coup. C'est pourquoi Folkbench complète ces analyses par des relevés continus dans le [Moniteur d'Intégrité](https://folkbench.com/fr/arena) et les [classements publics](https://folkbench.com/fr/rankings) face à des clés officielles directes, avec bascule rapide dans [Folkbench Switch](https://github.com/Folkbench/folkbench/releases). Pour choisir un modèle, la méthode la plus sobre reste la plus sûre : retenir deux ou trois candidats puis rejouer une douzaine de vrais tickets anciens de votre dépôt en comptant **la dépense totale par tâche fusionnée sans retouche humaine**.

![Illustration éditoriale à la gouache et à l'encre : sur un établi en bois éclairé par une fenêtre, une vieille règle en laiton creusée au milieu par l'usure repose à gauche près de découpes en papier épousant cette même encoche ; à droite, sur une feuille crème, un pied à coulisse en acier mesure directement un engrenage forgé et une pierre brute.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

À force que des milliers de pipelines repassent sur la même règle en laiton, le milieu finit par se creuser. Les nouvelles versions de benchmarks changent la règle pour retrouver des graduations nettes ; pour ceux qui produisent du vrai logiciel, les classements servent tout juste à réduire la liste — seule compte la mesure prise au pied à coulisse sur les pièces posées sur votre propre établi. Pour aller plus loin : [Les classements de modèles sont-ils fiables ?](/fr/blog/llm-benchmark-rankings-contamination/) et [Le modèle est-il vraiment devenu plus bête ?](/fr/blog/did-the-model-get-dumber/).
