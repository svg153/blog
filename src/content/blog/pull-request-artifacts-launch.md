---
title: "GitHub Pull Request Artifacts: de revisar código a revisar evidencias"
description: "Cómo encaja una pestaña de evidencias en el desarrollo agéntico."
date: "2026-12-16"
draft: true
tags: ["GitHub", "AI", "Agents", "Code Review"]
---

**¿Dónde están las evidencias de que una pull request generada por un agente hace lo que tenía que hacer?**

Muchas veces están repartidas entre comentarios, logs de CI, capturas, ficheros descargables y despliegues de preview. GitHub ha anunciado la preview pública de [Pull Request Artifacts](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/), una pestaña para adjuntar documentos Markdown y HTML a una PR, con posibilidad de asociarlos a commits concretos.

Me interesa especialmente porque justo estos días he estado experimentando con [GitHub Next Projections](https://github.com/githubnext/projections). En [Canvas #413](https://github.com/svg153/canvas-software-factory/pull/413) conseguimos entregar un visor HTML individual de 4.931.546 bytes mediante Actions y comprobar que el SHA-256 coincidía al descargarlo. Era una forma de acercar la evidencia al revisor, pero seguíamos dependiendo de un enlace desde el comentario.

En la [conversación upstream #876](https://github.com/githubnext/projections/issues/876) propusimos una exportación HTML opcional y el equipo incorporó esta capacidad en v0.6.0. Ahora GitHub ofrece otro lugar nativo donde mostrar evidencias. No es lo mismo un Actions artifact descargable que un PR artifact con su propia interfaz y versiones. No afirmo que nuestra propuesta originara esta funcionalidad de GitHub.

Hay un matiz importante: los visores HTML actuales de Projections todavía pueden fallar en el sandbox de PR Artifacts. En [#1181](https://github.com/githubnext/projections/issues/1181) se documenta el problema y los mantenedores han confirmado que trabajan en el soporte. En una [prueba de Chromium reproducible](https://github.com/svg153/canvas-software-factory/actions/runs/49684900498), el HTML nativo de v0.6.0 abrió normalmente, pero el navegador bloqueó su worker bajo una política restrictiva simulada. Un prototipo HTML estático de conformidad, con datos precalculados, sí se mostró y permitió desplegar sus detalles. No es una prueba de la interfaz real de GitHub ni un reemplazo del visor nativo. No voy a presentar como integrada una funcionalidad que todavía está pendiente de validación.

Lo que me interesa a futuro es usar Issue Artifacts para documentar la intención antes de implementar y PR Artifacts para presentar lo construido: comparaciones, tests, riesgos y evidencia vinculada al commit. No como sustituto de la aprobación humana, sino como una mejor forma de revisar el trabajo de los agentes.

Es una preview pública y puede cambiar. Consulta la [documentación](https://docs.github.com/en/rest/pulls/artifacts) antes de integrar la API. Nuestro diseño en [Canvas #479](https://github.com/svg153/canvas-software-factory/pull/479) es aún una propuesta, no una integración desplegada.

## Actualización: soporte nativo en desarrollo

El equipo ha abierto tres PRs encadenadas: [host #1196](https://github.com/githubnext/projections/pull/1196), [exportación #1197](https://github.com/githubnext/projections/pull/1197) y [publicación #1198](https://github.com/githubnext/projections/pull/1198). Proponen compilar el motor a JavaScript, usar frames srcdoc, generar `--pr-artifact` y activar `pr-artifacts: true` en el workflow. Las imágenes y el resumen seguirían disponibles si no puede arrancar el visor. No están en v0.6.0; la integración está prevista después de v0.7.0. Esperaré a la release correspondiente para comprobarlo.

Mientras tanto, en [AcademyVerso](https://github.com/davidop/academyverso-2026/pull/220#issuecomment-7754768673) ya podemos mostrar el PNG de una comparación histórica directamente en la conversación de una PR, con el HTML opcional como descarga. El productor de main ya ha generado su baseline después del merge, pero falta comprobar la publicación automática de una nueva PR del agente. El prototipo de conformidad de Canvas seguirá siendo una vista de evidencias de intención y reglas, no una copia del nuevo visor de Projections.

### Confirmación del equipo y prueba de una release candidate

[Alex ha confirmado](https://github.com/githubnext/projections/issues/1181#issuecomment-7755272265) las tres restricciones en la pestaña real, además de la inicialización por innerHTML, y nos ha invitado a validar ambos proyectos cuando se publique el soporte. También considera interesante un modo precalculado para comparaciones grandes. La [RC publicada](https://github.com/githubnext/projections/releases/tag/v0.7.0-rc.3) aún no incorpora `pr-artifacts`; la hemos probado en [un laboratorio de AcademyVerso](https://github.com/davidop/academyverso-2026/actions/runs/49691514987) junto con v0.6.0, con iguales recuentos en los casos evaluados, sin cambiar main. Esto no es una validación de la pestaña Artifacts. Esperaremos a un tag que incluya las tres PRs.


**Actualización del 16 de diciembre:** [AcademyVerso #223](https://github.com/davidop/academyverso-2026/pull/223) está integrada en main. La vista WorldSpec se añade al flujo normal mediante un extractor confiable de solo lectura y un publicador separado que muestra PNG en su propio comentario. La [baseline en main](https://github.com/davidop/academyverso-2026/actions/runs/49699156346) se ha generado correctamente. La [primera ejecución real autorizada del agente](https://github.com/davidop/academyverso-2026/actions/runs/49699208267), sobre la feature #197, está en curso al registrar este checkpoint; aún no acredita un comentario visual automático. El soporte nativo de PR Artifacts sigue pendiente de una release upstream.
