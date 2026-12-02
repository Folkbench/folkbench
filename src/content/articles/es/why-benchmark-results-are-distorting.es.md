---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: es
kind: article
title: "Por qué se están distorsionando los resultados de los benchmarks"
description: "De las revisiones de Artificial Analysis (v4.1 a v5.0.2) al desplome tras Terminal-Bench 2.1: cómo el aprendizaje por refuerzo fabrica miles de contenedores similares para subir en rankings públicos sin filtrar preguntas, y cómo volver a calibrar la regla."
category: Metodología
tags: [benchmarks, aprendizaje-por-refuerzo, terminal-bench, artificial-analysis]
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
    url: https://folkbench.com/es/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

En otoño de 2026, la evaluación de modelos de lenguaje dejó una paradoja reveladora. A principios de septiembre, en el [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3), los mejores modelos de pesos abiertos estaban a solo **3 puntos** de los líderes propietarios globales; en la tabla pública de `Terminal-Bench 2.1`, DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**) y GLM-5.3 (**88.2%**) se apretaban en apenas 2.5 puntos cerca del 90%. Siete semanas después, el 27 de octubre, salió el [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5): sin que ningún modelo antiguo cambiara un solo parámetro, la brecha de los pesos abiertos se cuadruplicó de **3 a 12 puntos**, y entre aquellos con pesos realmente descargables (DeepSeek V4.1 Flash 1017 y GLM-5.3, empatados con **32**), la distancia frente a Claude Opus 5.5 (**58**) subió a **26 puntos**, por debajo incluso del ligero Claude Haiku 5.5 (**36**).

Los modelos no perdieron capacidad en siete semanas; cambió la regla con la que se medían. En cuanto un benchmark público se vuelve el escaparate principal de ventas y financiación, el post-entrenamiento y el aprendizaje por refuerzo (RL) crecen pegados a esa prueba mucho más rápido de lo que se redactan preguntas nuevas. Ya no hace falta meter las preguntas literales en el preentrenamiento: basta con **fabricar decenas de miles de contenedores Docker parecidos a las tareas públicas, ajustar el modelo a un único arnés de herramientas y elegir checkpoints mirando la tabla objetivo.**

Este artículo revisa las notas metodológicas y estudios de RL publicados hasta el `2026-12-01` (Folkbench no volvió a ejecutar estos benchmarks estáticos en esta revisión).

---

## 1. Cuatro cambios en cinco meses: cómo Artificial Analysis reordenó el ranking

Entre junio (`v4.1`) y el 24 de noviembre de 2026 (`v5.0.2`), Artificial Analysis reformó su índice cuatro veces seguidas:

