---
title: "De revisar código a revisar el sistema: probando GitHub Next Projections"
description: "Qué aporta Projections a una Software Factory agéntica, cómo construir extractores propios y qué hemos comprobado en GitHub Actions frente a lo que todavía queda por validar."
date: "2026-12-10"
draft: true
tags: ["AI", "Agents", "GitHub", "Software Architecture", "CI/CD"]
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

## Lo que he querido comprobar con mi Software Factory

En [Canvas Software Factory](https://github.com/svg153/canvas-software-factory) tengo un runner que organiza el trabajo de los agentes alrededor de varias fases: discover, plan, grill, issues, implement y review.

El propio repositorio también declara los harnesses con los que puede trabajar. Me parecía un buen caso para empezar porque son dos conceptos que un extractor genérico de Projections no conoce.

La [PR #408](https://github.com/svg153/canvas-software-factory/pull/408) introduce un primer piloto con dos proyecciones:

- `factory-pipeline`: extrae la declaración del orden de las fases y sus relaciones de orden.
- `agent-topology`: extrae el registro declarado de harnesses y si admiten ejecución headless.

En los dos casos el código fuente se lee como datos. No se importa ni se ejecuta el runner que estamos examinando.

Hay un matiz importante. El orden declarado de las fases no demuestra que el runner aplique correctamente todas las transiciones ni que un gate no se pueda saltar. Y saber que un harness admite ejecución headless no nos dice cuáles son sus permisos efectivos.

Son dos proyecciones pequeñas a propósito. Prefiero empezar por algo cuya cobertura pueda explicar que presentar un grafo de arquitectura que parezca mucho más completo de lo que realmente es.

### Cómo se define una proyección propia

La definición vive en `.github/projections/`. Para este ejemplo he utilizado un extractor en Node.js y el renderer de grafos que ya incluye Projections.

```json
{
  "id": "factory-pipeline",
  "title": "Declared factory phase order",
  "extractor": {
    "command": [
      "node",
      ".github/projections/factory-model/extract.mjs",
      "pipeline"
    ],
    "access": "files"
  },
  "renderer": "graph"
}
```

La definición completa de la PR incluye también las fuentes y el ámbito de lectura. El extractor recibe una petición JSON por stdin y devuelve entidades y relaciones. Los IDs tienen que ser estables entre revisiones.

Podemos utilizar nuestros propios extractores sin tener que hacer un fork de Projections ni desarrollar un visor nuevo.

### Qué hemos medido hasta ahora

La [primera ejecución de GitHub Actions](https://github.com/svg153/canvas-software-factory/actions/runs/48658497893) utilizó Projections 0.4.0, descargado y comprobado contra un SHA-256 fijado en el workflow.

| Comprobación | Resultado observado |
| --- | --- |
| Tests unitarios de los extractores | 6 de 6 correctos |
| Extracción de las fases de la factoría | 0,429 segundos |
| Extracción del registro de harnesses | 0,420 segundos |
| Validación de ambos documentos con el CLI | Correcta |
| Comparación de extracciones JSON editadas | Falló en el primer intento |

Los tiempos son los de una ejecución concreta del comando `show` en ese runner. No miden el pipeline completo ni permiten concluir que el code review vaya a ser un porcentaje determinado más rápido. Tampoco he medido un ahorro de tokens.

El fallo de la última prueba es interesante. Cuando pasamos documentos que contienen el resultado crudo del extractor, en lugar de documentos guardados por Projections, el CLI necesita que identifiquemos la proyección con `-p`. El piloto se ha corregido para incluir ese identificador.

La [segunda ejecución](https://github.com/svg153/canvas-software-factory/actions/runs/48658666588), ya con esa corrección, pasó completamente. Las extracciones tardaron 0,390 y 0,387 segundos, respectivamente. Repetir las extracciones no produjo cambios y el CLI detectó la desviación cuando eliminamos deliberadamente la fase `review` del modelo planificado. Es una prueba sintética controlada, no una desviación descubierta en producción.

También se ejecutaron una comparación de GitHub Actions sobre dos commits (0,398 segundos) y el comando de exploración histórica con `--sweep` (código de salida 0). Eso comprueba que podemos ejecutar esos mecanismos, aunque todavía no hemos medido su cobertura sobre un historial representativo. La [CI general de la factoría](https://github.com/svg153/canvas-software-factory/actions/runs/48658666534) pasó y los [artefactos del piloto](https://github.com/svg153/canvas-software-factory/actions/runs/48658666588/artifacts/16461592686) contienen las evidencias JSON (retención de siete días).

## ¿Y si la arquitectura formase parte del plan?

Hasta aquí podríamos decir que Projections es otra herramienta de revisión. Pero creo que su encaje en un AI-SDLC puede ir algo más allá.

En un flujo de Spec-Driven Development normalmente tenemos una especificación, un plan, una implementación y una validación. Lo que me interesa explorar es si una parte de ese plan se puede representar con el mismo formato que luego utilizaremos para comprobar el código.

```mermaid
flowchart TD
  D[Discover: modelo actual] --> P[Plan: modelo objetivo]
  P --> G[Grill: revisar el diseño]
  G --> I[Implementación]
  I --> B[Modelo extraído del código]
  P --> C[Comparación]
  B --> C
  C --> R[Review: desviaciones]
```

La [documentación de Projections](https://github.com/githubnext/projections/blob/v0.4.0/docs/guides/beyond-review.md) contempla este enfoque: extraer el estado actual, preparar una extracción con el estado deseado y comparar ambas.

Por ejemplo:

```bash
projections show -p factory-pipeline --trust \
  --output current.extraction.json

# Preparar una extracción que represente el diseño aprobado.

projections compare -p factory-pipeline \
  --before-extraction current.extraction.json \
  --after-extraction planned.extraction.json
```

Después de implementar, se podría hacer lo mismo comparando el plan aprobado con la extracción del código construido.

La ventaja no es que podamos verificar automáticamente toda la especificación. Eso no es lo que hace Projections. La ventaja es que las propiedades que sí están representadas en el modelo pueden comprobarse de forma reproducible.

## Una segunda prueba: revisar las PRs de AcademyVerso

Otro de los casos que estoy explorando es [AcademyVerso](https://github.com/davidop/academyverso-2026), un proyecto con workflows agénticos que generan propuestas de implementación y las someten a revisión.

Ya teníamos una revisión de Haiku separada de la implementación, además del code review y los mecanismos de riesgo existentes.

La [PR #218](https://github.com/davidop/academyverso-2026/pull/218) añade una revisión estructural independiente, inicialmente advisory. Utiliza cuatro proyecciones built-in para observar el coordinador, el CI, los agentic workflows y el mapa de archivos.

No estoy planteando sustituir Haiku por Projections. Son cosas distintas. Haiku puede encontrar problemas de lógica que no estén representados en una proyección, mientras que Projections puede mostrar cambios estructurados sin inferencia.

Una de las cuestiones que más cuidado requiere es la confianza. Si la PR cambia la definición del revisor o puede sustituir el helper que se ejecuta, estamos dejando que el código evaluado modifique su propio mecanismo de evaluación.

Por eso la revisión debe utilizar las definiciones del commit base y mantener el código de la PR como datos, sin activar `--trust` sobre código no confiable.

En la [ejecución de validación](https://github.com/davidop/academyverso-2026/actions/runs/48657984068) han pasado 188 tests (101 de Planet Factory y 87 de Feature Factory) y la compilación. El workflow estructural de esa PR estaba omitido por sus condiciones de ejecución. Todavía no lo utilizaría como prueba de que una PR real generada por el agente haya recorrido de principio a fin el nuevo revisor.

## Qué más probaría antes de integrarlo de forma general

Hay tres capacidades que me gustaría comprobar con más detalle.

La primera es el análisis histórico con `explore --sweep`. Cuando una Software Factory empieza a trabajar sobre un repositorio existente, no solo interesa saber cómo está construido hoy. También puede aportar contexto entender qué dimensiones han cambiado durante las últimas iteraciones.

La segunda son las reglas estructurales. En la versión 0.4.0 ya está documentado `projections enforce`, que evalúa reglas declarativas sobre un modelo de estado y puede exportar resultados SARIF. No equivale a comparar dos estados y tampoco garantiza que una proyección cubra todas las propiedades relevantes. La procedencia de las reglas también importa: para evaluar una PR con una política confiable se puede explorar la evaluación de una extracción JSON mediante `--from` desde un checkout base. Antes de construir un DSL propio para políticas de arquitectura, comprobaría qué se puede reutilizar de ahí y cómo separar las reglas confiables de la revisión que se está evaluando.

Y la tercera es MCP. Si todos los agentes tienen acceso al mismo modelo estructural, podríamos evitar que cada uno tenga que reconstruirlo por su cuenta. Pero no daría por hecho que MCP es la mejor vía: también podemos precalcular la extracción, guardar una caché asociada al commit y entregarla al agente cuando la necesite.

En los tres casos quedan pruebas pendientes: cobertura histórica, comportamiento ante errores, reglas, coste real de ejecución y distribución de proyecciones personalizadas.

## La conclusión que me interesa

Creo que parte del problema que tenemos con el desarrollo agéntico es que hemos mejorado mucho la capacidad de generar cambios, pero seguimos utilizando mecanismos de validación que, en algunos casos, necesitan volver a interpretar todo lo que ha generado el agente.

Projections plantea una forma de introducir modelos estructurados entre ambos procesos.

No lo veo como un sustituto de CodeQL, de los tests, del code review o de una revisión humana. Tampoco creo que toda arquitectura se pueda reconstruir mediante un extractor.

Lo que sí me parece interesante es poder decidir qué aspectos de nuestro sistema queremos observar, representarlos y comparar su evolución sin tener que depender siempre de la interpretación de otro modelo.

En una Software Factory, eso abre la posibilidad de pasar de revisar únicamente el código que genera un agente a revisar también el sistema que estamos construyendo.

## Referencias

- [GitHub Next Projections](https://github.com/githubnext/projections)
- [Documentación de extractores propios, v0.4.0](https://github.com/githubnext/projections/blob/v0.4.0/docs/guides/first-extractor.md)
- [Beyond change review, v0.4.0](https://github.com/githubnext/projections/blob/v0.4.0/docs/guides/beyond-review.md)
- [GitHub Next Projections turns code diffs into pictures, Sulat](https://news.sulat.com/2026/12/10/github-next-projections/)
- [Canvas Software Factory: piloto de proyecciones](https://github.com/svg153/canvas-software-factory/pull/408)
- [AcademyVerso: revisión estructural advisory](https://github.com/davidop/academyverso-2026/pull/218)
