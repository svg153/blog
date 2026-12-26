---
title: "¿Y si revisáramos el software por niveles, como hacemos con la arquitectura?"
description: "Multi-Level Software Review: una propuesta inspirada en C4 para revisar cambios de agentes sin perder el acceso al código."
date: "2026-12-16"
draft: true
tags: ["AI", "Agents", "Code Review", "Software Architecture", "AI-SDLC"]
---

Si una PR tiene 500 líneas, ¿deberíamos empezar siempre por la primera?

Cuando un agente escribe una funcionalidad, a menudo utilizamos otro agente para resumirla, un tercero para revisarla y finalmente una persona que tiene que decidir si puede integrarse. Lo que me gustaría cambiar no es eliminar el último paso, sino mejorar cómo llegamos a él.

En arquitectura llevamos años trabajando con representaciones a diferentes niveles de abstracción. El [C4 Model de Simon Brown](https://c4model.com/) separa contexto, contenedores, componentes y código. No necesitamos dibujar todas las clases para entender cómo encaja un sistema en su entorno.

Me interesa trasladar esa idea a la experiencia de revisión. No propongo una extensión oficial de C4 ni que un diagrama pueda reemplazar una revisión de seguridad. Propongo una manera de organizar preguntas y evidencias.


> **Alcance de estas pruebas.** Lo que cuento aquí son pruebas mías, pequeñas y sin benchmark. No deben servir como referencia ni como evidencia de que el enfoque funcione en general. Son una primera investigación sobre una idea de mucho calado: validar si merece seguir explorándose. Todavía harían falta más pruebas, en entornos más reales, con definiciones y estructuras más complejas y no solo en repositorios de prueba o laboratorio. Esos repositorios no son referentes; son bancos de ensayo.

## Una revisión que empieza por la intención

| Nivel | Pregunta | Evidencias |
| --- | --- | --- |
| 0. Intención | ¿Qué necesidad queremos resolver? | Issue, criterios de aceptación y contrato aprobado |
| 1. Sistema | ¿Qué cambia en el comportamiento observable y las fronteras? | Casos funcionales, APIs, interacción y despliegue |
| 2. Arquitectura | ¿Qué servicios, módulos o dependencias cambian? | Comparaciones estructurales, reglas y mapas |
| 3. Implementación | ¿Dónde están los cambios que merecen inspección? | AST, entidades, diffs, código y análisis estático |
| 4. Evidencia y decisión | ¿Qué sabemos, qué falta y quién decide? | Resultados vinculados a commits, riesgos y autorización |

El último nivel es transversal: podemos consultar evidencia en cualquier momento. No es necesario recorrer todos los niveles secuencialmente. Un cambio de autenticación puede exigir bajar directamente a código, y un problema de producto puede exigir volver al nivel de intención.

## Tres PRs de AcademyVerso

En [nuestro laboratorio](https://github.com/davidop/academyverso-2026/pull/222#issuecomment-7755688880) he reproducido tres cambios históricos.

- Singularidad 404 (#184): nueve registros de cambio en el mapa y seis en WorldSpec, correspondientes a tres capacidades declaradas y sus relaciones.
- Panal (#193): once registros en el mapa y dos en la nueva vista de capacidades, correspondientes a una capacidad y su relación.
- Gobernanza agéntica (#153): veintiséis registros en el mapa, dos en workflows agénticos y uno en el coordinador.

![Tres nuevas capacidades declaradas en WorldSpec](https://raw.githubusercontent.com/davidop/academyverso-2026/65657d9c089b67d55388078569bb872ae7f6a9af/pull/184/replay-49691514987/world-capabilities.light.png)

Las [ejecuciones de v0.6.0 y v0.7.0-rc.3](https://github.com/davidop/academyverso-2026/actions/runs/49691514987) produjeron iguales recuentos en estos casos. No son un benchmark de productividad ni una prueba de equivalencia completa de versiones.

Cada vista responde a una pregunta distinta. La del contrato WorldSpec ayuda a identificar qué capacidad nueva pretende incorporar la PR. El mapa señala dónde mirar. Los workflows permiten revisar cambios declarados en la ejecución y coordinación de agentes.

Ninguna de ellas confirma que un objeto cósmico se renderice correctamente. Para ello necesitamos ejecutar los tests y observar la aplicación. La [integración #223](https://github.com/davidop/academyverso-2026/pull/223) lleva el extractor al flujo habitual con código confiable, pero la primera revisión automática de una nueva PR todavía debe verificarse.

## La diferencia entre un mapa y un contrato

C4 ayuda a comunicar cómo entendemos una arquitectura. [Structurizr](https://structurizr.com/) y [LikeC4](https://github.com/likec4/likec4) permiten modelarla explícitamente. [GitHub Next Projections](https://github.com/githubnext/projections) extrae representaciones del repositorio y compara revisiones.

No son herramientas equivalentes. El modelo declarado puede contener intención que el código aún no cumple; el modelo extraído solo observa las propiedades de su extractor. Quiero poder comparar ambos cuando haya una correspondencia verificable, no asumir que un diagrama extraído refleja toda la arquitectura.

También hay herramientas especializadas que merece la pena reutilizar: [Difftastic](https://github.com/Wilfred/difftastic) ayuda a interpretar cambios sintácticos; [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) examina dependencias y reglas. Projections puede complementarlas, no sustituir cada una.

## Por qué una regla que pasa no basta

En [Canvas #479](https://github.com/svg153/canvas-software-factory/pull/479) hemos probado una regla que exige una fase review cuando existe implement. Funciona al eliminar la fase. Pero cuando conservamos review y añadimos una transición directa de implement a deliver, la regla pasa.

El análisis independiente de caminos encuentra un testigo del bypass. El [experimento](https://github.com/svg153/canvas-software-factory/actions/runs/49691771357) combina resultados nativos, SARIF y una vista HTML precalculada. Los 19 tests propios y dos casos nativos pasaron. Esta comprobación solo habla del grafo declarado, no de la ejecución efectiva del runtime.

Ese es el tipo de escalada que quiero en un sistema de revisión: una regla positiva no debe ocultar una propiedad que no ha comprobado. Y una extracción ausente no equivale a cero cambios.

## ¿Quién verifica al verificador?

La cobertura de una representación también debe comprobarse. Dos incidencias de [Projections #1452](https://github.com/githubnext/projections/issues/1452) y [#1451](https://github.com/githubnext/projections/issues/1451) muestran casos sintéticos en TypeScript en los que la salida del extractor permanecía igual aunque dejaban de compilar consumidores: al retirar miembros de exports fusionados y al convertir una reexportación de clase en una exportación solo de tipo. La reproducción utilizó el helper de TypeScript 5.9.3 en el commit `35348283`, no el CLI completo. Ambas incidencias están cerradas; eso no demuestra que cualquier versión fijada incluya las correcciones.

Me interesa distinguir cuatro preguntas que a menudo mezclamos:

| Pregunta | Qué aporta |
| --- | --- |
| Integridad | ¿Coinciden los bytes con el hash esperado? |
| Procedencia | ¿Quién produjo la evidencia, con qué versión y sobre qué revisión? |
| Corrección | ¿La prueba cubre la propiedad que queremos comprobar? |
| Autorización | ¿Quién tiene autoridad para aceptar ese resultado y permitir el cambio? |

Una extracción auténtica y vinculada al commit puede ser incompleta. Una firma válida no amplía la cobertura de un test. Una ejecución que falla antes de producir resultados tampoco equivale a una comparación sin diferencias: el [issue #1585](https://github.com/githubnext/projections/issues/1585) documenta un caso en el que el instalador no pudo resolver una versión durante el intervalo entre el cambio de versión y la publicación del release.

Para comprobar una vista de API, combinaría el resultado del extractor con un consumidor que compile antes y falle ante una ruptura deliberada. Conservaría la versión, el SHA, la salida de ambos controles y el estado de la comparación. La evidencia de que no se detectó una desviación solo vale para las propiedades que se habían definido y comprobado.

## Cómo aplicarlo sin crear más burocracia

Empezaría con una vista resumen en la conversación de la PR. Cada hallazgo debería señalar su alcance, los commits y, cuando sea posible, el archivo o entidad de origen. Al abrirlo, el revisor puede navegar a más detalle, ver la comparación, consultar los tests o abrir el diff.

El criterio para profundizar no debería ser únicamente el tamaño del cambio. Un cambio pequeño en autorización, persistencia, límites de gasto o configuración de agentes puede requerir más revisión que una refactorización extensa y bien cubierta.

Separaría cuatro estados: conforme para una propiedad específica, desviación observada, evidencia incompleta y fuera de alcance. Ninguno representa automáticamente una decisión de merge.

Este enfoque encaja con la idea de sensores computacionales y feedback que describe [Birgitta Böckeler en Harness engineering](https://martinfowler.com/articles/harness-engineering.html). La decisión humana sigue siendo parte del sistema; el objetivo es darle mejores instrumentos, no delegarla a un semáforo.


## Tres ejercicios para no creerme demasiado pronto

Antes de publicar, sometí la idea a tres ejercicios pequeños. Siguen sin ser benchmark.

En Canvas probé 10 mutaciones controladas con el extractor real: Projections detecta bien lo declarado que modela —quitar o reordenar fases, cambiar binarios—, pero no ve bypass de runtime, permisos de workflows ni harnesses no declarados. Detectar no es autorizar.

En mis automatizaciones y skills, la vista útil sería triggers, permisos, fronteras externas, capacidades de skills y procedencia upstream. Ahí el riesgo no es solo código: es superficie de ejecución y drift de instrucciones.

En el blog, con un PR sintético de 8 fallos sembrados, solo-diff detectaría con fiabilidad 2-3; multinivel con validadores y vistas, 7, quedando el claim semántico para juicio humano. N=1, fallos sembrados por mí, sin cegamiento real.

La conclusión honesta no es que multinivel gane. Es que cada nivel ve una clase distinta de fallo, y que la evidencia automatizada puede dar falsa seguridad si confundimos vista válida con propiedad comprobada.

## Qué medir antes de afirmar que funciona

Compararía revisiones de cambios equivalentes con el diff convencional y con una vista multinivel, asignando tareas y orden de manera equilibrada. Mediría el tiempo hasta localizar el cambio relevante, hallazgos válidos, errores omitidos, falsas alarmas y tiempo total de generar y consultar evidencia. Incluiría cambios de lógica invisibles para los extractores y casos de evidencia desactualizada.

Para agentes, mediría también tokens reales, llamadas a herramientas y calidad del resultado, contando extracción y preparación del contexto. No tengo todavía resultados de ese benchmark, y hasta tenerlos no afirmo mejora de productividad, calidad ni tiempo de revisión.

Me interesa llegar a un punto en el que podamos empezar una revisión por la pregunta adecuada y bajar al código cuando sea necesario. No revisar menos porque el código lo haya escrito un agente, sino revisar con mejores mecanismos para entender lo que está cambiando.
