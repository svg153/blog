---
title: "GitHub Pull Request Artifacts: de revisar código a revisar evidencias"
description: "La nueva pestaña Artifacts de GitHub apunta a un cambio importante en el desarrollo agéntico: revisar evidencias vinculadas al commit, no solo líneas de código."
date: "2026-12-21"
draft: false
tags: ["GitHub", "AI", "Agents", "Code Review"]
series:
  id: revision-trabajo-agentes
  name: "Revisar el trabajo de los agentes"
  order: 1
publishing:
  linkedin:
    commentary: |
      GitHub ha añadido una pestaña a las pull requests que me parece más importante de lo que sugiere su nombre: Artifacts.

      Antes el cuello de botella era generar código. Con agentes, generar es más barato y rápido; el cuello de botella está en revisar. ¿Qué hacemos ante una PR de 4.000 líneas? El diff ya no basta. Necesito ver el plan, las comparaciones visuales, los diagramas, los tests y los riesgos. Hasta ahora eso vivía repartido entre comentarios, logs de CI, capturas y ficheros descargables.

      Pull Request Artifacts permite adjuntar Markdown y HTML directamente a la PR, con evidencias asociadas al commit que describen.

      Lo he estado siguiendo de cerca mientras experimentaba con GitHub Next Projections. La primera versión del visor no funcionaba en el sandbox de Artifacts; el equipo lo adaptó y ya publica cada proyección cambiada como artifact.

      Mi lectura: Issue Artifacts para revisar la intención antes de implementar. PR Artifacts para revisar la evidencia de lo construido.

      La evidencia no sustituye al code review. Nos ayuda a decidir dónde poner el foco.

      https://svg153.github.io/blog/posts/pull-request-artifacts-launch/
  newsletter:
    subject: "De revisar código a revisar evidencias"
    previewText: "Qué cambia con GitHub Pull Request Artifacts y por qué importa en el desarrollo agéntico."
---

**¿Dónde están las evidencias de que una pull request generada por un agente hace lo que tenía que hacer?**

Muchas veces están repartidas entre comentarios, logs de CI, capturas, ficheros descargables y despliegues de preview. El diff muestra qué líneas han cambiado, pero no siempre explica el impacto, el riesgo ni cómo se ha comprobado el resultado.

GitHub ha puesto en preview pública [Pull Request Artifacts](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/): una pestaña **Artifacts** en la pull request para adjuntar documentos Markdown y HTML. Pueden ser análisis, demos, comparaciones visuales, diagramas de arquitectura, recorridos guiados por el cambio o resúmenes de revisión. Cada artifact puede asociarse a un commit concreto, para que el revisor sepa qué versión del cambio está describiendo.

Se puede publicar mediante la API REST, la extensión `gh pr-artifact` o el GitHub MCP Server. Es decir, no está pensado solo para personas: también para aplicaciones, workflows y agentes.

## El cuello de botella ya no es generar código

Durante años, gran parte del coste estaba en escribir el cambio. Con agentes, ese coste baja: pueden explorar el repositorio, proponer una implementación, añadir tests, corregir errores de CI y abrir una pull request en mucho menos tiempo.

Pero la capacidad humana de revisión no escala al mismo ritmo.

El estudio clásico de SmartBear con Cisco, sobre 2.500 revisiones y 3,2 millones de líneas, ya recomendaba revisar entre 200 y 400 líneas cada vez. Por encima de ese rango, la capacidad de encontrar defectos disminuía. No es una ley física y el contexto era otro, pero mide algo que no ha cambiado con los modelos: la atención del revisor.

La telemetría reciente apunta en la misma dirección. Faros, en su análisis vinculado al informe DORA 2025, observó PRs más grandes y mucho más tiempo en revisión. Un estudio de 312.584 PRs fusionadas en 108 repositorios open source encontró que las PRs asistidas por agentes cambiaban un 43 % más de líneas y esperaban un 37 % más a la primera revisión humana.

No hace falta aceptar cada cifra como verdad universal. La señal es consistente: generamos cambios más rápido de lo que podemos entenderlos.

¿Qué hacemos ante una PR de 4.000 líneas generada por un agente? Pedir que sea más pequeña ayuda, y debería seguir siendo la primera opción. Pero no siempre basta. Hay migraciones, refactors, cambios de plataforma o funcionalidades que tocan muchas capas. Si la única interfaz de revisión es el diff, el revisor tiene dos salidas malas: dedicar horas a reconstruir el contexto o aprobar con una comprensión superficial.

Necesitamos subir el nivel de abstracción sin perder el contexto. Igual que con los agentes ya no trabajamos solo línea a línea, la revisión tampoco puede quedarse solo en la línea.

