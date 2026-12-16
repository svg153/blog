---
title: "De la arquitectura planificada a la implementada: extractores y reglas con Projections"
description: "Pruebas reproducibles con extractores propios, comparaciones deterministas, reglas declarativas y la integración en el runner de Canvas."
date: "2026-12-11"
draft: true
tags: ["AI", "Agents", "GitHub", "Software Architecture", "CI/CD"]
series:
  id: github-next-projections
  name: "GitHub Next Projections en el AI-SDLC"
  order: 2
---

En el primer artículo de esta serie explicaba por qué me interesa representar determinados cambios del software mediante modelos estructurados. Aquí quiero centrarme en cómo podemos construir esos modelos y comprobar propiedades que son específicas de nuestra forma de desarrollar software.

He utilizado Projections v0.4.0 en [Canvas Software Factory](https://github.com/svg153/canvas-software-factory), sin sustituir el runner ni los controles que ya existían.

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

### De comparar modelos a definir reglas

En la misma prueba hemos añadido una regla declarativa nativa de Projections, `implement-requires-declared-review`. Si el modelo declara la fase de implementación, también debe declarar una fase de revisión.

El modelo real pasó la comprobación. En el modelo sintético al que quitamos la fase de revisión apareció el incumplimiento, también exportado a SARIF. La diferencia es importante: el comparador nos dice qué ha cambiado y la regla nos dice si una propiedad del estado se cumple.

![Comparación controlada del modelo planificado y el construido](https://raw.githubusercontent.com/svg153/canvas-software-factory/507e1b9f4fd2486aee47e2cb651458ce1b0d15ed/planned-vs-built.side-by-side.png)

Esto todavía no comprueba que en ejecución sea imposible saltarse la revisión. Para eso hacen falta otro tipo de evidencias y tests del runner. Tampoco he convertido la regla en un bloqueo del merge.

## Llevar la revisión al proceso de la factoría

Una cosa es darle una skill al agente para que sepa utilizar Projections y otra distinta hacer que la revisión ocurra como parte del proceso.

En la [PR #411](https://github.com/svg153/canvas-software-factory/pull/411) he añadido un adaptador opcional al runner. Consulta la PR, comprueba los commits exactos, ejecuta el CLI sin `--trust`, normaliza el resultado y comprueba que la PR no ha cambiado mientras se realizaba el análisis.

```bash
node runner/sf.mjs projections /ruta/al/repositorio \
  --ids factory-ci --pr 123
```

La integración automática se habilita con `SF_PROJECTIONS_ENABLED=1` y `SF_PROJECTIONS_IDS=factory-ci`. Se ejecuta antes de preparar la orden de trabajo de review. Canvas muestra un resumen de cambios, los SHA y enlaces a las PRs. Si la herramienta no está instalada o falta una revisión local, informa de evidencia incompleta en lugar de afirmar que no hay cambios.

La [CI del adaptador](https://github.com/svg153/canvas-software-factory/actions/runs/48665740534) pasó, incluidos los tests de normalización y revisiones obsoletas. La prueba real del CLI y la generación de imágenes se han realizado en los workflows anteriores; queda pendiente la prueba de extremo a extremo del adaptador con el CLI real y la inspección visual en Canvas.

Por ahora el visor interactivo permanece fuera del Canvas. No introduciría HTML generado por el repositorio en el mismo origen de la aplicación sin estudiar antes su aislamiento.

## Un ejemplo genérico reproducible con v0.6.0

He preparado un [pipeline autocontenido](https://github.com/svg153/canvas-software-factory/pull/479), sin dependencias de Canvas. El extractor lee fases y transiciones declaradas de un JSON, el renderer graph es el de Projections y una regla advisory exige que exista review si existe implement.

La [CI del ejemplo](https://github.com/svg153/canvas-software-factory/actions/runs/49684442829) verificó el digest del CLI 0.6.0, nueve tests de Node, determinismo, alcance de lectura y dos casos nativos de reglas. El modelo original pasó. Al eliminar review y conectar implement directamente con deliver, la regla emitió un aviso y el comparador detectó cuatro cambios: tres eliminaciones y una adición. También se exportaron SARIF, PNG y HTML. El primer intento de CI falló porque enforce --from recibió el documento guardado con su envelope y digest; al extraer su campo extraction funcionó. Conservo ambos documentos para no perder procedencia.

La regla comprueba existencia declarada, no que todos los caminos de ejecución pasen por review. La nueva iteración de #479 incluye un segundo fixture: review sigue declarado, pero existe una transición directa de implement a deliver. La [ejecución del laboratorio](https://github.com/svg153/canvas-software-factory/actions/runs/49687756070) confirmó que la regla nativa de existencia pasa, mientras un análisis independiente de alcanzabilidad detecta el bypass y presenta el camino concreto en el HTML. Los 15 tests propios pasaron. No implica que el runtime ejecute esos caminos. El prototipo de vista de conformidad es HTML estático independiente, no un renderer nativo ni una prueba del sandbox de GitHub.

## Un extractor sobre un contrato de producto real

En el [laboratorio de AcademyVerso](https://github.com/davidop/academyverso-2026/pull/222) he reproducido tres PRs históricas del desarrollo agéntico: #184 (Singularidad 404), #193 (Panal) y #153 (gobernanza). La [misma ejecución](https://github.com/davidop/academyverso-2026/actions/runs/49691514987) ha pasado con v0.6.0 y v0.7.0-rc.3, con los mismos recuentos en las cinco vistas evaluadas: 9/11/26 cambios de repository-map; 6 y 2 cambios de la vista WorldSpec (3 y 1 nuevas capacidades, respectivamente, más sus relaciones); #153 muestra también 2 cambios de agentic-workflows y 1 del coordinador. La vista WorldSpec lee estáticamente el literal FEATURES de los commits originales, sin ejecutar su código. No prueba el renderizado del objeto ni la autorización. Son reproducciones posteriores, no comentarios originales ni una nueva ejecución del agente.

![Nueva capacidad honeycomb declarada en el contrato WorldSpec](https://raw.githubusercontent.com/davidop/academyverso-2026/65657d9c089b67d55388078569bb872ae7f6a9af/pull/193/replay-49691514987/world-capabilities.light.png)

[Galería completa de PNG en el comentario de la PR](https://github.com/davidop/academyverso-2026/pull/222#issuecomment-7755688880), sin descargar ningún fichero.

Esto permite discutir una capacidad nueva sin confundir su declaración con su implementación visual. El ejemplo todavía está aislado en una PR de investigación, no instalado como extractor de confianza en producción.

## Qué queda por demostrar

El ejemplo Planned vs. Built es una prueba sintética. Lo siguiente sería partir de una arquitectura objetivo aprobada en una issue real, pedir a un agente que implemente el cambio y comprobar si la estructura obtenida coincide con ella.

También falta distribuir los extractores y las reglas como un pack versionado y probar qué ocurre cuando cambia su esquema, cuando una proyección no puede observar una propiedad o cuando la estructura del código deja de ajustarse al extractor.

Antes de añadir MCP a todas las fases, compararía su uso con entregar documentos JSON precalculados y cacheados por revisión y definición. No tenemos todavía mediciones que justifiquen elegir una de las dos alternativas.


**Actualización del 16 de diciembre:** [AcademyVerso #223](https://github.com/davidop/academyverso-2026/pull/223) está integrada en main. La vista WorldSpec se añade al flujo normal mediante un extractor confiable de solo lectura y un publicador separado que muestra PNG en su propio comentario. La [baseline en main](https://github.com/davidop/academyverso-2026/actions/runs/49699156346) se ha generado correctamente. La [primera ejecución real autorizada del agente](https://github.com/davidop/academyverso-2026/actions/runs/49699208267), sobre la feature #197, está en curso al registrar este checkpoint; aún no acredita un comentario visual automático. El soporte nativo de PR Artifacts sigue pendiente de una release upstream.

## Referencias

- [Extractores personalizados](https://github.com/githubnext/projections/blob/v0.4.0/docs/guides/first-extractor.md)
- [Beyond change review](https://github.com/githubnext/projections/blob/v0.4.0/docs/guides/beyond-review.md)
- [Reglas estructurales](https://github.com/githubnext/projections/blob/v0.4.0/docs/guides/structural-verification.md)
- [Pruebas de extractores y comparador](https://github.com/svg153/canvas-software-factory/pull/408)
- [Reglas y evidencia SARIF](https://github.com/svg153/canvas-software-factory/pull/410)
- [Adaptador del runner](https://github.com/svg153/canvas-software-factory/pull/411)
