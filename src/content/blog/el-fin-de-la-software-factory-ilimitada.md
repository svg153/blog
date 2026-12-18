---
title: "El fin de la software factory ilimitada"
description: "Cómo utilicé ChatGPT como plano de control de desarrollo y qué cambia al compartir el presupuesto con Codex."
date: "2026-12-18"
draft: true
tags: ["AI","Agents","GitHub","Software Factory"]
series:
  id: inteligencia-medida
  name: "Inteligencia medida y desarrollo agéntico"
  order: 1
---

En septiembre publiqué una retrospectiva sobre [casi 58 horas de ejecución acumulada con Codex](https://svg153.github.io/blog/posts/58-horas-codex-roadmap-real/). Lo que más me llamó la atención entonces no fue la cantidad de código generado, sino la capacidad de un agente para recorrer un roadmap, gestionar dependencias y tomar decisiones operativas durante muchas horas.

En paralelo estaba haciendo otro experimento, menos espectacular pero probablemente más representativo de mi día a día: utilizar el propio chat como interfaz de desarrollo, muchas veces desde el móvil.

El 14 de diciembre OpenAI empezó a integrar Chat y Work en una misma experiencia. Las capacidades avanzadas de ChatGPT y Codex pasan a competir por una cuota compartida en las cuentas afectadas. Esto no significa que se hayan acabado las conversaciones de texto ilimitadas en Instant. Sí cambia una de las premisas bajo las que había construido mi flujo de trabajo.

## El chat como plano de control

No estaba intentando convertir un modelo de lenguaje en un servidor de integración continua. La idea era que el chat fuese la interfaz desde la cual podía decidir qué hacer y conectar las herramientas que ya sabían hacerlo.

GitHub aportaba el registro del trabajo, el código, los issues, las pull requests y las ejecuciones de Actions. Vercel y Supabase ampliaban el alcance hacia despliegues y servicios backend. Los modelos permitían pasar de una intención en lenguaje natural a operaciones concretas y revisar los resultados devueltos por los servicios.

```mermaid
flowchart TD
    H["Persona"] --> C["Chat: intención y decisiones"]
    C --> G["GitHub: código y trabajo"]
    G --> A["Actions: validación"]
    C --> V["Vercel: despliegue"]
    C --> S["Supabase: backend"]
    A --> E["Evidencias"]
    V --> E
    S --> E
    E --> C
```

No todas las aplicaciones utilizaban todos los servicios. Tampoco todos los cambios los ejecutaba ChatGPT: había trabajo manual, Codex y otros agentes. La arquitectura es la combinación de esas capacidades, no la atribución de cada commit a un único modelo.

Una pieza que seguía faltando era la creación nativa de repositorios en la integración que tenía disponible. Una alternativa sería un repositorio de aprovisionamiento que recibiese solicitudes mediante issues, validase su esquema y crease los repositorios mediante la API de GitHub. Es una propuesta, no una funcionalidad que esté dando por implementada.

## De una conversación a un resultado verificable

[Zona SER Madrid](https://github.com/svg153/Zona-SER-Madrid) ilustra el recorrido. El [issue 47](https://github.com/svg153/Zona-SER-Madrid/issues/47) recoge un problema real de actualización de datos municipales. Una distribución anunciada como GeoJSON podía devolver un formato distinto. El diagnóstico exigía distinguir una integración rota de un fallo de la aplicación.

El [run 40552558414](https://github.com/svg153/Zona-SER-Madrid/actions/runs/40552558414) contiene dos jobs satisfactorios, incluido el smoke test de fuentes reales. Eso demuestra el alcance de aquella prueba, no que la actualización semanal esté resuelta en todos los entornos. La [PR 57](https://github.com/svg153/Zona-SER-Madrid/pull/57), que sigue abierta al revisar este texto, recoge mejoras de experiencia móvil, resiliencia y pruebas Playwright.

Otro ejemplo es el [experimento de Canvas #423](https://github.com/svg153/canvas-software-factory/pull/423): se congelaron intención y comprobaciones antes de implementar una característica sintética. Se probaron variantes con una dependencia prohibida y con comportamiento incorrecto pese a conservar el grafo estructural. La evidencia permite separar dos dimensiones de corrección.

Una consulta de PRs fusionadas entre el 1 de octubre y el 17 de diciembre de 2026 devolvió inicialmente 100 resultados en Canvas (límite de la consulta), 42 en Skills y 16 en Zona SER Madrid. Al dividir Canvas en ventanas no solapadas, localicé 45 en noviembre y 187 entre el 1 y el 17 de diciembre (80, 96 y 11 en tres tramos), además de cero resultados en octubre. En conjunto son 290 PRs localizadas: 232 en Canvas, 42 en Skills y 16 en Zona SER Madrid. Ninguna ventana de la consulta refinada alcanzó el límite de 100. No es un censo de productividad ni una medición de cuántas produjo ChatGPT.

## Los primeros límites no eran los modelos

Mucho antes de este cambio empecé a preocuparme por los ciclos repetidos de CI, los artefactos, el almacenamiento, las pull requests pendientes y el coste de revisar cambios.

En septiembre ya había escrito sobre la burocracia automática: un agente puede seguir un proceso con tanta disciplina que termine gastando más trabajo en coordinar, validar y documentar que en entregar una unidad de valor. Un modelo mejor no arregla por sí solo un proceso mal diseñado.

Con los modelos más capaces, en mi experiencia hay tareas en las que necesito menos correcciones manuales. No tengo un benchmark que permita cuantificar esa mejora. Y generar código aparentemente correcto a la primera no equivale a haber comprobado sus propiedades.

## Qué cambia en diciembre

La diferencia importante es la competencia entre planificación, investigación, revisión y ejecución por un mismo presupuesto de inteligencia. Una sesión de razonamiento puede dejar menos capacidad disponible para una tarea posterior en Codex.

No sabemos todavía cuánto consume cada operación de integración en una conversación Instant. La documentación no da un desglose suficiente para afirmar que todas esas operaciones están exentas, ni para afirmar lo contrario. Tampoco tenemos una comparación controlada de mi cuenta antes y después.

La tesis no es que OpenAI haya eliminado todo acceso ilimitado ni que las software factories hayan dejado de ser viables. Una cuota compartida hace más visible el coste de un diseño que depende continuamente de decisiones del modelo.

## La siguiente iteración

Quiero mantener la conversación como interfaz, pero trasladar al sistema las tareas que no requieren inteligencia nueva: consultar estados, validar esquemas, ejecutar pruebas, conservar evidencias y aplicar transiciones conocidas.

El agente debe intervenir cuando existe incertidumbre, no simplemente porque haya llegado el siguiente paso de un proceso.

El objetivo sigue siendo el mismo que en septiembre: entregar resultados útiles con menos intervención y sin renunciar a la capacidad de revisarlos. Ahora hay una restricción más que incorporar al diseño.

## Referencias

- [OpenAI: notas de ChatGPT, 14 de diciembre de 2026](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [OpenAI: límites compartidos de ChatGPT y Codex](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)
- [Retrospectiva de septiembre](https://svg153.github.io/blog/posts/58-horas-codex-roadmap-real/)
- [Canvas Software Factory](https://github.com/svg153/canvas-software-factory)
- [Skills](https://github.com/svg153/skills)

