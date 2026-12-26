---
title: "Architecture-Driven Agentic Development: subir el nivel de abstracción sin perder el control del software"
description: "Una propuesta de desarrollo agéntico orientado a arquitectura, harnesses, evidencia verificable y revisión humana proporcional al riesgo."
date: "2026-12-11"
draft: true
tags: ["AI", "Agents", "Software Architecture", "AI-SDLC", "Enterprise"]
series:
  id: github-next-projections
  name: "GitHub Next Projections en el AI-SDLC"
  order: 4
---

Una de las cosas que más me interesa de cómo está evolucionando el desarrollo con agentes es que nos obliga a replantearnos en qué nivel de abstracción queremos trabajar como ingenieros.

Cada vez tenemos más herramientas para que un agente implemente una funcionalidad, ejecute las pruebas y abra una pull request. Y en determinados proyectos podemos plantearnos incluso que todo el código nuevo lo escriban los agentes.

Pero hay algo que me sigue preocupando. Si para validar cada cambio tenemos que reconstruir mentalmente todo lo que ha generado el agente, ¿hemos subido realmente el nivel de abstracción o hemos trasladado el trabajo de escribir código a revisarlo?

No creo que la respuesta sea dejar de revisar código. Tampoco creo que, porque una aplicación funcione de extremo a extremo, podamos dar por hecho que estamos construyendo un sistema que podremos mantener y evolucionar durante años.

## Entre revisar cada línea y tratar el software como una caja negra

Tenemos dos extremos. En uno delegamos la implementación, pero seguimos leyendo cada línea con la misma intensidad que antes. En el otro verificamos únicamente que el usuario puede completar una funcionalidad y dejamos de prestar atención a cómo está construido el sistema.

El primero limita el beneficio de la automatización. El segundo puede funcionar en un prototipo, pero me parece una mala base para un sistema enterprise con requisitos de seguridad, aislamiento, disponibilidad, trazabilidad y mantenimiento.

Lo que quiero explorar es un punto intermedio: trabajar principalmente a nivel de arquitectura y de intención, con capacidad de bajar al código cuando el riesgo, la evidencia o una desviación del diseño lo requieran.

No es una abstracción que oculte el software. Es una abstracción que nos permite entenderlo desde diferentes niveles.

## No partimos de cero

El artículo de OpenAI [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) muestra un experimento en el que el código de una aplicación fue generado por agentes y el trabajo de los ingenieros pasó a centrarse en hacer que ese sistema pudiera ser desarrollado y comprobado por los propios agentes. Es un caso concreto, no evidencia de que cualquier equipo pueda dejar de escribir o revisar código.

Me parece especialmente interesante relacionarlo con el artículo de Birgitta Böckeler [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html). Distingue las guías que orientan al agente antes de actuar y los sensores que detectan problemas después. También separa controles computacionales de controles inferenciales, como una revisión con otro LLM.

