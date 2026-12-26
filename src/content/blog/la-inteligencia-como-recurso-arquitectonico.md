---
title: "La inteligencia ya es un recurso arquitectónico"
description: "Cómo diseñar software factories conscientes del presupuesto, con ejecución determinista, evidencias y portabilidad."
date: "2026-12-18"
draft: true
tags: ["AI","Agents","Architecture","Platform Engineering"]
series:
  id: inteligencia-medida
  name: "Inteligencia medida y desarrollo agéntico"
  order: 4
---

Cuando diseñamos una arquitectura solemos prestar atención a la latencia, el almacenamiento, la disponibilidad, las cuotas de API y el coste de infraestructura. Al introducir agentes aparece otra restricción: la capacidad de razonamiento disponible para tomar decisiones y ejecutar trabajo.

La transición de ChatGPT y Codex hacia una cuota compartida es un ejemplo reciente de un problema más general. Una capacidad que parecía suficientemente abundante para un determinado flujo de trabajo puede convertirse en un recurso limitado y compartido.

Esto no es exclusivo de OpenAI. Cualquier sistema dependiente de proveedores de inteligencia puede verse afectado por cambios de modelos, tarifas, límites, disponibilidad o permisos.

## Separar inteligencia y ejecución

No todas las fases de un ciclo de desarrollo necesitan un modelo de lenguaje.

Si sé qué pruebas ejecutar, puedo ejecutarlas mediante CI. Si sé qué esquema debe cumplir una solicitud, puedo validarlo. Si una ejecución ha terminado, puedo leer su estado. Si quiero evaluar una dependencia nueva, interpretar un fallo ambiguo o decidir entre dos diseños, puede tener sentido utilizar un agente.

```mermaid
flowchart TD
    I["Intención y restricciones"] --> P["Plan y contrato"]
    P --> D["Ejecución determinista"]
    D --> E["Evidencias"]
    E --> Q{"¿Cumple el contrato?"}
    Q -->|Sí| R["Revisión y entrega"]
    Q -->|No o incierto| A["Agente: diagnóstico"]
    A --> P
```

La ruta satisfactoria no tiene por qué invocar un modelo en cada paso. La ruta de excepción sí puede necesitarlo. Este es un diseño propuesto, no un benchmark de ahorro ya demostrado.

## Presupuesto por unidad de valor

El coste de una tarea no debería expresarse solo en tokens. Hay que considerar también los minutos de CI, los artefactos, el tiempo de revisión humana, los reintentos y las consecuencias de un error.

Un presupuesto de ejecución puede incluir máximos de intentos, tiempo, alcance, llamadas al modelo y condiciones de escalado. No todos los proveedores exponen la misma telemetría ni permiten imponer esos límites de forma granular. Si un control solo es orientativo, no debería presentarse como una garantía.

El sistema debe ser capaz de detenerse sin perder el contexto necesario para continuar. Una tarea bloqueada no tiene por qué convertirse en una sesión que gasta indefinidamente intentando desbloquearse.

## El coste de verificar también forma parte de la arquitectura

