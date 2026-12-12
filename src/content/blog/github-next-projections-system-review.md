---
title: "De revisar código a revisar el sistema: probando GitHub Next Projections"
description: "Qué es Projections, qué observa del software y dónde puede aportar valor al desarrollo agéntico."
date: "2026-12-10"
draft: true
tags: ["AI", "Agents", "GitHub", "Software Architecture", "CI/CD"]
series:
  id: github-next-projections
  name: "GitHub Next Projections en el AI-SDLC"
  order: 1
---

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

La [galería de Projections](https://github.com/githubnext/projections/blob/main/docs/gallery.md) contiene ejemplos de cambios en workflows, planes de Terraform, APIs y políticas. Hay diferencias que pueden entenderse mucho mejor a partir de sus relaciones que a partir de las líneas modificadas. Para otras, como un error lógico en una condición, seguiremos necesitando leer el código.

## No es la única forma de revisar la arquitectura

Hay bastante trabajo previo que merece la pena mirar antes de construir otro sistema de análisis.

- [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) permite observar y validar dependencias en JavaScript y TypeScript. Puede ser un extractor o una comprobación especializada complementaria.
- [Structurizr](https://structurizr.com/) trabaja con modelos de arquitectura C4 como código. Es interesante como representación explícita del diseño que queremos construir, frente a la extracción de lo que ya existe.
- [e18e/action-dependency-diff](https://github.com/e18e/action-dependency-diff) está especializado en visualizar cambios de dependencias en PRs. Si solo queremos resolver ese problema, merece la pena considerar una herramienta más acotada.
- [Diagrams as Code](https://diagrams.mingrammer.com/) representa una infraestructura mediante código y genera diagramas; no equivale por sí mismo a extraer una arquitectura de dos revisiones de Git.

No he ejecutado un benchmark comparativo con estas herramientas. La diferencia que me interesa de Projections es la separación entre extractor, comparador y renderer, que permite reutilizar un mismo mecanismo de revisión sobre dominios diferentes. No significa que su extractor vaya a superar a cada herramienta especializada.

## La conclusión que me interesa

Creo que parte del problema que tenemos con el desarrollo agéntico es que hemos mejorado mucho la capacidad de generar cambios, pero seguimos utilizando mecanismos de validación que, en algunos casos, necesitan volver a interpretar todo lo que ha generado el agente.

Projections plantea una forma de introducir modelos estructurados entre ambos procesos.

No lo veo como un sustituto de CodeQL, de los tests, del code review o de una revisión humana. Tampoco creo que toda arquitectura se pueda reconstruir mediante un extractor.

Lo que sí me parece interesante es poder decidir qué aspectos de nuestro sistema queremos observar, representarlos y comparar su evolución sin tener que depender siempre de la interpretación de otro modelo.

En una Software Factory, eso abre la posibilidad de pasar de revisar únicamente el código que genera un agente a revisar también el sistema que estamos construyendo.

En los siguientes artículos de esta serie entraré en dos cuestiones por separado: cómo construir y validar proyecciones propias, y cómo llevar la comparación interactiva a la revisión de una pull request sin convertir el acceso a la evidencia en otro cuello de botella.

## Referencias

- [GitHub Next Projections](https://github.com/githubnext/projections)
- [Galería de renderers](https://github.com/githubnext/projections/blob/main/docs/gallery.md)
- [Análisis de Sulat](https://news.sulat.com/2026/12/10/github-next-projections/)
- [Primer piloto de Canvas](https://github.com/svg153/canvas-software-factory/pull/408)
