---
title: "El cuello de botella de las pull requests: revisar cambios estructurales con Projections"
description: "Cómo acercar el diff estructural interactivo al revisor mediante comentarios, HTML autocontenido, Actions Artifacts e Issue Artifacts."
date: "2026-12-21"
draft: false
tags: ["AI", "Agents", "GitHub", "Software Architecture", "CI/CD"]
series:
  id: revision-trabajo-agentes
  name: "Revisar el trabajo de los agentes"
  order: 3
---

En la [primera pieza](https://svg153.github.io/blog/posts/pull-request-artifacts-launch/) hablaba de PR Artifacts como lugar para revisar evidencia. En la [segunda](https://svg153.github.io/blog/posts/github-next-projections-system-review/), de Projections como forma de revisar el sistema y no solo el diff. Esta tercera une ambas: la vista del sistema viviendo junto a la evidencia, dentro de la pull request.

La tesis es la misma que recorre la serie: antes el cuello de botella era generar código; con agentes, generar es más barato y rápido, y el cuello de botella pasa a revisar, entender y validar. La respuesta no es leer más líneas, sino subir el nivel de abstracción sin perder contexto: intención, sistema, evidencia y solo después código.


Una de las cosas que estamos viendo al incorporar agentes al ciclo de desarrollo es que generar cambios puede ser cada vez más rápido, pero eso no significa que seamos capaces de revisarlos a la misma velocidad.

Si el revisor entra en una pull request y lo primero que encuentra son decenas de archivos, un conjunto de checks y varios comentarios, sigue teniendo que reconstruir mentalmente el impacto del cambio. Y si para ver una visualización tiene que navegar a Actions, buscar una ejecución, descargar un zip y abrirlo, hemos añadido otro paso al proceso.

Me interesa probar una experiencia distinta: empezar por la estructura que ha cambiado y utilizarla para orientar la revisión del código.

## De un artefacto a una revisión visible en la PR

Una extracción JSON es útil para una máquina, pero si quiero revisar una PR tampoco quiero tener que descargar un zip, instalar el CLI y ejecutar varios comandos cada vez.

Por eso he probado dos formas de publicar la evidencia.

En la [PR #410 de Canvas](https://github.com/svg153/canvas-software-factory/pull/410) hemos generado una comparación del propio workflow de Projections entre el commit base y el head de la PR. No son dos capturas de pantalla independientes: es un modelo de cambios calculado por el comparador.

La [ejecución](https://github.com/svg153/canvas-software-factory/actions/runs/48664315680) produjo PNG en tema claro y oscuro, una vista lado a lado, HTML interactivo, JSON y SARIF. Un job independiente comprobó los ficheros de imagen.

| Evidencia | Resultado de esa ejecución |
| --- | --- |
| Diff real del workflow, PNG claro | 1280 × 798, 67.387 bytes |
| Diff real del workflow, PNG oscuro | 1280 × 798, 72.533 bytes |
| Planned vs. Built, PNG | 1280 × 304 |
| Planned vs. Built, lado a lado | 1280 × 328 |
| HTML del diff real | 4.931.430 bytes |
| HTML Planned vs. Built | 3.928.135 bytes |

Después, la [PR #412](https://github.com/svg153/canvas-software-factory/pull/412#issuecomment-7603118714) añadió la publicación automática de las imágenes en un comentario de GitHub. Este es uno de los resultados generados por el propio workflow, no una recreación para el artículo:

![Comparación estructural real del workflow entre base y head](https://raw.githubusercontent.com/svg153/canvas-software-factory/507e1b9f4fd2486aee47e2cb651458ce1b0d15ed/pr-ci-diff.light.png)

Se utiliza un commit dedicado para conservar las imágenes, con URLs inmutables y variantes para ambos temas. El HTML y los documentos estructurados se mantienen como artefactos de la [ejecución de Actions](https://github.com/svg153/canvas-software-factory/actions/runs/48665912498).

Hay una decisión de seguridad detrás: el job de publicación tiene permisos para escribir el comentario y las imágenes, pero no ejecuta el código del repositorio. La extracción se ejecuta en otro job de solo lectura y antes de publicar se comprueba que la PR sigue apuntando a los mismos commits. Es un piloto acotado a PRs del propio repositorio público, no un publicador genérico para cualquier fork.

El tamaño de los HTML también me hace pensar que no tiene sentido generar todos los formatos para todos los cambios. Un resumen JSON para automatización, una imagen para la revisión humana y un HTML cuando realmente haga falta explorar el grafo pueden ser suficientes.

## Una segunda prueba: revisar las PRs de AcademyVerso

Otro de los casos que estoy explorando es [AcademyVerso](https://github.com/davidop/academyverso-2026), un proyecto con workflows agénticos que generan propuestas de implementación y las someten a revisión.

Ya teníamos una revisión de Haiku separada de la implementación, además del code review y los mecanismos de riesgo existentes.

La [PR #218](https://github.com/davidop/academyverso-2026/pull/218) añade una revisión estructural independiente, inicialmente advisory. Utiliza cuatro proyecciones built-in para observar el coordinador, el CI, los agentic workflows y el mapa de archivos.

No estoy planteando sustituir Haiku por Projections. Son cosas distintas. Haiku puede encontrar problemas de lógica que no estén representados en una proyección, mientras que Projections puede mostrar cambios estructurados sin inferencia.

Una de las cuestiones que más cuidado requiere es la confianza. Si la PR cambia la definición del revisor o puede sustituir el helper que se ejecuta, estamos dejando que el código evaluado modifique su propio mecanismo de evaluación.

Por eso la revisión debe utilizar las definiciones del commit base y mantener el código de la PR como datos, sin activar `--trust` sobre código no confiable.

En la [ejecución de validación](https://github.com/davidop/academyverso-2026/actions/runs/48657984068) han pasado 188 tests (101 de Planet Factory y 87 de Feature Factory) y la compilación. El workflow estructural de esa PR estaba omitido por sus condiciones de ejecución. Todavía no lo utilizaría como prueba de que una PR real generada por el agente haya recorrido de principio a fin el nuevo revisor.

### La Action oficial frente a nuestra comparación

En la [PR #219](https://github.com/davidop/academyverso-2026/pull/219#issuecomment-7603154857) he probado también la Action nativa fijada a la versión 0.4.0, con snapshots y comentario automático. La ejecución sobre el merge commit produjo:

| Proyección | Entidades | Relaciones |
| --- | ---: | ---: |
| Agentic workflows | 9 | 0 |
| CI workflows | 5 | 4 |
| Coordinador Planet Factory | 12 | 19 |
| Mapa del repositorio | 318 | 317 |

![Snapshot del coordinador generado por la Action nativa](https://github.com/davidop/academyverso-2026/raw/5762258532efc3bcf29a1262430ace3aeac6971d/pull/219/planet-factory-coordinator.light.png)

La [ejecución real](https://github.com/davidop/academyverso-2026/actions/runs/48666005678) pasó. El snapshot es una representación del estado del merge commit, no una visualización de los cambios base/head. Ambas cosas tienen sentido, pero resuelven preguntas distintas.

También hemos ampliado el revisor estructural de AcademyVerso para que genere PNG y HTML únicamente para las comparaciones con cambios. Las PRs de prueba no cumplían las condiciones para activar el revisor de propuestas agénticas, por lo que queda por observar ese flujo completo en una PR real. No he provocado una ejecución de Haiku o del flujo de riesgo para simularla.

## El HTML debería estar a un clic de la PR

Projections exporta un documento autocontenido con `--html`. No es solo un diagrama: incluye el visor, sus scripts, WebAssembly y los datos. Permite explorar los elementos y, cuando el renderer lo admite, cambiar de vista o reproducir la transición. Está diseñado para abrirse localmente sin servidor.

La [Action del proyecto](https://github.com/githubnext/projections/blob/v0.4.0/docs/setup/ci.md) ya puede publicar snapshots y un comentario. También acepta `hosted-url` si disponemos de un visor externo, pero no nos crea ese servicio. Las versiones anteriores comparaban directamente dentro de la Action; en la v0.4.0 ese modo desapareció y cada ejecución produce la extracción de su propio commit.

El 26 de febrero de 2026 GitHub [introdujo los artefactos individuales sin ZIP](https://blog.github.com/changelog/2026-02-26-github-actions-now-supports-uploading-and-downloading-non-zipped-artifacts/). Podemos utilizar la URL devuelta por la Action directamente en la PR:

```yaml
- uses: actions/upload-artifact@v7
  id: review
  with:
    path: projections/pr-diff.html
    archive: false
    retention-days: 30
```

La [PR #413](https://github.com/svg153/canvas-software-factory/pull/413#issuecomment-7603733351) prueba exactamente esa alternativa con el HTML real del diff. El comentario del bot conserva el PNG y añade un [enlace directo al HTML](https://github.com/svg153/canvas-software-factory/actions/runs/48670361140/artifacts/16467158029), con autenticación y 30 días de retención. La CI pasó y los metadatos de GitHub confirman el archivo individual de 4.931.546 bytes. Una segunda ejecución lo descargó correctamente con `download-artifact@v8` y verificó su tamaño y SHA-256, coincidente con el registrado al subir el archivo. Después he comprobado el visor nativo de otro diff real de nuestras revisiones sintéticas en Chromium, sin conexión, con tema claro y oscuro, cambio entre Diff y Side by side y cero solicitudes externas o errores JavaScript observados. [Ejecución del laboratorio](https://github.com/svg153/canvas-software-factory/actions/runs/48686987519). Sigue pendiente la experiencia de apertura en una sesión autenticada de GitHub.com, cuyo entorno no es equivalente a abrir un archivo local. El enlace caduca el 10 de enero de 2027, hora española.

## Los Issue Artifacts como contexto del cambio

El [10 de diciembre de 2026 GitHub anunció la disponibilidad general de Issue Artifacts](https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/). Se pueden adjuntar documentos Markdown, planes, enlaces y HTML autocontenido, con URL propia e historial de versiones. En GitHub.com el HTML se abre inicialmente como código fuente y el usuario selecciona Preview para ejecutarlo en un sandbox.

Esto me parece útil para conservar la arquitectura que pretendemos construir en la issue, enlazarla desde la PR y comparar lo planificado con la implementación.

```bash
gh issue artifact create 364 planned-architecture.html \
  --repo svg153/canvas-software-factory \
  --name "Arquitectura objetivo"
```

El comando es un ejemplo documentado. Además, he probado la API REST de GitHub desde una ejecución acotada de Actions. GitHub aceptó el HTML nativo de 4.931.546 bytes con HTTP 201 como [Issue Artifact en la issue #364](https://github.com/svg153/canvas-software-factory/issues/364/artifacts/1). Esto demuestra que el tamaño de ese documento concreto no impidió su creación. No demuestra que todos sus componentes funcionen en el sandbox; queda pendiente la comprobación visual. GitHub Agentic Workflows tiene además un límite configurable de tamaño para sus safe outputs (por defecto 1 MiB); no es un límite del API REST que hemos utilizado.

El comportamiento de la API con una pull request me ha sorprendido. Listar sus artefactos devolvió HTTP 200. Crear un artefacto pequeño con `issues: write` y `pull-requests: read` devolvió 403; al cambiar a `pull-requests: write`, la creación devolvió 201. Después, actualizar ese artefacto con el HTML completo devolvió 200. Sin embargo, la respuesta no proporcionó un `html_url` para la PR. No lo consideraría una funcionalidad de interfaz oficialmente soportada.

Hay otro detalle: al recuperar el documento mediante la API, tanto la issue como la PR devolvieron exactamente el mismo HTML de 4.931.501 bytes, 45 bytes menos que el original. Sus SHA-256 coinciden entre sí, pero no con el archivo de Actions. Tampoco se explica simplemente por normalizar los saltos de línea.

| Método | Resultado |
| --- | --- |
| Actions, HTML individual | SHA-256 de subida y descarga coincidentes |
| Issue Artifact | Creado; contenido devuelto distinto del original |
| PR artifact vía API | Creado y actualizado; contenido devuelto distinto; sin URL de interfaz |

No he aislado aún la transformación concreta ni probado la interacción en el sandbox. Para la evidencia íntegra del cambio mantendría el archivo de Actions como referencia. Si el visor nativo no resulta compatible, dejaría un resumen compacto o un artefacto de tipo enlace en la issue, sin duplicar megabytes en su historial.

[Logs de creación en issue](https://github.com/svg153/canvas-software-factory/actions/runs/48670959612), [creación en PR](https://github.com/svg153/canvas-software-factory/actions/runs/48671062361) y [diagnóstico de integridad](https://github.com/svg153/canvas-software-factory/actions/runs/48671465416). El workflow temporal de pruebas se ha retirado. Los dos artefactos de prueba se conservan para inspección.

## Actualización del 16 de diciembre: v0.6.0 y PR Artifacts

La [release v0.6.0](https://github.com/githubnext/projections/releases/tag/v0.6.0) ofrece un productor y un consumidor separados con compare, publish y comment, y exportación HTML opcional. Canvas ya tiene la integración en [#464](https://github.com/svg153/canvas-software-factory/pull/464); los runs base han producido artefactos y el consumidor se ha ejecutado. La [PR #478](https://github.com/svg153/canvas-software-factory/pull/478) reduce permisos y explicita la confianza. En AcademyVerso, [#220](https://github.com/davidop/academyverso-2026/pull/220) ha integrado la migración. El [replay histórico de #193](https://github.com/davidop/academyverso-2026/actions/runs/49684576832) ya ha pasado con v0.6.0: 11 cambios del repository-map, cero en las otras tres proyecciones, y receipt findings. Sus [artefactos](https://github.com/davidop/academyverso-2026/actions/runs/49684576832/artifacts/16947970620) incluyen comparaciones y vistas. Es una revisión reproducida posteriormente, no un comentario nativo original ni una revisión en vivo demostrada todavía.

GitHub ha anunciado [Pull Request Artifacts en preview pública](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview/). El experimento anterior con la API de Issue Artifacts es histórico y no describe el contrato de la nueva API de PR Artifacts. Hay una limitación abierta: [Projections #1181](https://github.com/githubnext/projections/issues/1181) informa de incompatibilidad de los visores con las restricciones del sandbox; el equipo trabaja en el soporte. Mantendría de momento el comentario y los Actions artifacts como fallback. No afirmo que el HTML de Projections ya funcione en la pestaña Artifacts.

### Imágenes directamente en la conversación

![Mapa estructural del replay histórico de AcademyVerso](https://raw.githubusercontent.com/davidop/academyverso-2026/fcd5fcd1f6021e76be61ef0bc7b3ed525416c900/pull/193/replay-49684576832/repository-map.light.png)

El [comentario de #220](https://github.com/davidop/academyverso-2026/pull/220#issuecomment-7754768673) incluye PNG claro/oscuro con enlaces a un commit inmutable. El ZIP queda al final como descarga opcional. Después del merge, el [productor de main](https://github.com/davidop/academyverso-2026/actions/runs/49687624013) publicó el artefacto base y el [consumidor](https://github.com/davidop/academyverso-2026/actions/runs/49687685802) ejecutó plan, sin comparación pendiente. Falta observar una nueva PR de agente elegible; no es una demostración de ese flujo en vivo.

Las PR upstream [#1196](https://github.com/githubnext/projections/pull/1196), [#1197](https://github.com/githubnext/projections/pull/1197) y [#1198](https://github.com/githubnext/projections/pull/1198) proponen resolver la compatibilidad con el sandbox y publicar cada proyección cambiada mediante `pr-artifacts: true`, con fallback visual. Son propuestas abiertas, no una funcionalidad de v0.6.0; esperaremos a una release publicada antes de adoptarlas. No vamos a construir un publicador genérico duplicado.

## Qué conservar y durante cuánto tiempo

Los artefactos de Actions y los de las issues tienen objetivos diferentes. El HTML de cada revisión de una PR puede caducar; la arquitectura aprobada y las decisiones de diseño quizá deban permanecer.

Mi propuesta inicial:

- Un comentario actualizado por PR, no uno por cada push.
- HTML individual y ZIP de evidencia con 30 días de retención. Si caduca mientras la PR sigue abierta, regenerar para los SHA actuales.
- PNG para un vistazo rápido, sin exigir abrir el HTML. Las imágenes guardadas en commits no tienen la caducidad de Actions: hace falta una política de limpieza y borrar una referencia no garantiza borrar inmediatamente sus objetos Git.
- Conservar en la issue el plan aprobado y un resumen de la validación final, no cada resultado intermedio.
- Si necesitamos servir el visor sin descarga y el mecanismo de Actions no basta, evaluar un origen aislado con autenticación y TTL. Para repositorios privados, no publicar el HTML ni los datos en un sitio público.

También existe una alternativa a crear commits para las imágenes: GitHub CLI permite adjuntar PNG con `gh pr comment --attach` o `gh pr edit --attach`. Requiere acceso de escritura y una versión compatible del CLI. La documentación del lanzamiento indica tokens OAuth de usuario o PAT clásicos, y existe una [petición upstream sobre tokens de instalación de GitHub App](https://github.com/cli/cli/issues/14309). No asumiría que GITHUB_TOKEN puede subir adjuntos ni introduciría un PAT personal para resolverlo. El CLI solo permite adjuntar imágenes y vídeos por esta vía; la interfaz web admite también HTML como fichero adjunto, distinto de un Issue Artifact. Y quitar el enlace de un comentario no garantiza que se borre el archivo subido.

No habilitaría un servicio de hosting ni borraría ramas históricas antes de validar esa necesidad. En Canvas he iniciado un inventario de solo lectura para las referencias de previews propias, con 30 días desde el cierre y una lista de evidencias protegidas. El borrado sigue siendo un paso distinto.

## Qué está preparando el proyecto upstream

La [issue #876 de Projections](https://github.com/githubnext/projections/issues/876) ya propone un consumidor independiente de las extracciones de CI, con renderizado aislado y un publicador que no ejecuta código de la PR. Me parece la dirección correcta para reutilizar las extracciones reales de los builds y no replicar su trabajo.

He preparado una propuesta para que ese consumidor admita también el HTML autocontenido como artefacto individual y enlace directo, con retención y límite de tamaño. Y una segunda propuesta para que GitHub lleve los artefactos a la interfaz de la PR, junto con evidencias de pruebas, capturas y vídeos. [Borradores de feedback y evidencias](https://github.com/svg153/canvas-software-factory/issues/421); están preparados, no publicados upstream porque la integración devolvió 403. El hilo de feedback del anuncio GA es [GitHub Community #214991](https://github.com/orgs/community/discussions/214991). En particular, las imágenes que se utilizan como evidencias de los artículos tienen que seguir accesibles.

## ¿En qué orden revisaría una PR?

Primero comprobaría qué proyecciones se han ejecutado, cuáles han fallado y qué alcance tienen. Después abriría la comparativa de estructura para entender los cambios relevantes. A partir de ahí iría a los archivos y líneas que necesitan una revisión más profunda.

Una proyección sin cambios no es una aprobación. Puede no representar la lógica que se ha modificado. Una regla que pasa tampoco implica que toda la arquitectura cumpla su intención.

Para comprobar si esta experiencia reduce el cuello de botella, necesitamos medir PRs comparables: tiempo hasta entender el cambio, tiempo de revisión activa, archivos consultados, hallazgos válidos y defectos que escapan. También hay que contar los falsos negativos y los costes de generar la evidencia. No utilizaría el tiempo que tarda el extractor como sustituto de esos datos.

En el [primer laboratorio reproducible](https://github.com/svg153/canvas-software-factory/pull/420) he medido tres comparaciones sintéticas: 457 ms para añadir un job y su relación, 467 ms para eliminarlos y 453 ms para un cambio de lógica que no altera el workflow. El último produjo cero cambios estructurales. También se compararon tres commits históricos (442, 445 y 448 ms) y el adaptador de Canvas ejecutó el CLI sobre la PR real, con los SHA exactos. Estos datos no miden todavía el tiempo del reviewer ni el consumo de tokens.

## Más de una vista para una PR agéntica

En el [laboratorio de AcademyVerso](https://github.com/davidop/academyverso-2026/pull/222) he reproducido tres PRs históricas del desarrollo agéntico: #184 (Singularidad 404), #193 (Panal) y #153 (gobernanza). La [misma ejecución](https://github.com/davidop/academyverso-2026/actions/runs/49691514987) ha pasado con v0.6.0 y v0.7.0-rc.3, con los mismos recuentos en las cinco vistas evaluadas: 9/11/26 cambios de repository-map; 6 y 2 cambios de la vista WorldSpec (3 y 1 nuevas capacidades, respectivamente, más sus relaciones); #153 muestra también 2 cambios de agentic-workflows y 1 del coordinador. La vista WorldSpec lee estáticamente el literal FEATURES de los commits originales, sin ejecutar su código. No prueba el renderizado del objeto ni la autorización. Son reproducciones posteriores, no comentarios originales ni una nueva ejecución del agente.

![Comparación de capacidades declaradas de workflows agénticos en AcademyVerso](https://raw.githubusercontent.com/davidop/academyverso-2026/65657d9c089b67d55388078569bb872ae7f6a9af/pull/153/replay-49691514987/agentic-workflows.light.png)

[Galería completa de PNG en el comentario de la PR](https://github.com/davidop/academyverso-2026/pull/222#issuecomment-7755688880), sin descargar ningún fichero.

Las imágenes del comentario son el acceso principal; HTML y JSON quedan como evidencia adicional. La [respuesta de Alex](https://github.com/githubnext/projections/issues/1181#issuecomment-7755272265) confirma las restricciones del sandbox y la intención de validar el soporte nativo con Canvas y AcademyVerso tras su publicación.

## Una guía para interpretar la evidencia

Antes de abrir el diff, distinguiría tres preguntas: qué estructura observa el extractor, qué ha cambiado entre los SHA y qué propiedades se han comprobado. Un snapshot responde a la primera; una comparación responde a la segunda; una regla responde a una parte de la tercera. Ninguna sustituye una prueba funcional.

Si la extracción falla o corresponde a un SHA anterior, el resultado es evidencia incompleta, no ausencia de cambios. Y si el HTML caduca, conservaría una referencia al procedimiento reproducible y al commit, no una captura sin procedencia.

La siguiente entrega de la serie desarrolla cómo fijar la intención antes de implementar. La [PR #425 de Canvas](https://github.com/svg153/canvas-software-factory/pull/425) añade una interfaz de inspección de contratos; no es una funcionalidad nativa de Projections.


**Actualización del 16 de diciembre:** [AcademyVerso #223](https://github.com/davidop/academyverso-2026/pull/223) está integrada en main. La vista WorldSpec se añade al flujo normal mediante un extractor confiable de solo lectura y un publicador separado que muestra PNG en su propio comentario. La [baseline en main](https://github.com/davidop/academyverso-2026/actions/runs/49699156346) se ha generado correctamente. La [primera ejecución real autorizada del agente](https://github.com/davidop/academyverso-2026/actions/runs/49699208267), sobre la feature #197, está en curso al registrar este checkpoint; aún no acredita un comentario visual automático. El soporte nativo de PR Artifacts sigue pendiente de una release upstream.

## Referencias

- [Projections: páginas HTML](https://github.com/githubnext/projections/blob/v0.4.0/docs/runner/html-pages.md)
- [Projections: integración CI](https://github.com/githubnext/projections/blob/v0.4.0/docs/setup/ci.md)
- [GitHub Actions: artefactos sin ZIP](https://blog.github.com/changelog/2026-02-26-github-actions-now-supports-uploading-and-downloading-non-zipped-artifacts/)
- [GitHub: Issue Artifacts GA](https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/)
- [GitHub Docs: Issue Artifacts](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/using-artifacts-with-issues)
- [GitHub Agentic Workflows: Safe Outputs](https://github.github.io/gh-aw/reference/safe-outputs/)
- [Comentario con el diff real de Canvas](https://github.com/svg153/canvas-software-factory/pull/412#issuecomment-7603118714)
- [Comentario nativo de AcademyVerso](https://github.com/davidop/academyverso-2026/pull/219#issuecomment-7603154857)

- [Adjuntar imágenes con GitHub CLI](https://docs.github.com/en/github-cli/github-cli/attaching-files-with-github-cli)
- [Adjuntar archivos a comentarios de PR](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files)


## Actualización 21 de diciembre: la unión ya existe en v0.8.0

Projections v0.8.0 publica cada proyección cambiada como PR Artifact con `pr-artifacts: true` en el workflow reutilizable. Cada artifact se actualiza con la pull request y se enlaza desde el comentario. El recorrido importa: experimento en Canvas #413, conversación en Projections #876, visor HTML en v0.6.0, problema de sandbox en #1181 y adaptación a JavaScript/srcdoc en las PRs #1196, #1197 y #1198.

Mi papel no fue crear la funcionalidad, sino probarla en proyectos reales, aportar evidencia, proponer la exportación HTML opt-in, analizar las restricciones del sandbox y ofrecerme a validar en Canvas y AcademyVerso. Esa colaboración también es construir la forma en que revisaremos el trabajo de los agentes: intención, sistema, evidencia y solo después código.
