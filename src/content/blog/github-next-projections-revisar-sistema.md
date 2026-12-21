---
title: "GitHub Next Projections: revisar el sistema, no solo el diff"
description: "Projections propone representar el software con extractores, comparadores y vistas estructurales para entender qué ha cambiado antes de entrar en el código."
date: "2026-12-21"
draft: true
tags: ["GitHub", "AI", "Agents", "Code Review", "Software Architecture"]
series:
  id: revision-trabajo-agentes
  name: "Revisar el trabajo de los agentes"
  order: 2
publishing:
  linkedin:
    commentary: |
      En la primera pieza de esta serie hablaba de PR Artifacts y del nuevo cuello de botella: generar código con agentes es cada vez más barato, revisar sigue siendo humano.

      Hoy toca la otra pregunta: ¿qué ha cambiado realmente en el sistema?

      GitHub Next Projections propone extraer modelos estructurales del software, compararlos entre commits y mostrar vistas del cambio: rutas, dependencias, workflows, políticas o arquitectura.

      No sustituye al code review. Añade una capa previa para entender el impacto antes de bajar a las líneas.

      Lo he probado en Canvas Software Factory con extractores propios y reglas declarativas. La limitación también es importante: si una vista no representa un cambio, ese cambio no aparece. Por eso hay que elegir bien qué mirar.

      Subir el nivel de abstracción sin perder el contexto. De eso va revisar el trabajo de los agentes.

      https://svg153.github.io/blog/posts/github-next-projections-revisar-sistema/
---

En la [primera pieza de esta serie](https://svg153.github.io/blog/posts/pull-request-artifacts-launch/) hablaba de GitHub Pull Request Artifacts y de un desplazamiento que ya se nota en el desarrollo con agentes: generar código es cada vez más barato y rápido, pero revisar sigue dependiendo de la atención humana.

La pregunta siguiente es inevitable. Si una pull request cambia miles de líneas, ¿cómo entendemos qué ha cambiado realmente en el sistema?

Ahí es donde me interesa [GitHub Next Projections](https://github.com/githubnext/projections).

## La filosofía: el diff no es el sistema

Un diff es una representación textual del cambio. Es preciso, pero no siempre es la mejor forma de entenderlo.

Si un agente modifica rutas, dependencias, workflows, permisos y contratos, el revisor tiene que reconstruir mentalmente el sistema a partir de fragmentos. Ese trabajo de reconstrucción es justo el que se vuelve tedioso cuando el volumen crece.

Projections propone otra capa: representar aspectos del software mediante modelos estructurados, comparar esos modelos entre dos estados y mostrar el cambio en una vista pensada para revisarlo.

No es un resumen generado por un LLM. Es una extracción determinista de una parte del sistema, comparada con otra extracción equivalente. Esa diferencia importa. Un resumen puede sonar convincente y omitir justo lo relevante. Una proyección muestra lo que su extractor sabe observar, ni más ni menos.

## Arquitectura: extractor, comparador y renderer

El modelo mental es sencillo:

```mermaid
flowchart LR
  A[Código antes] --> B[Extractor]
  C[Código después] --> D[Extractor]
  B --> E[Modelo antes]
  D --> F[Modelo después]
  E --> G[Comparador]
  F --> G
  G --> H[Vista del cambio]
```

- **Extractor**: lee el repositorio y produce entidades y relaciones. Puede observar rutas API, dependencias, jobs de GitHub Actions, políticas de seguridad o conceptos propios de tu plataforma.
- **Comparador**: calcula qué entidades y relaciones se han añadido, eliminado o modificado.
- **Renderer**: presenta ese cambio como grafo, tabla, imagen o visor interactivo.

La gracia está en que la vista no tiene que ser genérica. Podemos definir qué parte del sistema queremos vigilar.

En [Canvas Software Factory](https://github.com/svg153/canvas-software-factory) probé extractores propios para dos conceptos que una herramienta genérica no conoce: el orden declarado de las fases de la factoría y el registro de harnesses de agentes. El código se lee como datos, sin ejecutar el runner que estamos examinando.

También probé una regla declarativa sencilla: si el modelo declara la fase de implementación, debe declarar también la fase de revisión. El modelo real pasaba. Al eliminar deliberadamente la fase de revisión en un caso sintético, la regla detectaba el incumplimiento.

Esto no demuestra que en ejecución sea imposible saltarse la revisión. Para eso hacen falta tests del comportamiento real. Pero sí muestra una idea potente: parte de la arquitectura puede representarse, compararse y comprobarse de forma reproducible.

## Vistas: elegir qué mirar

Una proyección es, en el fondo, una decisión editorial sobre el sistema. Dice: esto es lo que importa revisar aquí.

Eso puede ser:

- qué rutas públicas aparecen o desaparecen;
- qué dependencias nuevas entran;
- qué workflows cambian y con qué permisos;
- qué políticas de seguridad se relajan;
- qué fases del proceso agéntico se alteran;
- qué contratos entre módulos se rompen.

La ventaja no es tener un grafo bonito. Es reducir el espacio de búsqueda del revisor. Antes de leer el diff completo, puedo ver si el cambio toca la superficie que me preocupa y decidir dónde profundizar.

La limitación es simétrica: si el extractor no representa un cambio, la vista no lo mostrará. En mis pruebas, un cambio únicamente lógico podía no aparecer en el grafo estructural. Por eso una proyección no sustituye al code review ni a los tests. Añade una capa de comprensión, no una garantía total.

## Planificado frente a construido

La idea que más me interesa para el desarrollo agéntico es comparar lo planificado con lo construido.

En un flujo con agentes solemos tener una intención, un plan, una implementación y una validación. Si parte de ese plan se representa con el mismo formato que luego extraemos del código, podemos comprobar desviaciones concretas: fases que faltan, relaciones nuevas, permisos que no estaban previstos o contratos que han cambiado.

No se trata de verificar automáticamente toda la especificación. Eso sería prometer demasiado. Se trata de que las propiedades representadas en el modelo se puedan revisar sin depender solo de otro LLM opinando sobre el diff.

Ahí Projections encaja con una forma de trabajar que me parece cada vez más necesaria: agentes que proponen, humanos que aprueban la intención, sistemas deterministas que comprueban parte del resultado y revisores que entran en el código donde el riesgo lo justifica.

## Subir la abstracción sin perder el contexto

Volvemos a la tesis de la serie. Antes el cuello de botella estaba en generar código. Ahora, con agentes, generar es más barato y rápido. El cuello de botella se desplaza a revisar, entender y validar.

La respuesta no puede ser pedir a los humanos que lean más líneas más deprisa. Tampoco aprobar a ciegas porque los tests pasan.

Necesitamos mejorar el flujo de revisión subiendo el nivel de abstracción sin perder el contexto: primero la intención, después el sistema, luego la evidencia y solo entonces el código que merece atención.

Projections aporta la capa del sistema. En la tercera pieza uniré esta idea con PR Artifacts y contaré cómo ambas piezas han empezado a trabajar juntas, también desde la colaboración y validación en el ecosistema.

## Fuentes

- [GitHub Next Projections](https://github.com/githubnext/projections)
- [Projections: Beyond change review](https://github.com/githubnext/projections/blob/main/docs/guides/beyond-review.md)
- [Canvas Software Factory](https://github.com/svg153/canvas-software-factory)
- [Primera pieza: GitHub Pull Request Artifacts](https://svg153.github.io/blog/posts/pull-request-artifacts-launch/)