## Por qué me importa

Estos días he estado experimentando con [GitHub Next Projections](https://github.com/githubnext/projections), que compara el sistema antes y después de una PR: rutas, dependencias, workflows, políticas o estructura. En [Canvas #413](https://github.com/svg153/canvas-software-factory/pull/413) conseguimos entregar un visor HTML mediante GitHub Actions y comprobar que el SHA-256 coincidía al descargarlo. Funcionaba, pero la evidencia seguía viviendo fuera de la conversación principal, enlazada desde un comentario.

Pull Request Artifacts cambia el lugar de la evidencia. Ya no es un adjunto perdido en CI ni un enlace que hay que perseguir. Vive junto al código, con su propio espacio y vinculado al commit.

No afirmo que nuestro experimento originara esta funcionalidad. Lo interesante es la convergencia: en cuanto los agentes producen más código, revisar solo el diff se queda corto. Necesitamos revisar también la intención, el impacto y las pruebas.

## Una primera señal: las herramientas ya se están adaptando

La primera experiencia tampoco fue magia. El visor HTML de Projections 0.6.0 no se renderizaba como artifact porque el sandbox de GitHub bloqueaba workers y WebAssembly. El problema quedó documentado en [projections#1181](https://github.com/githubnext/projections/issues/1181).

El equipo respondió adaptando el visor: compiló el motor a JavaScript, usó frames `srcdoc` y añadió una exportación específica `--pr-artifact`. Las tres PRs encadenadas ([#1196](https://github.com/githubnext/projections/pull/1196), [#1197](https://github.com/githubnext/projections/pull/1197) y [#1198](https://github.com/githubnext/projections/pull/1198)) ya están integradas. Según la documentación actual de Projections, con `pr-artifacts: true` cada proyección cambiada se publica como un artifact interactivo en la pestaña Artifacts, además del comentario en la PR.

Ese detalle me parece una buena señal. No basta con anunciar una pestaña nueva. Las herramientas tienen que adaptarse a un modelo de revisión más visual, más estructurado y más seguro.

## Intención antes, evidencia después

La combinación que me interesa es esta:

- **Issue Artifacts** para documentar la intención antes de implementar: alternativas, decisiones, prototipos y criterios de aceptación.
- **PR Artifacts** para presentar lo construido: comparaciones, tests, riesgos, diagramas y evidencia vinculada al commit.

No como sustituto de la aprobación humana. Como una mejor forma de ejercerla.

Cuando un agente puede generar cientos de líneas en minutos, el cuello de botella se desplaza. Ya no es solo escribir código. Es entender si el cambio es el correcto, si respeta la arquitectura, si introduce riesgos y si las pruebas demuestran lo que prometen.

Ahí es donde una pestaña de evidencias puede cambiar el trabajo del revisor. No le pide leer más. Le ayuda a decidir dónde mirar.

## Lo que todavía hay que validar

Es una preview pública y puede cambiar. Hay que activar la feature preview por cuenta, así que no todos los revisores verán la pestaña todavía. También quedan preguntas prácticas para entornos enterprise: gobierno, permisos, retención, tamaño, seguridad del HTML interactivo y cómo evitar que los artifacts se conviertan en otro montón de ruido generado automáticamente.

Mi criterio sería este: un artifact merece existir si reduce una duda real del revisor. Si solo repite el diff con colores, sobra.

La dirección, en cambio, me parece clara. En el desarrollo agéntico no basta con producir código más rápido. Necesitamos preservar el contexto de las decisiones y presentar la evidencia de forma revisable.

De revisar código a revisar evidencias. Ese puede ser uno de los cambios culturales más importantes del SDLC con agentes.

## Fuentes

- [GitHub Changelog: Pull request artifacts are now in public preview](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)
- [Projections: Pull request artifacts](https://projections.githubnext.com/docs/setup/pull-request-artifacts/)
- [Canvas #413: experimento de visor HTML entregado mediante Actions](https://github.com/svg153/canvas-software-factory/pull/413)
- [Projections #1181: el visor no se renderizaba como PR artifact](https://github.com/githubnext/projections/issues/1181)

- [SmartBear: Best Practices for Code Review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)
- [Faros: DORA Report 2025 key takeaways](https://www.faros.ai/blog/key-takeaways-from-the-dora-report-2025)
- [Lighty AI: AI Coding Agents and Developer Productivity, 312,000-PR study](https://www.lighty.ai/blog/ai-coding-agents-developer-productivity-study)

En la siguiente pieza de esta serie hablaré de GitHub Next Projections: cómo revisar el sistema que cambia, no solo las líneas que lo implementan.
