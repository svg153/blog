---
title: "De revisar código a revisar el sistema: probando GitHub Next Projections"
description: "Qué es Projections, qué observa del software y dónde puede aportar valor al desarrollo agéntico."
date: "2026-12-21"
draft: false
tags: ["AI", "Agents", "GitHub", "Software Architecture", "CI/CD"]
series:
  id: revision-trabajo-agentes
  name: "Revisar el trabajo de los agentes"
  order: 2
---

En la [primera pieza de esta serie](https://svg153.github.io/blog/posts/pull-request-artifacts-launch/) hablaba de PR Artifacts y del nuevo cuello de botella: generar código con agentes es cada vez más barato y rápido, pero revisar sigue dependiendo de la atención humana. Esta segunda pieza va a la pregunta siguiente: cómo entender qué ha cambiado en el sistema antes de bajar al diff.

Una de las cosas que más me interesa de trabajar con agentes de desarrollo no es cuánto código son capaces de generar, sino cómo podemos controlar lo que generan cuando empiezan a trabajar con cierta autonomía.

Si un agente abre una pull request en la que modifica 20 archivos, normalmente tenemos un diff, unos tests, alguna herramienta de análisis estático y, cada vez más, otro agente revisando el código.

Pero hay una pregunta que no siempre es fácil contestar con esas herramientas:

**¿Qué ha cambiado realmente en el sistema?**

GitHub Next ha publicado un proyecto experimental que me parece interesante precisamente por eso: [Projections](https://github.com/githubnext/projections). Además, el [análisis práctico de Sulat](https://news.sulat.com/2026/12/10/github-next-projections/) me ha servido como punto de partida para aterrizar algunos casos de uso y limitaciones.

La idea no es sustituir el code review. Es añadir otra dimensión a la revisión, y hacerlo sin depender necesariamente de un modelo de IA.

## De un diff de líneas a un diff de estructura

Pensemos en una modificación de un workflow de GitHub Actions. El diff puede contener cambios en decenas de líneas de YAML, pero lo que realmente queremos entender a veces es mucho más concreto: si se ha añadido un job, si se ha eliminado un control o si ahora un componente tiene una dependencia que antes no tenía.

Projections separa el problema en tres piezas:

- Un extractor obtiene una representación JSON del aspecto del sistema que queremos observar.
- Un comparador calcula los cambios entre dos representaciones.
- Un renderer muestra esos cambios de una forma que podamos interpretar.

```mermaid
flowchart TD
  A[Repositorio base] --> E[Extractor]
  B[Repositorio head] --> E
  E --> M[Dos modelos estructurados]
  M --> C[Comparador]
  C --> R[Visualización y evidencia JSON]
```

Por ejemplo, Projections incluye extractores para pipelines de GitHub Actions, GitHub Agentic Workflows, dependencias, APIs y esquemas de bases de datos. No todos cubren todas las tecnologías, y algunos necesitan ejecutar herramientas o código del proyecto.

Lo importante es que, si la extracción es determinista, podemos repetir el análisis sobre el mismo commit y esperar el mismo resultado. No hay necesidad de pedir a otro LLM que vuelva a interpretar el diff.

## Una primera prueba con una Software Factory

He empezado a probarlo en [Canvas Software Factory](https://github.com/svg153/canvas-software-factory), definiendo dos proyecciones propias: una para el orden declarado de las fases de trabajo y otra para el registro de harnesses.

La [primera ejecución](https://github.com/svg153/canvas-software-factory/actions/runs/48658497893) validó los dos extractores con el CLI real y los seis tests unitarios pasaron. Las extracciones tardaron alrededor de 0,4 segundos cada una en ese runner. Tras corregir cómo invocábamos el comparador, también pasaron las pruebas de repetibilidad y de una desviación introducida deliberadamente en un modelo planificado.

No es un benchmark de rendimiento ni una medición de ahorro de tokens. Es una primera comprobación de que podemos definir qué observar sin desarrollar un nuevo visor o comparador.

La [galería de Projections](https://github.com/githubnext/projections/blob/v0.6.0/docs/gallery.md) contiene ejemplos de cambios en workflows, planes de Terraform, APIs y políticas. Hay diferencias que pueden entenderse mucho mejor a partir de sus relaciones que a partir de las líneas modificadas. Para otras, como un error lógico en una condición, seguiremos necesitando leer el código.

## Tres casos concretos, y una limitación importante

En el [laboratorio público #420](https://github.com/svg153/canvas-software-factory/pull/420) comparamos cambios controlados con el CLI real: añadir un job (457 ms), eliminarlo (467 ms) y cambiar solo lógica (453 ms). El tercer caso no produjo cambios en la proyección. Los tiempos corresponden al [run 48686987519](https://github.com/svg153/canvas-software-factory/actions/runs/48686987519), no a un benchmark de productividad. También probamos el adaptador real del runner y el visor offline con Chromium.

En [AcademyVerso #218](https://github.com/davidop/academyverso-2026/pull/218) incorporamos una revisión estructural independiente y advisory, en paralelo a Haiku. Cuatro proyecciones estáticas observan workflows y mapa del repositorio. La [PR #220](https://github.com/davidop/academyverso-2026/pull/220) ha integrado v0.6.0 y acercar la evidencia a las PRs generadas por el agente, incluidas las draft. En esa PR, el [replay histórico de la feature honeycomb #193](https://github.com/davidop/academyverso-2026/actions/runs/49684576832) comparó los commits originales con las definiciones confiables actuales y el CLI v0.6.0: 11 modificaciones en el mapa del repositorio y cero cambios en las otras tres proyecciones. Generó PNG, HTML y un receipt con disposición findings. Es una reproducción posterior, no el comentario original de la PR ni una validación de extremo a extremo de la nueva integración.

Para reproducir el ejemplo sin conocer Canvas, he preparado un [pipeline genérico con extractor, regla y fixtures](https://github.com/svg153/canvas-software-factory/pull/479). En un modelo sintético se elimina la fase review y se añade una transición directa de implement a deliver. La regla comprueba la presencia declarada de review, no su ejecución real. La [ejecución pública con v0.6.0](https://github.com/svg153/canvas-software-factory/actions/runs/49684442829) pasó nueve tests de Node, dos casos nativos de reglas, determinismo y alcance del extractor. El modelo original pasó la regla; el modelo con desviación produjo un aviso, y el comparador encontró cuatro cambios (uno añadido y tres eliminados).

![Comparación real del mapa del repositorio en el replay histórico de la feature panal](https://raw.githubusercontent.com/davidop/academyverso-2026/fcd5fcd1f6021e76be61ef0bc7b3ed525416c900/pull/193/replay-49684576832/repository-map.light.png)

La imagen está en el [comentario de #220](https://github.com/davidop/academyverso-2026/pull/220#issuecomment-7754768673), sin descargar el ZIP. Tras integrar la PR, el [productor de main](https://github.com/davidop/academyverso-2026/actions/runs/49687624013) publicó su artefacto base. El consumidor ejecutó su planificación; aún falta observar una nueva PR elegible con una comparación y comentario automáticos.

## Qué ha cambiado en v0.6.0

La [release v0.6.0](https://github.com/githubnext/projections/releases/tag/v0.6.0) separa productor, comparación, publicación y comentario. La CI extrae su commit y el consumidor combina artefactos sin ejecutar código de la PR. Puede generar HTML interactivo opcional. En Canvas, la [PR #464](https://github.com/svg153/canvas-software-factory/pull/464) ya está integrada. La [ejecución base](https://github.com/svg153/canvas-software-factory/actions/runs/49451504692) publicó el artefacto `projections` y el [consumidor](https://github.com/svg153/canvas-software-factory/actions/runs/49446929798) ejecutó compare, publish y comment. Todavía no he confirmado un HTML nativo de una proyección cambiada en ese run. La [PR #478](https://github.com/svg153/canvas-software-factory/pull/478) propone reducir permisos y explicitar la confianza de los extractores.

## Varias vistas del mismo cambio, no una sola imagen

En el [laboratorio de AcademyVerso](https://github.com/davidop/academyverso-2026/pull/222) he reproducido tres PRs históricas del desarrollo agéntico: #184 (Singularidad 404), #193 (Panal) y #153 (gobernanza). La [misma ejecución](https://github.com/davidop/academyverso-2026/actions/runs/49691514987) ha pasado con v0.6.0 y v0.7.0-rc.3, con los mismos recuentos en las cinco vistas evaluadas: 9/11/26 cambios de repository-map; 6 y 2 cambios de la vista WorldSpec (3 y 1 nuevas capacidades, respectivamente, más sus relaciones); #153 muestra también 2 cambios de agentic-workflows y 1 del coordinador. La vista WorldSpec lee estáticamente el literal FEATURES de los commits originales, sin ejecutar su código. No prueba el renderizado del objeto ni la autorización. Son reproducciones posteriores, no comentarios originales ni una nueva ejecución del agente.

![Tres capacidades nuevas de Singularidad 404, extraídas del contrato WorldSpec](https://raw.githubusercontent.com/davidop/academyverso-2026/65657d9c089b67d55388078569bb872ae7f6a9af/pull/184/replay-49691514987/world-capabilities.light.png)

[Galería completa de PNG en el comentario de la PR](https://github.com/davidop/academyverso-2026/pull/222#issuecomment-7755688880), sin descargar ningún fichero.

La [web oficial](https://projections.githubnext.com/) y la [galería de renderers de v0.6.0](https://github.com/githubnext/projections/blob/v0.6.0/docs/gallery.md) permiten explorar otros dominios: API, bases de datos, dependencias, infraestructura y políticas de runtime. Esos ejemplos son del proyecto upstream, no resultados nuestros.

## No es la única forma de revisar la arquitectura

Hay bastante trabajo previo que merece la pena mirar antes de construir otro sistema de análisis.

- [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) permite observar y validar dependencias en JavaScript y TypeScript. Puede ser un extractor o una comprobación especializada complementaria.
- [Structurizr](https://structurizr.com/) trabaja con modelos de arquitectura C4 como código. Es interesante como representación explícita del diseño que queremos construir, frente a la extracción de lo que ya existe.
- [e18e/action-dependency-diff](https://github.com/e18e/action-dependency-diff) está especializado en visualizar cambios de dependencias en PRs. Si solo queremos resolver ese problema, merece la pena considerar una herramienta más acotada.
- [Diagrams as Code](https://diagrams.mingrammer.com/) representa una infraestructura mediante código y genera diagramas; no equivale por sí mismo a extraer una arquitectura de dos revisiones de Git.

No he ejecutado un benchmark comparativo con estas herramientas. La diferencia que me interesa de Projections es la separación entre extractor, comparador y renderer, que permite reutilizar un mismo mecanismo de revisión sobre dominios diferentes. No significa que su extractor vaya a superar a cada herramienta especializada.

## Extractores, comparadores y vistas

La arquitectura que me convence es sencilla: un extractor lee el repositorio y produce entidades y relaciones; un comparador calcula qué se ha añadido, eliminado o modificado entre dos estados; y un renderer presenta ese cambio como grafo, tabla, imagen o visor interactivo.

La vista es una decisión sobre qué mirar: rutas, dependencias, workflows, permisos, políticas o conceptos propios de tu plataforma. En Canvas probé extractores para el orden de fases de la factoría y el registro de harnesses, además de reglas declarativas como exigir la fase de revisión cuando existe la de implementación. No sustituye a los tests de comportamiento, pero permite comprobar parte de la arquitectura de forma reproducible.

## La conclusión que me interesa

Creo que parte del problema que tenemos con el desarrollo agéntico es que hemos mejorado mucho la capacidad de generar cambios, pero seguimos utilizando mecanismos de validación que, en algunos casos, necesitan volver a interpretar todo lo que ha generado el agente.

Projections plantea una forma de introducir modelos estructurados entre ambos procesos.

No lo veo como un sustituto de CodeQL, de los tests, del code review o de una revisión humana. Tampoco creo que toda arquitectura se pueda reconstruir mediante un extractor.

Lo que sí me parece interesante es poder decidir qué aspectos de nuestro sistema queremos observar, representarlos y comparar su evolución sin tener que depender siempre de la interpretación de otro modelo.

En una Software Factory, eso abre la posibilidad de pasar de revisar únicamente el código que genera un agente a revisar también el sistema que estamos construyendo.

En los siguientes artículos de esta serie entraré en dos cuestiones por separado: cómo construir y validar proyecciones propias, y cómo llevar la comparación interactiva a la revisión de una pull request sin convertir el acceso a la evidencia en otro cuello de botella.


**Actualización del 16 de diciembre:** [AcademyVerso #223](https://github.com/davidop/academyverso-2026/pull/223) está integrada en main. La vista WorldSpec se añade al flujo normal mediante un extractor confiable de solo lectura y un publicador separado que muestra PNG en su propio comentario. La [baseline en main](https://github.com/davidop/academyverso-2026/actions/runs/49699156346) se ha generado correctamente. La [primera ejecución real autorizada del agente](https://github.com/davidop/academyverso-2026/actions/runs/49699208267), sobre la feature #197, está en curso al registrar este checkpoint; aún no acredita un comentario visual automático. El soporte nativo de PR Artifacts sigue pendiente de una release upstream.

## Referencias

- [GitHub Next Projections](https://github.com/githubnext/projections)
- [Galería de renderers](https://github.com/githubnext/projections/blob/v0.6.0/docs/gallery.md)
- [Análisis de Sulat](https://news.sulat.com/2026/12/10/github-next-projections/)
- [Primer piloto de Canvas](https://github.com/svg153/canvas-software-factory/pull/408)


En la tercera pieza uniré Projections con PR Artifacts: cómo la vista del sistema acaba viviendo junto a la evidencia en la propia pull request, y cómo he ido colaborando y validando esa vía en el ecosistema.
