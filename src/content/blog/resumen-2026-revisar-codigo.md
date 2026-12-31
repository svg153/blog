---
title: "2026: de generar código a diseñar cómo revisarlo"
description: "Balance de 2026: agentes, plataformas, revisión, comunidad y lo que quiero construir en 2027."
date: "2026-12-30"
draft: true
tags: ["AI", "Agents", "Platform Engineering", "GitHub", "AI-SDLC"]
---

2026 me enseñó que el problema ya no es generar código. Es revisarlo, gobernarlo y saber qué no construir.

Cambié de etapa profesional en septiembre y concentré el trabajo en una idea: plataformas y agentes sin humo. Menos demos aisladas; más arquitectura, gobierno, seguridad, coste y operabilidad.

## Lo publicado

En septiembre escribí sobre [Skills over MCP](https://svg153.github.io/blog/posts/skills-over-mcp-tools-know-how/), sobre decidir [USE, CONTRIBUTE, FORK o BUILD](https://svg153.github.io/blog/posts/use-contribute-fork-build/) antes de crear otro repositorio, y sobre [qué aprendí tras casi 58 horas dejando a Codex recorrer un roadmap real](https://svg153.github.io/blog/posts/58-horas-codex-roadmap-real/).

En diciembre cerré la serie [Revisar el trabajo de los agentes](https://svg153.github.io/blog/posts/pull-request-artifacts-launch/): [PR Artifacts](https://svg153.github.io/blog/posts/pull-request-artifacts-launch/), [Projections](https://svg153.github.io/blog/posts/github-next-projections-system-review/) y [la unión de ambas](https://svg153.github.io/blog/posts/github-next-projections-pr-review/). Mi papel ahí fue experimentar, dar feedback y validar en [Canvas Software Factory](https://github.com/svg153/canvas-software-factory); la funcionalidad es de GitHub y GitHub Next.

En los últimos días de diciembre también pasé de dar feedback a contribuir directamente a GitHub Next Projections. Reporté un problema en las comprobaciones visuales ([#1610](https://github.com/githubnext/projections/issues/1610)), que el equipo corrigió en [v0.12.0](https://github.com/githubnext/projections/releases/tag/v0.12.0), y confirmé la corrección. La propuesta de un extractor para Dockerfiles y Containerfiles ([#1611](https://github.com/githubnext/projections/issues/1611)) recibió una respuesta favorable del mantenedor; también abrí propuestas de [documentación](https://github.com/githubnext/projections/issues/1612) e [internacionalización](https://github.com/githubnext/projections/issues/1613). El 27 de diciembre se integró mi [PR de documentación](https://github.com/githubnext/projections/pull/1633): una [guía para dibujar colores, fuentes e imágenes a partir de los datos](https://github.com/githubnext/projections/blob/main/docs/guides/data-driven-content.md) en un renderer personalizado. La [PR del extractor](https://github.com/githubnext/projections/pull/1635) sigue en revisión a fecha de 31 de diciembre. La [decisión 0055](https://github.com/githubnext/projections/blob/main/.decisions/0055-shell-text-as-data.md) del proyecto deja clara la distinción entre leer texto de shell como datos y ejecutarlo.

Es un ejemplo muy concreto de CONTRIBUTE: antes de construir otra herramienta, entender qué falta en la existente, proponer la pieza genérica y respetar sus límites. También me llevo una idea para 2027: leer las reglas de contribución no basta; hay que convertirlas en comprobaciones sobre el propio diff antes de pedir revisión. De ahí salen dos piezas de trabajo: [projection-design](https://github.com/svg153/skills/pull/152), ya integrada, y [upstream-contribution](https://github.com/svg153/skills/pull/153), todavía en PR.

También dejé repos públicos como [skills](https://github.com/svg153/skills), [copilot-model-router](https://github.com/svg153/copilot-model-router) y [reclaimit](https://github.com/svg153/reclaimit): piezas pequeñas para aprender en abierto, no referentes cerrados.

## El año, en orden

| Fecha | Qué | Mi papel |
| --- | --- | --- |
| 30 ene | [Primeros pasos con GitHub Copilot SDK](https://www.microsoftusergroups.es/talks/primeros-pasos-con-el-github-copilot-sdk-y-análisis-de-las-peticiones), GitHub Community España online | Ponente, con Jorge Hidalgo, Luis Fraile y Alex Cerezo |
| 23 mar | [Podcast/mesa TechRiders sobre IA y desarrollo](https://www.linkedin.com/posts/jorgerodriguezalonso_buenas-tardes-hace-dos-semanas-tuve-el-activity-7441900581801082880-fQS2) | Participante, como GitHub Star |
| 17 abr | [GitHub Copilot Dev Days Madrid](https://githubcopilotdevdaysmadrid.techriders.es/eventos/2026-04-17-copilot-dev-days-madrid/): Afilando el hacha | Ponente, con Luis Fraile |
| 22 may | [GitHub Spain Community en A Coruña](https://luma.com/bdzu56ru) | Comunidad; no consta ponencia mía |
| 1 oct | [GitHub Dev Days Madrid, profesionales](https://www.meetup.com/es-ES/ghspain/events/316750686/) | Coorganizador, GitHub Community Spain/TechRiders |
| 16 oct | Dev Days Córdoba | Comunidad |
| 4 nov | [Welcome to La Secta: GitHub Universe 2026](https://www.ivoox.com/en/podcast-welcome-to-la-secta_sq_f13164432_1.html) | Participante en podcast |
| 6 nov | [Dev Days Students Madrid](https://luma.com/e7xm7045), unos 260 asistentes | Organización comunitaria; no consta ponencia mía |
| 2 dic | [Azure Cloud Lab](https://www.azurecloudlab.net/agenda): De Copilot al AI SDLC | Ponente, con Diego Rodríguez Varela |

## Lo que no se ve en un diff

Comunidad. Los Dev Days de abril, octubre y noviembre, y la expansión a A Coruña y Córdoba, me recuerdan lo mismo que organizar GitHub Community Spain y Agentic AI Foundation Madrid: que las herramientas aceleran, pero las personas que comparten lo que aprenden aceleran más. Gracias a quienes habéis compartido charlas, feedback y camino este año.

## 2027

Quiero seguir por ahí: diseñar cómo revisamos sistemas construidos con agentes, con evidencia y sin perder contexto. Subir abstracción cuando toque y bajar al código cuando la pregunta lo exija.