Hay un caso concreto en el propio proyecto Projections. Su [decisión 0027](https://github.com/githubnext/projections/blob/bbc5671a65419a3aa4d79263c39baf5ff13a2d46/.decisions/0027-no-merge-queue.md) documenta que la merge queue duplicaba CI y dejaba pasar algunos cambios que su subconjunto rápido no comprobaba. Los [mantenedores describen](https://github.com/githubnext/projections/blob/bbc5671a65419a3aa4d79263c39baf5ff13a2d46/docs/maintainers/merging.md) una espera adicional de 30 a 60 minutos por merge, un ritmo de dos o tres por hora, fallos intermitentes y un cambio de renderer que acabó rompiendo main.

Su decisión fue integrar directamente tras los checks exigidos de la PR, aceptar que main pueda estar temporalmente en rojo y publicar releases solo desde un commit con la ejecución completa de CI aprobada. Es una decisión documentada para ese repositorio, no una recomendación universal. En un sistema donde dos cambios por separado pueden violar una restricción al combinarse, comprobar el estado integrado sigue siendo una necesidad.

Me interesa trasladar esa discusión a las software factories. Además del coste de implementar, necesitamos presupuestar el coste de comprobar y de recuperar un fallo. Mediría el tiempo hasta aceptar un cambio, el trabajo repetido, los defectos que escapan a cada control y el coste de CI; no solamente el número de verificaciones realizadas.

## Evidencias antes que confianza verbal

En [Canvas #423](https://github.com/svg153/canvas-software-factory/pull/423) se exploró un enfoque que congela una intención y sus comprobaciones antes de implementar una característica sintética. Se distinguió entre corrección estructural y comportamiento funcional mediante casos negativos.

Un agente puede explicar que su implementación cumple una arquitectura. Esa explicación es útil, pero no sustituye un extractor reproducible, una regla o un test que compruebe el resultado.

Proyectos como [GitHub Next Projections](https://github.com/githubnext/projections) exploran mecanismos de representación y comparación estructural. El [issue de migración de Canvas](https://github.com/svg153/canvas-software-factory/issues/453) contempla reutilizar artefactos de CI en vez de repetir trabajo. Está abierto y exige comprobar compatibilidad, procedencia y resultados antes de retirar el flujo anterior.

La oportunidad no es únicamente ahorrar inteligencia. Una evidencia reutilizable permite que humanos y agentes inspeccionen el mismo resultado sin tener que reconstruirlo desde cero. El ahorro efectivo debe medirse.

## Portabilidad sin abstraerlo todo

Separar el plano de control del ejecutor permite que una tarea pueda dirigirse a un agente distinto o incluso resolverse sin un agente.

No significa que todos los modelos sean intercambiables ni que una capa genérica deba ocultar diferencias de capacidades. El contrato de una tarea debería expresar qué necesita y qué evidencia debe producir. El adaptador de ejecución puede decidir si una herramienta cumple esos requisitos.

Los secretos y permisos pertenecen al ejecutor apropiado, no a un prompt compartido. Un cambio de proveedor no debería obligar a copiar todo el historial de conversaciones ni a otorgar acceso indiscriminado a los repositorios.

## Elegir el ejecutor por tarea, no por una clasificación global

Una factoría con varios proveedores puede reservar los modelos más capaces para decisiones ambiguas o de alto riesgo, utilizar otros modelos para trabajo acotado y ejecutar scripts sin inferencia para propiedades deterministas. No asumiría que un modelo barato es siempre suficiente ni que combinar revisores elimina errores correlacionados.

[Zeroshot](https://github.com/the-open-engine/zeroshot) ofrece ejemplos de grafos con distintos harnesses y revisión separada. Sus autores publican [ReviewBench](https://zeroshot.sh/blog/multi-harness-review/) y [ProgramBench](https://zeroshot.sh/blog/review-loop/) como experimentos sobre paralelismo y ciclos de revisión. Son resultados propios del proyecto, no una comparación independiente con Canvas ni con nuestras suscripciones.

Para comparar políticas de selección mantendría el mismo fixture, baseline, herramientas, presupuesto de intentos y criterios de aceptación. Registraría calidad, tiempo, intervención humana, coste de CI y consumo real de inferencia, además de los bloqueos correctos y fallos. El precio de una llamada no basta para decidir qué configuración entrega más valor por unidad de presupuesto. Todavía no he realizado esa comparación.

## El contraargumento

Una factoría excesivamente rígida puede ser peor que una conversación sencilla. Si cada petición requiere un contrato formal, varias aprobaciones y un pipeline completo, estaremos reproduciendo la burocracia automática que ya encontré en los experimentos de septiembre.

No todas las tareas justifican el mismo nivel de control. Una operación de lectura, un prototipo desechable y una modificación de autenticación en producción tienen riesgos distintos.

La arquitectura debe añadir controles allí donde mejoran el resultado, y permitir caminos sencillos donde el coste de equivocarse es bajo.

## Qué mediría

Compararía el mismo conjunto de tareas con un flujo que invoca agentes en cada fase y otro que reserva el agente para las excepciones. Mantendría los criterios de aceptación y la evidencia independientes. Mediría el porcentaje de tareas válidas, la intervención humana, el tiempo, los reintentos y los recursos que cada sistema pueda informar de manera fiable.

No daría por buena una reducción de tokens si se consigue eliminando pruebas o reduciendo la calidad del resultado.

La inteligencia artificial se está convirtiendo en otra capacidad que los arquitectos debemos presupuestar, observar y asignar según el valor de cada decisión.

## Referencias

- [OpenAI: límites compartidos](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)
- [Canvas Software Factory, experimento #423](https://github.com/svg153/canvas-software-factory/pull/423)
- [GitHub Next Projections](https://github.com/githubnext/projections)
- [Retrospectiva sobre las 58 horas de Codex](https://svg153.github.io/blog/posts/58-horas-codex-roadmap-real/)