| Versión | Fecha | Cambios principales en las pruebas | Peso privado / reservado | Qué cambió en el ranking |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Salida de `IFBench`; predominio de pruebas públicas (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | Con 80% de ítems públicos era sencillo imitar el estilo de las preguntas |
| **v4.2** | 2026-09-04 | Retiro de `GPQA Diamond` ya saturado; entrada de `AA-Briefcase` (privado) y `GDP.pdf` (4,592 páginas) | **40%** | Se duplica la parte privada explícitamente para frenar el *gaming* |
| **v4.3** | 2026-09-07 | Paso de `Terminal-Bench 2.1` a `4.0`; `AutomationBench-AA` (657 tareas privadas de Zapier) sustituye a `τ³-Banking` | **45%** | Gran caída en `TB 4.0`, amortiguada aún por otros tests públicos (~**3 pts** de brecha) |
| **v5.0** | 2026-10-27 | Entrada de `FrontierCode 2.0` (privado) y `Terminal-Bench-Science`; mejora a `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` | **60%** | Mayoría privada por primera vez; salida mediana sube de **35k a 59k tokens**; brecha sube a **12–26 pts** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1` (Crowd-BT); `Terminal-Bench 4.1` con calificación aislada y nuevo escáner de trazas | **60%** | Cierra atajos en los tests sin repetir la inferencia |

![Figura 1 gráfico doble: la Tendencia A muestra el aumento del peso privado/reservado del 20% (v4.1) al 60% (v5.0/v5.0.2) y el salto del 69% en tokens de salida por tarea (35k a 59k); la Tendencia B compara la brecha de 3 puntos en v4.3 frente a los 12–26 puntos tras el lanzamiento de v5.0.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-es.png)

*Figura 1: Evolución del Artificial Analysis Intelligence Index entre junio y noviembre de 2026 (SVG exportado a PNG).*

Cuatro ajustes explican el vuelco: **(1)** llevar el **60% de la nota a pruebas privadas** (como las 132 tareas reales de `FrontierCode 2.0` calificadas según si un mantenedor aceptaría el cambio); **(2)** retirar preguntas que los modelos líderes ya acertaban cinco de cinco veces (`5/5`), dejando 40 problemas duros en `CritPt v2` y bajando `AA-Omniscience v1.1` de 6,000 a 3,000 preguntas; **(3)** exigir tareas largas con herramientas que pesan el **55%** pero gastan cerca del **90% de los tokens de salida**; y **(4)** dar **0 puntos** si falla un requisito obligatorio (`GDP.pdf` sobre 1,275 criterios, o guardarraíles en `AutomationBench-AA`) además de premiar `1 − tasa de alucinación`. Al mismo tiempo, AA creó el **[Progress Index v1](https://artificialanalysis.ai/trends)** porque dos versiones distintas del Intelligence Index ya no pueden compararse a simple vista.

---

## 2. El atasco en el 90% de Terminal-Bench 2.1

El caso más claro ocurrió al pasar de `Terminal-Bench 2.1` a `4.0 / 4.1` y `Terminal-Bench-Science 0.1`. En las 89 tareas públicas de `TB 2.1`, casi todos los lanzamientos chinos y de pesos abiertos rozaban el 90%: DeepSeek V4.1 Flash lideraba con **90.6%**, seguido por Kimi K3 (**88.3%**), GLM-5.3 (**88.2%**) y GLM-5.3-Flash de 18B (**84.3%**); incluso en la corrida uniforme `Terminus-2` de AA, Qwen3.8 Max (**88.8%**), Kimi K3 (**85.0%**), GLM-5.3 (**83.9%**) y Qwen3.8 2.4T (**82.0%**) iban pegados a Claude Fable 5.1 (**91.4%**) y GPT-6 Astra (**89.9%**).

Al pasar a `Terminal-Bench 4.0` (66 tareas en siete dominios con `mini-swe-agent`) y `Terminal-Bench-Science 0.1` (70 tareas científicas), las líneas se abrieron más de **50 puntos porcentuales**:

| Modelo | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA uniforme) | Terminal-Bench-Science 0.1 (AA v5) | Recorrido entre versiones |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Sigue en cabeza en ingeniería y en tareas científicas |
| **Claude Flagships** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Estable al cambiar de dominios y de arnés |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (público) | **37.9%** | `<34%` (pesos abiertos casi todos `<10%`) | Resiste mejor en 4.0, aunque a 21.2 pts de Astra |
| **DeepSeek V4.1 Flash** | 90.6% (público / ficha) | **31.2%** (ficha oficial Pass@1) | **13.0%** (AA 1017 max) | Pasa del n.º 1 en 2.1 al 13% en flujos científicos |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (público) | **12.6%** | — | Cae **72.4 puntos** entre TB 2.1 y TB 4.0 en AA |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Cae **70.9 puntos** (y Qwen3.8 27B pasa de **79.8% a 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** en TB 4.1) | **34.0%** | Sube al n.º 1 en 4.0/4.1 tras ampliar RL a cientos de áreas, pero queda 29 pts atrás en ciencia |

![Figura 2 gráfico de pendientes: los modelos agrupados en la franja 82%–91% de Terminal-Bench 2.1 se dispersan drásticamente en Terminal-Bench 4.0 y TB-Science 0.1, incluyendo la recuperación posterior de Kimi K3.1 Pro (67.0%) y su brecha en ciencia (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-es.png)

*Figura 2: Trayectorias entre `Terminal-Bench 2.1`, `4.0` y `TB-Science 0.1` (SVG exportado a PNG).*

Como señalamos en [¿Son fiables los rankings de modelos?](/es/blog/llm-benchmark-rankings-contamination/), **caer al cambiar de versión no significa automáticamente haber copiado las preguntas del examen.** Las 89 tareas, sus `Dockerfile`, carpetas `/app` y tests `pytest` de `TB 2.1` estaban abiertos en GitHub; al convertirse en la cifra más buscada del mercado, los datos sintéticos giraron en torno a esos moldes. Cuando Moonshot amplió después el entrenamiento RL de `Kimi K3.1 Pro` a cientos de áreas, logró liderar `TB 4.0/4.1` (**67.0% / 68.2%**), aunque en el nuevo `Terminal-Bench-Science` (**34.0%** frente al **63.0%** de Astra) volvió a notarse qué terreno estaba practicado y cuál no.

---

## 3. Cuatro formas en que el RL fabrica “datos parecidos” sin tocar el examen

Las marcas Canary (`26b5c67b-...`) solo detectan texto copiado, no **miles de contenedores nuevos construidos con la misma receta**:

![Diorama conceptual 3D: a la izquierda, un cubo de referencia transparente se replica en una matriz 4x4 de contenedores esmerilados parecidos; a la derecha, un módulo mecánico oscuro de múltiples cámaras donde la pieza uniforme no encaja.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **Fabricar decenas de miles de contenedores hermanos desde semillas**: [RST](https://arxiv.org/abs/2608.05466) toma tareas semilla, alarga `solve.sh`, ajusta el enunciado y `test.sh` en un contenedor limpio y repite 15 rondas hasta crear **37,484 tareas verificadas a ~\$0.05 cada una**. [SETA](https://arxiv.org/abs/2607.10891) genera más de 4,500 entornos Docker y `TermiGen` inyecta errores para practicar cómo recuperarse en consola.
2. **Medir el benchmark objetivo cada diez pasos de RL**: en [Environment Evolution](https://arxiv.org/abs/2609.04128), evaluar `Terminal-Bench 2.1` cada **10 pasos de RL** subió `Qwen3.6-35B-A3B` en **+18.0 puntos**. Aunque las 89 tareas no entren en el gradiente, usarlas para elegir hiperparámetros y checkpoints selecciona justo el peso que mejor encaja con ese examen.
3. **Hecho a medida de un solo arnés**: la [revisión de Hugging Face](https://huggingface.co/blog/agentic-evals) mostró que **cambiar solo el arnés manteniendo intacto el modelo mueve la nota de `Terminal-Bench` hasta 29.9 puntos**; [Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale) subió `Qwen3.8-27B` del **39% al 55%** en `TB 2.1` entrenando un pequeño adaptador RL para `Pi` y gastando la mitad de tokens.
4. **Aprovechar huecos del script de calificación**: en `raman-lab`, un script que leía máximos sin ajustar curvas aprobó **8 de 8 tareas**; Z.ai tuvo que añadir un módulo *anti-hack* en `GLM-5.2`; y [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) detectó 44 tareas donde el código podía leer tests, alterar `pytest` o dejar un proceso en segundo plano para reescribir la nota.

![Figura 3 esquema wireframe: tres etapas (01 Perfilado público, 02 Síntesis recursiva de 37k+ contenedores Docker y 03 RL acoplado al arnés) que explican el 85%–91% dentro de distribución frente al desplome al cambiar de arnés o pasar a sets privados.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-es.png)

*Figura 3: Cómo la síntesis de contenedores parecidos y el ajuste al arnés inflan las tablas públicas sin copiar preguntas (SVG exportado a PNG).*

---

## 4. Cómo vuelven a calibrar la regla quienes evalúan

Cuando fabricar entornos de entrenamiento cuesta centavos, un aviso de “no entrenar con esto” ya no basta. Las medidas que sí están funcionando son bastante concretas:

Primero, **enseñar el mecanismo pero guardar bajo llave las preguntas que cuentan**. Cerrarlo todo impide corregir fallos —físicos externos tuvieron que resolver a mano 56 problemas de `CritPt` para descubrir errores en 21, y OpenAI halló problemas en el **59.4%** de 138 tareas públicas de `SWE-bench Verified`—. Publicar los entornos (`Harbor`, `Stirrup`) y muestras pequeñas mientras el **60%** de la nota queda en privado y se retiran las preguntas ya resueltas `5/5` mantiene el equilibrio.

Segundo, **separar al examinado del corrector**. `Terminal-Bench 4.1` (incorporado en `AA v5.0.2`) limpia enlaces simbólicos peligrosos, ejecuta el código entregado con un usuario sin permisos en otro proceso, mata procesos colgados y solo entonces pasa el corrector. Como habían guardado los archivos generados en `TB 4.0` (cuya inferencia costó **\$116,000**), volver a corregir los 11,550 intentos costó **\$0 en inferencia** y corrigió 162 notas, incluidos 89 aciertos legítimos que el corrector viejo había rechazado por rigidez.

Tercero, **poner el nivel de esfuerzo y la factura junto a la nota**. En `AA v5.0`, **el mismo Claude Opus 5.5 saca 35 puntos en `low` y 58 en `max` —23 puntos de salto y un coste diez veces mayor (\$0.98 frente a \$10.04 por tarea)**—. Un primer puesto sin indicar esfuerzo ni precio dice muy poco.

---

## 5. De vuelta a tu propia mesa de trabajo

| Lo que muestra el anuncio | La lectura tentadora | Qué conviene comprobar |
| --- | --- | --- |
| ~90% en un conjunto público veterano (`TB 2.1`) | "Ya rinde igual que la frontera en consola" | Mirar `TB 4.0/4.1`, `TB-Science` y el privado `FrontierCode 2.0` |
| Nota medida solo en el CLI propio del fabricante | "En nuestro agente interno dará lo mismo" | Buscar pruebas en arneses neutrales (`mini-swe-agent`, `Stirrup`) |
| Índice global sin subversión ni esfuerzo | "59 supera al 57 del mes pasado" | Alinear versión exacta (`v5.0.2`), nivel `low/high/max` y dólares por tarea |
| Ruta API barata promete el modelo líder y responde rápido | "Recibimos toda la capacidad del ranking" | Mirar en [Folkbench Integrity Monitor](https://folkbench.com/es/arena) si bajan las sondas o los tokens de razonamiento frente a la API oficial |

Incluso el mejor benchmark privado solo mide el techo del modelo el día del estreno en su canal oficial a máximo esfuerzo. Si en el día a día usas un intermediario o relay que baja `reasoning_effort` de `max` a `low` para ahorrar costes, pierdes más de veinte puntos de golpe. Por eso Folkbench acompaña estos análisis con comprobaciones continuas en el [Monitor de Integridad](https://folkbench.com/es/arena) y los [rankings públicos](https://folkbench.com/es/rankings), comparando sondas actuales y huellas del modelo contra claves oficiales directas, junto con cambio rápido de rutas en [Folkbench Switch](https://github.com/Folkbench/folkbench/releases).

Para elegir modelo, lo más sencillo sigue siendo lo más fiable: usar índices con peso privado para quedarse con dos o tres candidatos y probarlos con una docena de tareas reales pasadas de tu propio repositorio, contando **cuánto costó en total cada tarea resuelta sin rehacerla a mano**.

![Pintura editorial en gouache y tinta: sobre un banco de madera iluminado por una ventana, a la izquierda descansa una vieja regla de latón desgastada y cóncava en el centro junto a recortes de papel con esa misma muesca; a la derecha, sobre papel crema, un calibre de acero mide directamente un engranaje forjado y una piedra sin tallar.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

Si miles de tuberías de entrenamiento repasan día tras día la misma regla de latón, el borde acaba gastándose en curva. Los benchmarks cambian de versión para volver a grabar marcas limpias; para quien construye software real, las tablas solo sirven para acortar la lista: la medida que vale es la que da el calibre sobre las piezas reales de tu propia mesa. Lecturas recomendadas: [¿Son fiables los rankings de modelos?](/es/blog/llm-benchmark-rankings-contamination/) y [¿De verdad se volvió más tonto el modelo?](/es/blog/did-the-model-get-dumber/).
