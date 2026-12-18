---
title: "De los chats ilimitados a la inteligencia medida"
description: "Qué sabemos de las cuotas compartidas de ChatGPT y Codex, qué falta medir y cómo evaluar el coste real de una tarea."
date: "2026-12-18"
draft: true
tags: ["AI","ChatGPT","Codex","Agents"]
series:
  id: inteligencia-medida
  name: "Inteligencia medida y desarrollo agéntico"
  order: 2
---

Una de las ventajas de utilizar ChatGPT para investigar y Codex para implementar era que podía organizar mi trabajo alrededor de dos fases complementarias. Primero entender el problema. Después ejecutar.

A partir del despliegue de diciembre de 2026, ambas fases pueden consumir la misma cuota. Eso obliga a reconsiderar el coste de cada interacción, incluso cuando el importe de la suscripción no cambia.

## Qué está confirmado

OpenAI describe en su [documentación de límites compartidos](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits) que el consumo depende de los tokens, el modelo y la tarea. En las cuentas Plus migradas hay ventanas de cinco horas y semanal; en los planes Pro descritos por OpenAI, el límite compartido es semanal. El despliegue en Plus es progresivo.

Las conversaciones de texto en Instant siguen disponibles sin descontar de esa cuota, sujetas a las salvaguardas y límites específicos aplicables. La documentación incluye búsquedas web, preguntas sobre archivos y Python en ese comportamiento. Si el producto escala a razonamiento avanzado, esa actividad sí puede contar. La API se factura por separado.

Por tanto, el cambio no consiste en pasar de conversaciones ilimitadas a un número fijo de mensajes. Consiste en compartir una capacidad variable entre actividades que antes se gestionaban de otra forma.

## La previsibilidad también importa

Una suscripción con límites es razonable. Ejecutar modelos grandes durante mucho tiempo tiene un coste. Pero para quien construye procesos alrededor de esos servicios importa tanto la cantidad de trabajo incluida como la capacidad de anticipar cuánto recurso necesitará el siguiente paso.

El porcentaje disponible no expresa cuántas PRs puedo revisar, cuántas arquitecturas puedo analizar o cuántos errores puedo diagnosticar. Dos mensajes con la misma longitud visible pueden procesar contextos y utilizar herramientas muy diferentes.

Hay usuarios que han reportado consumos anómalos en el repositorio de Codex, por ejemplo [#68537](https://github.com/openai/codex/issues/68537) y [#68583](https://github.com/openai/codex/issues/68583). Son reportes de terceros, no pruebas independientes de un error general ni una medición de mi propia cuenta.

## Cómo mediría el efecto

Antes de concluir que una integración ha perdido viabilidad, haría una prueba controlada con una tarea de lectura que ya tenga una respuesta comprobable. Por ejemplo, recuperar el estado de dos jobs de un run público de GitHub Actions y producir un resumen estructurado con enlaces.

Compararía el modo Instant sin escalado automático, Medium y High, manteniendo el prompt, el repositorio, el run y la salida esperada constantes. Después repetiría una tarea equivalente en Codex y una variante de lectura directa mediante una herramienta determinista.

Registraría antes y después los porcentajes de cinco horas y semanal, los reinicios de ventana, el modelo realmente utilizado si aparece identificado, el tiempo, las llamadas observables, los errores y la corrección del resultado. Repetiría solo las pruebas que aporten información y no provoquen un consumo injustificado.

El porcentaje puede estar redondeado y la actualización retrasada. Si durante una prueba se ejecutan otras tareas de la cuenta, no atribuiría automáticamente la diferencia a esa prueba. Una variación no visible tampoco demuestra consumo cero.

A fecha de la revisión inicial del 18 de diciembre, he comprobado que es posible recuperar los jobs y artefactos de repositorios mediante la integración en una sesión de razonamiento avanzado. No dispongo de las lecturas del medidor de consumo necesarias para convertir esa comprobación en un benchmark. Este apartado explica el protocolo, no un resultado todavía inexistente.

## De coste por mensaje a coste por resultado

Una comparación útil tiene que incorporar calidad y capacidad de completar la tarea:

- ¿La respuesta era correcta y estaba respaldada por una fuente?
- ¿Cuántas correcciones e intervenciones hicieron falta?
- ¿Se ejecutaron acciones no solicitadas?
- ¿Qué porcentaje del presupuesto se observó antes y después?
- ¿Cuánta infraestructura adicional necesitó?

Si un método usa menos recursos pero entrega un resultado incorrecto, no es automáticamente mejor. Si otro requiere un modelo más caro pero evita varios ciclos de corrección, puede ser más eficiente.

No convertiría porcentajes de una suscripción en euros por token sin disponer de una relación documentada. Para créditos comprados se puede estudiar la [tarifa oficial](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business), pero eso es distinto del tamaño de una cuota incluida.

## Una decisión de arquitectura, no solo de plan

Puedo reducir el número de consultas repetidas, utilizar contexto más acotado y elegir cuándo necesito razonamiento avanzado. Pero también puedo rediseñar los procesos para que el modelo no tenga que intervenir en cada transición.

La métrica que me interesa no es cuántos mensajes consigo enviar antes de encontrar un límite. Es cuánto trabajo verificable puedo completar con los recursos disponibles.

## Fuentes

- [OpenAI: integración de Chat y Work](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt)
- [OpenAI: límites compartidos](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)
- [OpenAI: tarifas y modelos](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)
- [TechRadar, 16 de diciembre de 2026](https://www.techradar.com/ai-platforms-assistants/theyve-ruined-the-very-thing-that-made-me-use-and-pay-for-chatgpt-for-years-chatgpts-new-usage-limits-have-left-some-paying-subscribers-feeling-shortchanged)

