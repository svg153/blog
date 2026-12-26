---
title: "Durante meses desarrollé software desde mi móvil. Ahora las reglas han cambiado."
description: "La conversación como interfaz para software, datos, automatización doméstica y sistemas personales."
date: "2026-12-18"
draft: true
tags: ["AI","Agents","Automation","Developer Experience"]
series:
  id: inteligencia-medida
  name: "Inteligencia medida y desarrollo agéntico"
  order: 3
---

Hay una diferencia entre pedirle a un asistente que me escriba código y poder trabajar sobre un proyecto real mientras no estoy delante del ordenador.

Durante meses fui utilizando el móvil para investigar problemas, plantear cambios, inspeccionar repositorios, preparar pull requests y revisar resultados de integración continua. No era una sustitución completa del entorno de desarrollo. Era otra manera de acceder al sistema de trabajo.

Lo interesante es que el mismo patrón empezó a aparecer fuera del software.

## Un problema cotidiano puede convertirse en un sistema

Por ejemplo, organizar las comidas de una semana parece una tarea que podría resolver una conversación. Pides un menú, recibes una lista y compras lo necesario.

Pero cuando lo repites aparecen necesidades distintas: qué platos conocemos, qué ingredientes tenemos, qué cantidades hacen falta, qué podemos aprovechar, qué cambios se han confirmado y cómo se coordinan las comidas de dos personas.

En mi caso pasé de manejar información en Notion a diseñar una hoja de cálculo y después una estructura en Google Sheets, con recetas, inventario, fórmulas y calendarios. El asistente ayudaba a transformar información poco estructurada en operaciones sobre herramientas existentes.

El sistema seguía necesitando una fuente fiable de inventario. No tiene sentido que una lista de compra descuente un producto que figura en una tabla si no sabemos si está realmente en casa.

La lección no es que un modelo pueda organizar perfectamente la cocina. Es que el valor aumenta cuando conserva un estado que se puede revisar y corregir.

## De una lista de la compra a una contribución upstream

Un caso reciente muestra cómo se pueden conectar las dos líneas. Al utilizar Improved Shopping List en Home Assistant apareció un problema de consumo de CPU incluso cuando no había productos con recurrencia configurada. El [issue 2](https://github.com/TitoTB/Improved-Shopping-List/issues/2) documenta el diagnóstico; la [PR 3](https://github.com/TitoTB/Improved-Shopping-List/pull/3), que abrí con ayuda de GitHub Copilot App, propone reducir copias completas del catálogo; el [issue 4](https://github.com/TitoTB/Improved-Shopping-List/issues/4) conserva el trabajo restante.

La descripción de la PR registra 1.005 pruebas y 22 subtests correctos, junto con mediciones locales del hilo principal de Home Assistant que pasan de un 51-64% en reposo a un 0,74% durante una observación de 150 segundos. Son resultados del entorno descrito por el autor de la PR, no una réplica independiente ni una garantía para otras instalaciones. La PR sigue abierta al revisar este texto.

Lo interesante no es solo la mejora propuesta: un problema de un sistema doméstico se convirtió en una contribución de software con un diagnóstico, pruebas de regresión y seguimiento público. Es otro ejemplo de cómo una interfaz conversacional y un sistema de trabajo persistente pueden complementarse.

## La vivienda como conjunto de decisiones técnicas

Otro ejemplo fue estudiar el consumo energético doméstico: comparar sistemas de climatización, entender los efectos de la temperatura exterior y la humedad, plantear un modelo de coste y pensar en interfaces que ayuden a tomar decisiones.

El trabajo con sensores y Home Assistant abrió una línea complementaria. Medir temperatura no equivale a conocer el rendimiento real de un equipo de climatización, pero permite construir hipótesis y someterlas a comprobación.

La IA puede ayudar a investigar, estructurar los datos y proponer experimentos. Los sensores deben seguir midiendo de forma independiente, y los cálculos deben poder repetirse sin depender de una respuesta del chat.

## Correo, calendario y finanzas

También he probado a conectar el correo con la gestión de tareas y calendarios. En esos casos la dificultad no está tanto en comprender un mensaje como en reconciliar estados: evitar duplicados, distinguir una fecha mencionada de un compromiso real y comprobar que la acción solicitada se ejecutó.

En inversiones el patrón es parecido para la investigación, la comparación y el seguimiento. Es importante separar el análisis de cualquier operación financiera. No estoy describiendo un agente al que haya delegado la decisión de invertir o la ejecución autónoma de operaciones.

Son dominios muy diferentes, pero comparten una necesidad: persistencia, permisos, comprobaciones y un mecanismo de intervención humana cuando hay consecuencias importantes.

## La conversación no debería ser la base de datos

```mermaid
flowchart TD
    C["Conversación: intención"] --> P["Plan y decisiones"]
    P --> D["Herramienta con estado persistente"]
    D --> V["Validación de resultado"]
    V --> C
    H["Confirmación humana"] --> P
```

Si utilizo GitHub, una hoja de cálculo o un calendario como registro, el resultado puede sobrevivir a una conversación. Si los datos viven únicamente en el historial del chat, cualquier cambio en el modelo, la memoria o el acceso puede afectar a mi capacidad de continuar.

El [proyecto Zona SER Madrid](https://github.com/svg153/Zona-SER-Madrid) muestra este patrón en desarrollo de software: issues, PRs y ejecuciones permiten inspeccionar resultados sin depender de que el asistente recuerde exactamente qué hizo.

## Qué cambia con la cuota compartida

La [integración de Chat y Work](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt) y los nuevos límites compartidos con Codex hacen que tareas personales y profesionales puedan competir por el mismo presupuesto avanzado. Instant sigue siendo una opción para conversaciones de texto, pero no se puede asumir sin medir que toda operación sobre una aplicación conectada tenga idéntico coste.

Si he utilizado un agente para planificar comidas, otro para investigar y otro para desarrollar software, el riesgo es que el último no disponga de los recursos que esperaba.

El problema no se resuelve trasladando todas las decisiones a scripts. Hay tareas que requieren interpretación y flexibilidad. Pero tampoco hay motivo para pedir a un modelo que vuelva a deducir una fórmula, una regla de conciliación o una transición de estado que ya he definido.

## El objetivo

Quiero conservar la comodidad de gestionar estos sistemas desde el móvil. Para conseguirlo de forma sostenible, la conversación tiene que ser una interfaz reemplazable y no el único lugar donde vive el trabajo.

La inteligencia ayuda a decidir. Las herramientas conservan el estado. Las comprobaciones permiten saber si algo ocurrió de verdad.

Esa separación es útil tanto para una software factory como para la gestión de una casa.

## Referencias

- [OpenAI: límites compartidos](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)
- [Zona SER Madrid](https://github.com/svg153/Zona-SER-Madrid)
- [Mi retrospectiva sobre Codex y un roadmap real](https://svg153.github.io/blog/posts/58-horas-codex-roadmap-real/)