Y hay un concepto anterior a todo esto que creo que debemos recuperar: las [architectural fitness functions](https://www.thoughtworks.com/en-us/radar/techniques/architectural-fitness-function). La arquitectura evolutiva ya planteaba verificar determinadas características de un sistema de manera continua, en lugar de esperar a una revisión arquitectónica puntual.

No pretendo presentar estos conceptos como nuevos. Lo que quiero investigar es cómo unirlos en un flujo de desarrollo agéntico donde la arquitectura, la intención y la evidencia formen parte del ciclo de trabajo.

## De automatizar operaciones a gobernar un proceso de entrega

El experimento de [Liran Tal con GitHub Agentic Workflows](https://lirantal.com/blog/building-a-software-factory-with-github-agentic-workflows) es una buena manera de ver la diferencia. Configura dos operaciones acotadas: revisar una PR y llevar una issue a una propuesta de implementación. Separa el agente del publicador, fija las revisiones del repositorio y restringe los efectos que se pueden solicitar. Sus primeros intentos de revisión fallaron porque la política de integridad del gateway MCP impedía leer el diff. Corrigió la configuración, pero no presenta esa corrección como una revisión real ya completada.

Me parece importante porque una factoría no debería confundir el permiso para leer código con el permiso para obedecer instrucciones que aparecen en él, ni el permiso para proponer una modificación con el permiso para integrarla. Incluso una ejecución del agente que termina sin error puede no haber producido la evidencia requerida.

Con Canvas estoy explorando otra capa del mismo problema. No quiero sustituir GitHub Actions ni GH-AW. Quiero que un controlador pueda decidir qué trabajo está listo, qué dependencias lo bloquean, qué evidencia necesita para continuar y cuándo debe detenerse. La ejecución puede delegarse a distintos harnesses. Las comprobaciones que se pueden expresar en código no necesitan otro LLM.

| Responsabilidad | Diseño que quiero explorar |
| --- | --- |
| Planificar | Intención, criterios de aceptación, dependencias y presupuesto |
| Ejecutar | Agentes o automatización convencional según la tarea |
| Verificar | Evidencia independiente ligada a la versión exacta del resultado |
| Autorizar | Política y aprobación proporcionada al riesgo, fuera del implementador |
| Continuar o parar | Estado durable, resultado verificable y condición de parada |

Una parte de este flujo existe ya en el [runner de Canvas](https://github.com/svg153/canvas-software-factory/blob/main/docs/architecture.md). Otra parte todavía es una hipótesis de integración. El orden de las responsabilidades importa más que el número de agentes.

## Gobernar una factoría no es lo mismo que ejecutar su grafo

Dos proyectos publicados ayudan a distinguir estas responsabilidades. En [OSS Factory](https://github.com/lirantal/oss-factory), Liran Tal mantiene una factoría declarativa (Factory as Code) con un manifiesto, catálogo de workflows, reglas de acceso y mecanismos de validación y recuperación. Su documentación separa las definiciones publicadas que ejecuta Overcut de los compiladores que todavía trabajan en modo shadow. Fusionar un cambio en el repositorio de configuración no implica activar automáticamente un workflow.

Por otro lado, [Zeroshot](https://github.com/the-open-engine/zeroshot) propone un grafo JSON tipado, separado del plan que vincula cada nodo a un agente, modelo o script. Su documentación describe límites de ciclos, evaluaciones paralelas, decisiones a partir de veredictos estructurados, comprobaciones estáticas y estado local persistente. Eso es interesante para delegar una ejecución concreta sin pedir al mismo agente que decida también cuándo ha terminado.

Me parece importante diferenciar tres cosas:

| Capa | Responsabilidad |
| --- | --- |
| Gobierno e intención | Decidir qué trabajo se autoriza, con qué arquitectura, permisos, presupuesto y condiciones de parada |
| Motor de ejecución | Ejecutar el grafo, gestionar los reintentos, lanzar herramientas y registrar transiciones |
| Evidencia y observación | Comprobar qué ocurrió realmente, qué propiedades se verificaron y qué sigue sin demostrarse |

En mi caso mantendría Canvas como plano de control y exploraría Zeroshot como uno de los posibles motores de ejecución, no como sustituto automático de Canvas, Open Factory Spec o Projections. Un motor determinista decide el siguiente paso según unas reglas, pero no garantiza por sí solo la calidad de un veredicto, el aislamiento de las credenciales ni la autorización para integrar el cambio.

También me interesa [Factory Feed v1](https://github.com/the-open-engine/zeroshot/blob/7e4c99f2388871a9a87f75682766db64a0dc3340/docs/world/factory-feeds.md), el contrato JSON que utiliza Zeroshot World para visualizar factorías de distintos backends. La documentación permite cargar un fichero o un adaptador ejecutable y describe grafos, ejecuciones, operaciones y cronologías. Las visualizaciones podrían ayudarnos a entender cómo evoluciona una ejecución sin depender de un único motor. No son una prueba de conformidad ni sustituyen un registro auditable ligado al commit. La [exportación pública sanitizada](https://github.com/the-open-engine/zeroshot/blob/7e4c99f2388871a9a87f75682766db64a0dc3340/docs/world/embedding.md) tiene límites relevantes: no admite feeds de factoría o agentes y elimina los registros operativos. Tampoco he validado un adaptador Canvas o GitHub Actions.

Los autores de Zeroshot publican resultados de ReviewBench y ProgramBench que justifican estudiar la revisión independiente y los ciclos de reparación. Son resultados de sus propios experimentos, no una réplica independiente ni una comparación con Canvas. Para evaluar el motor utilizaría la misma tarea, baseline, presupuesto, criterios de aceptación y controles negativos. Mediría también cuándo el sistema bloquea correctamente una entrega, y distinguiría el coste marginal de inferencia del consumo de una suscripción existente.

## Architecture-Driven Agentic Development

Utilizo este nombre como una hipótesis de trabajo, no como una metodología formal ni una reivindicación de haber inventado el concepto.

La idea es que el agente no reciba solamente una funcionalidad que implementar. Reciba también el contexto del sistema, los límites que debe respetar y una representación de qué propiedades deberían cambiar y cuáles deberían mantenerse.

```mermaid
flowchart TD
  A[Discover: sistema actual] --> B[Plan: intención y arquitectura objetivo]
  B --> C[Grill: riesgos, límites y aprobación]
  C --> D[Implement: agentes y harness]
  D --> E[Evidence: tests, capturas, modelos]
  E --> F[Review: estructura, reglas y comportamiento]
  F --> G{Desviación o riesgo}
  G -->|Sí| H[Revisión de código y corrección]
  H --> D
  G -->|No| I[Decisión humana según riesgo]
  I --> J[Integración y observación]
  J --> A
```

En [Canvas Software Factory](https://github.com/svg153/canvas-software-factory) he empezado a probar algunas de estas piezas con GitHub Next Projections. Todavía no tenemos implementado todo ese ciclo. Tenemos extractores propios, una regla estructural, comparaciones controladas y un adaptador de revisión opcional.

Por ejemplo, hemos comprobado que se puede representar el orden declarado de las fases de una factoría y comparar esa representación con otra. Una regla puede detectar que falta la fase de review. Eso no demuestra que la implementación del runner impida saltársela; para esa propiedad necesitamos otra prueba.

Esta distinción es importante. La arquitectura que queremos tener, la arquitectura que el código declara y lo que realmente sucede en ejecución no son lo mismo.

### Tres tipos de evidencia

- **Intención:** especificación, decisiones arquitectónicas, modelo objetivo, invariantes y criterios de aceptación.
- **Implementación:** diferencias estructurales entre revisiones, dependencias, cambios de contratos, permisos declarados y resultados de tests.
- **Comportamiento:** pruebas de extremo a extremo, capturas reales, trazas, casos negativos, métricas y observaciones de runtime.

Ninguna de las tres debería sustituir a las demás. Si un agente cambia el cálculo de un importe y conserva los mismos módulos y relaciones, una proyección arquitectónica puede no detectar nada. Un test de dominio tiene que cubrir ese comportamiento.

### Una prueba con el modelo definido antes del código

Para no quedarnos en una comparación construida después de implementar, he preparado un segundo experimento en la [PR #423 de Canvas](https://github.com/svg153/canvas-software-factory/pull/423).

Partimos de un pequeño sistema ficticio de precios. En la [revisión previa a implementar](https://github.com/svg153/canvas-software-factory/commit/d7e44a12afc625395b1143948bcd64075eb726af) quedaron registrados la arquitectura actual, la objetivo y los tests de aceptación. El cambio introduce una política de precios entre el punto de entrada y el cálculo de impuestos.

La [ejecución real](https://github.com/svg153/canvas-software-factory/actions/runs/48693228294) produjo cuatro resultados:

| Caso | Comparación con el plan | Pruebas funcionales |
| --- | --- | --- |
| Implementación correcta | Sin desviaciones | Pasan |
| Dependencia directa prohibida | Detectada por el comparador y la regla | Pasan |
| Error de cálculo sin cambio de dependencias | Sin desviaciones | Fallan |
| Cambio posterior de la intención | Rechazado por la verificación del plan | No aplica |

Hay cuatro cambios estructurales previstos y ninguno adicional en la implementación correcta. Las dos primeras ejecuciones también revelaron errores en la configuración de Projections: el scope no admite globs y la regla necesitaba indicar el alcance directo. Los corregí y registré los hashes antes y después, sin modificar la intención ni los tests de aceptación originales.

Se pueden consultar el [HTML de la implementación](https://github.com/svg153/canvas-software-factory/actions/runs/48693228294/artifacts/16476124903), el [HTML de la desviación](https://github.com/svg153/canvas-software-factory/actions/runs/48693228294/artifacts/16478360024) y el [paquete completo de evidencias](https://github.com/svg153/canvas-software-factory/actions/runs/48693228294/artifacts/16477067613). Los archivos de Actions caducan el 10 de enero de 2027; la PR y el código permiten reproducirlos.

El experimento utiliza un extractor limitado a imports estáticos de este ejemplo. La implementación está realizada por un asistente, pero no es una ejecución autónoma de todas las fases de Canvas. Tampoco hay una aprobación humana independiente del plan. Son dos condiciones que todavía debemos probar antes de convertir esto en un mecanismo de gobernanza.

### Separar intención, aprobación e implementación

Una evolución del laboratorio ya está incorporada en el runner de Canvas: la [PR #424](https://github.com/svg153/canvas-software-factory/pull/424) añade un modo opcional que vincula la topología objetivo, los SHA del repositorio y las huellas del plan a un contrato con firma Ed25519. La firma de un operador externo permite avanzar de Grill a Issues; la revisión estructural posterior sigue siendo informativa, no una autorización de merge.

En la [PR #425](https://github.com/svg153/canvas-software-factory/pull/425) he probado una primera interfaz de inspección de ese contrato. Una ejecución de Chromium contra el servidor real de Canvas muestra tres situaciones: firma pendiente, firma de prueba válida y modificación del plan tras la firma. También comprueba que una petición sin token sea rechazada. [Ejecución y capturas](https://github.com/svg153/canvas-software-factory/actions/runs/48701191059) (los artefactos caducan a los 30 días).

No es aún una aprobación humana independiente ni una ejecución autónoma completa de un agente. La firma prueba posesión de una clave; el operador, el firmante y el controlador deben estar aislados del implementador para que el mecanismo aporte una frontera de confianza. Y un contrato que solo describe topología no sustituye los tests de comportamiento, los controles de seguridad ni la revisión de código cuando el riesgo lo requiere.

La validación posterior del commit [bedd2763](https://github.com/svg153/canvas-software-factory/commit/bedd2763f6fdd089c16ee23a2f001f79bd9d0edb) pasó tanto en el [workflow de contrato y navegador](https://github.com/svg153/canvas-software-factory/actions/runs/48701354946) como en la [validación general](https://github.com/svg153/canvas-software-factory/actions/runs/48701355001). El [artefacto de navegador](https://github.com/svg153/canvas-software-factory/actions/runs/48701354946/artifacts/16480448335) caduca el 10 de enero de 2027. La PR seguía en borrador al comprobar estos resultados.

Conviene distinguir tres decisiones: comprobar la integridad del contrato, autorizar una transición del proceso y aprobar el cambio de software. Una firma válida no demuestra que alguien haya entendido el diseño ni que la implementación sea segura. El panel es una instantánea de solo lectura, no una interfaz de aprobación.

El [ADR 0008 de Canvas](https://github.com/svg153/canvas-software-factory/blob/main/docs/adr/0008-contract-approval-identity.md) recoge además un fallo operativo del piloto: el flujo llegó al checkpoint de aprobación, pero el operador no tenía aprovisionada la clave necesaria. El contrato congelaba correctamente su contenido; el transporte de la aprobación era el problema. El runner admite ahora una variante local que vincula un login de GitHub permitido al digest exacto del contrato. No es todavía un review APPROVE nativo ni una regla de environment verificada en GitHub. Si el mismo agente puede escribir el estado o utilizar las credenciales del operador, esa separación no basta. La decisión de delegar la identidad a la plataforma es compatible con mantener la integridad del contenido fuera del modelo.

El propio proyecto Projections ya describe la comparación de un modelo deseado con el estado construido en su [guía beyond review](https://github.com/githubnext/projections/blob/v0.4.0/docs/guides/beyond-review.md). Lo que estoy explorando aquí es cómo integrar esa capacidad con un contrato firmado y controles negativos reproducibles dentro de un flujo agéntico.

## La evidencia es parte de la entrega

En [Your job is to deliver code you have proven to work](https://simonwillison.net/2025/Dec/18/code-proven-to-work/), Simon Willison insiste en que entregar una PR sin haber demostrado su funcionamiento desplaza el esfuerzo al revisor. Propone acompañar el cambio de pruebas, demostraciones y, cuando sea útil, capturas o grabaciones.

Creo que podemos aplicar esa idea también a la arquitectura.

Imaginemos una PR de un agente que incorpora una nueva API. Además de describirla, la PR presenta los cambios en su contrato, qué dependencias se han añadido, las reglas verificadas, el resultado de las pruebas y una captura de la ejecución. El revisor puede empezar por esos elementos y profundizar en el código cuando sea necesario.

Ya he probado una parte de esta experiencia en [una PR real](https://github.com/svg153/canvas-software-factory/pull/413#issuecomment-7603733351): Projections genera una comparación visual y un HTML autocontenido, y GitHub Actions publica su enlace directamente en la conversación de la PR.

![Diff estructural de un workflow real](https://raw.githubusercontent.com/svg153/canvas-software-factory/507e1b9f4fd2486aee47e2cb651458ce1b0d15ed/pr-ci-diff.light.png)

No basta con adjuntar evidencias. Hay que saber quién las produjo, para qué commit, con qué versión de la herramienta y qué propiedades se comprobaron. Una captura creada por el agente es útil para entender el resultado; una prueba independiente, reproducible y vinculada al SHA aporta otro tipo de confianza.

En las pruebas con Issue Artifacts he encontrado incluso un ejemplo de por qué importa esa distinción: el HTML embebido devuelto por la API no coincidía byte a byte con el original, mientras que el archivo individual de Actions sí conservaba su hash. La evidencia debería permitir comprobar esas diferencias, no ocultarlas.

## Cuando declarar una revisión no es suficiente

En el [ejemplo genérico de Canvas #479](https://github.com/svg153/canvas-software-factory/pull/479) hemos añadido una prueba complementaria. El modelo inicial declara implementación, revisión y entrega. Una variante elimina review. Otra conserva review, pero añade una transición directa de implement a deliver.

La [ejecución con Projections v0.6.0](https://github.com/svg153/canvas-software-factory/actions/runs/49687756070) confirma una diferencia importante: la regla nativa de existencia avisa cuando desaparece review, pero pasa si review sigue declarada aunque exista el bypass. Un análisis independiente de alcanzabilidad sobre el grafo declarado encuentra el camino que evita revisión y lo muestra en un HTML de conformidad. Los 15 tests del laboratorio y los casos nativos pasan. Es una propiedad del modelo, no una prueba de que el runtime ejecute o impida esos caminos.

Con [Issue Artifacts](https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/) y la [preview de PR Artifacts](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/) podemos plantear una interfaz para la intención y otra para la evidencia del resultado. El contrato canónico y la autorización no deben depender de una página mutable. El [release v0.8.0 de Projections](https://github.com/githubnext/projections/blob/v0.8.0/CHANGELOG.md) ya incluye publicación nativa de PR Artifacts vinculada al head y limpieza condicionada a comparaciones completas y actuales. Es una capacidad upstream publicada, no una prueba de que nuestro flujo la haya adoptado y verificado en la interfaz real; no necesitamos duplicarla. El prototipo de Canvas se centra en conformidad, alcance, testigos y límites, no en reimplementar el motor.

## ¿Qué papel queda para el humano?

En un entorno enterprise, el objetivo no sería aprobar más PRs simplemente porque se generan más rápido. El objetivo sería dedicar el esfuerzo humano a las decisiones que realmente requieren conocimiento del negocio, del sistema y del riesgo.

Una modificación de documentación no necesita el mismo tipo de revisión que un cambio en la autorización, una migración de datos o un cálculo financiero. Tampoco todos los sensores deben ejecutar un modelo de IA: una regla determinista puede ser más barata, reproducible y fácil de auditar para una propiedad bien definida.

La revisión con IA puede complementar esa evidencia, no convertirse en la única autoridad que decide si otra IA ha hecho bien su trabajo.

Y cuando tengamos que bajar al código, debemos poder hacerlo. Que un agente genere una implementación no elimina la responsabilidad de comprenderla cuando investigamos un fallo, una vulnerabilidad o una decisión de diseño.

## Evidencias precalculadas y distintas dimensiones de revisión

En el [laboratorio de AcademyVerso](https://github.com/davidop/academyverso-2026/pull/222) he reproducido tres PRs históricas del desarrollo agéntico: #184 (Singularidad 404), #193 (Panal) y #153 (gobernanza). La [misma ejecución](https://github.com/davidop/academyverso-2026/actions/runs/49691514987) ha pasado con v0.6.0 y v0.7.0-rc.3, con los mismos recuentos en las cinco vistas evaluadas: 9/11/26 cambios de repository-map; 6 y 2 cambios de la vista WorldSpec (3 y 1 nuevas capacidades, respectivamente, más sus relaciones); #153 muestra también 2 cambios de agentic-workflows y 1 del coordinador. La vista WorldSpec lee estáticamente el literal FEATURES de los commits originales, sin ejecutar su código. No prueba el renderizado del objeto ni la autorización. Son reproducciones posteriores, no comentarios originales ni una nueva ejecución del agente.

En [#1181](https://github.com/githubnext/projections/issues/1181#issuecomment-7755272265), el mantenedor confirmó que un modo precalculado puede ser interesante para comparaciones grandes. Nuestra nueva iteración de #479 consume la comparación nativa y SARIF, presenta un número acotado de filas, indica las omisiones y conserva los hashes de los documentos. La [CI del prototipo](https://github.com/svg153/canvas-software-factory/actions/runs/49691771357) pasó 19 tests propios y dos casos nativos, y generó ambos HTML a partir de resultados reales del CLI. La prueba de 1.000 filas es sintética y verifica que se muestran solo 60 sin ocultar el total. Sigue siendo experimental; no demuestra rendimiento a escala, compatibilidad con la pestaña real de GitHub ni autenticidad de una aprobación.

## La factoría también tiene que saber parar

Otro de los problemas que he encontrado no estaba relacionado con una limitación del modelo. Si después de cada implementación volvemos a pedir al agente que audite todo el repositorio y cree más tareas hasta que la cola esté vacía, la propia auditoría vuelve a alimentar esa cola.

En el [análisis de convergencia de Canvas](https://github.com/svg153/canvas-software-factory/blob/main/docs/audit-convergence.md) quedaron recogidas las causas y las correcciones: huella de hallazgos para evitar duplicados, registro de cobertura, presupuesto decreciente, contrato de evidencia por eje y manifiesto de continuación. El [epic #352](https://github.com/svg153/canvas-software-factory/issues/352) está cerrado y el guard tiene pruebas de parada cuando no aparecen nuevos hallazgos materiales. Eso no demuestra que haya desaparecido toda la deuda técnica ni que cualquier auditoría vaya a converger; demuestra que el proceso cuenta con una condición de parada explícita y evaluable.

## Qué necesitamos medir

No considero demostrado que este planteamiento reduzca el tiempo de revisión. Para eso quiero comparar PRs equivalentes con y sin evidencia estructural, medir el tiempo hasta comprender el cambio, los hallazgos válidos, los defectos omitidos, el tiempo de revisión activa y el coste de producir esas evidencias.

También quiero comparar herramientas de propósito diferente: modelos declarados de arquitectura, extractores estáticos y diagramas inferidos por LLM. No todas observan las mismas propiedades y no sería justo medirlas como si lo hicieran.

El [laboratorio público](https://github.com/svg153/canvas-software-factory/issues/419) plantea casos reproducibles con cambios estructurales y defectos de lógica que el modelo no puede ver. Es el inicio de la investigación, no un benchmark concluido.

Para evaluar el proceso completo compararía la misma tarea, con el mismo punto de partida y criterios de aceptación, en tres rutas: implementación y revisión convencionales, operaciones agénticas acotadas y un flujo gobernado por un contrato de arquitectura. Además de los defectos detectados, mediría el tiempo humano, reintentos, consumo de inferencia, coste de CI y coste por cambio finalmente aceptado. Incluiría pruebas donde el diff no se puede leer, cambia el SHA, falta una comprobación o el publicador no puede escribir. Un bloqueo correcto no es un defecto del sistema de control ni una entrega exitosa: tiene que contabilizarse como un resultado distinto.

## La conclusión que me interesa

No sé si el futuro de todos los equipos será un entorno donde el 100 % del código lo generen los agentes. Pero si nos acercamos a ese escenario, creo que necesitaremos mejores maneras de entender, planificar y verificar el software.

El trabajo de ingeniería no desaparece por subir el nivel de abstracción. Cambia dónde ponemos el esfuerzo.

Lo que me gustaría conseguir es que podamos trabajar a nivel de intención y arquitectura sin convertir el sistema en una caja negra, con evidencia suficiente para decidir cuándo podemos confiar en un cambio y cuándo tenemos que volver a bajar al detalle.


**Actualización del 18 de diciembre:** [AcademyVerso #223](https://github.com/davidop/academyverso-2026/pull/223) está integrada en main y la [baseline](https://github.com/davidop/academyverso-2026/actions/runs/49699156346) se generó correctamente. La ejecución autorizada de la feature #197 produjo una rama y un [issue de fallback #224](https://github.com/davidop/academyverso-2026/issues/224), no una PR: Actions no tenía permiso para crearla. El informe declara 85 tests del Worker y 17 de WorldSpec, pero la prueba de render no pudo ejecutarse por una dependencia ausente y un error TLS; tampoco hubo evaluación visual de navegador o GPU. No lo considero una demostración end-to-end ni evidencia de publicación automática de una proyección en una PR real. Igual que en el experimento de Liran, saber por qué un proceso no concluye es parte del resultado.

## Referencias

- [Liran Tal, A Software Factory Experiment with GitHub Agentic Workflows](https://lirantal.com/blog/building-a-software-factory-with-github-agentic-workflows)
- [Liran Tal, OSS Factory y Factory as Code](https://github.com/lirantal/oss-factory)
- [Zeroshot, motor de grafos](https://github.com/the-open-engine/zeroshot)
- [Zeroshot World, Factory Feed v1](https://github.com/the-open-engine/zeroshot/blob/7e4c99f2388871a9a87f75682766db64a0dc3340/docs/world/factory-feeds.md)
- [Zeroshot World, embedding y exportación pública](https://github.com/the-open-engine/zeroshot/blob/7e4c99f2388871a9a87f75682766db64a0dc3340/docs/world/embedding.md)
- [ReviewBench, resultados de los autores](https://zeroshot.sh/blog/multi-harness-review/)
- [ProgramBench, resultados de los autores](https://zeroshot.sh/blog/review-loop/)
- [Canvas, arquitectura del runner](https://github.com/svg153/canvas-software-factory/blob/main/docs/architecture.md)
- [Canvas, convergencia de auditorías](https://github.com/svg153/canvas-software-factory/blob/main/docs/audit-convergence.md)
- [Canvas, ADR 0008](https://github.com/svg153/canvas-software-factory/blob/main/docs/adr/0008-contract-approval-identity.md)
- [OpenAI, Harness engineering](https://openai.com/index/harness-engineering/)
- [Birgitta Böckeler, Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)
- [Martin Fowler, Agentic Engineering](https://martinfowler.com/bliki/AgenticEngineering.html)
- [Thoughtworks, Architectural fitness function](https://www.thoughtworks.com/en-us/radar/techniques/architectural-fitness-function)
- [Simon Willison, Your job is to deliver code you have proven to work](https://simonwillison.net/2025/Dec/18/code-proven-to-work/)
- [GitHub Next Projections](https://github.com/githubnext/projections)
- [Sulat, práctica con Projections](https://news.sulat.com/2026/12/10/github-next-projections/)
- [Canvas: comparación y reglas](https://github.com/svg153/canvas-software-factory/pull/410)
- [Canvas: integración runner](https://github.com/svg153/canvas-software-factory/pull/411)
- [Canvas: experiencia de revisión y HTML](https://github.com/svg153/canvas-software-factory/pull/413)
- [GitHub: Issue Artifacts GA](https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/)
