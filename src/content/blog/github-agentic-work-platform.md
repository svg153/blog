---
title: "GitHub está cambiando el lugar donde revisamos el trabajo de los agentes"
description: "Issue Artifacts, PR Artifacts, Noodles, Computer Use y Automations: una lectura conjunta del changelog de diciembre."
date: "2026-12-16"
draft: true
tags: ["AI", "Agents", "GitHub", "AI-SDLC", "Software Architecture"]
---

Si un agente puede escribir el código, ejecutar una aplicación, capturar el resultado y corregir una PR, ¿dónde queda todo ese trabajo para que otra persona pueda revisarlo?

Hasta ahora solemos repartirlo entre el issue, el chat del agente, los logs de CI, las capturas y el diff. El problema no es que falten herramientas: es que reconstruir la historia de una decisión cuesta tiempo.

Las novedades de GitHub del 10 y 15 de diciembre me parecen interesantes leídas en conjunto. Mi interpretación es que GitHub está intentando convertirse también en el lugar donde registramos y revisamos el trabajo de los agentes. No es el nombre de un producto anunciado por GitHub, sino una hipótesis sobre su evolución.

## Antes del código: intención y colaboración

[Issue Artifacts](https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/) está en disponibilidad general desde el 10 de diciembre. Podemos asociar un plan o mockup al issue en lugar de enterrarlo en una conversación. Es una ubicación natural para discutir la arquitectura propuesta, el alcance aceptado y las preguntas abiertas.

[GitHub Noodles](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/) entra en preview técnica el día 15 y permite trabajar en páginas colaborativas con Copilot. Lo veo como una posible superficie previa a la implementación. No presupongo una integración automática con los contratos de mi software factory ni acceso general a la preview.

El matiz importante: editar un documento no debería equivaler a aprobar una arquitectura. En un flujo gobernado, el plan aprobado necesita una identidad, un digest y una autorización comprobable.

## Durante la implementación: inspeccionar el trabajo

El 15 de diciembre, [Computer Use en sesiones cloud](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/) permite a Copilot interactuar con aplicaciones en su entorno y compartir capturas o vídeos. Al mismo tiempo, [las nuevas capacidades del entorno cloud](https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/) permiten inspeccionar archivos, usar un terminal, probar aplicaciones mediante puertos reenviados y, cuando se configura, acceder a recursos privados mediante Tailscale.

Esto facilita pasar de una descripción de lo que supuestamente hizo el agente a observar el entorno donde lo hizo. Pero una captura seleccionada por el propio implementador no es una prueba independiente. El entorno de ejecución, los datos de prueba y la versión probada siguen importando. El acceso a redes internas debe ser mínimo y explícito.

## Después del código: evidencias en la PR

[Pull Request Artifacts](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/) está en preview pública desde el 15 de diciembre. Me interesa la posibilidad de tener los resultados de la revisión junto al cambio, sin obligar a navegar por varios runs ni descargar un ZIP para entenderlo.

En [AcademyVerso](https://github.com/davidop/academyverso-2026/pull/222#issuecomment-7755688880) hemos reproducido tres PRs históricas de un flujo agéntico. Las vistas de Projections muestran el mapa del repositorio, las capacidades declaradas y los cambios de coordinación. En [#223](https://github.com/davidop/academyverso-2026/pull/223) hemos integrado una vista de WorldSpec en el flujo habitual. La prueba con una nueva PR del agente aún está pendiente de evidencia.

La publicación nativa del visor de Projections en PR Artifacts todavía no está disponible en las releases probadas; el equipo trabaja en [#1198](https://github.com/githubnext/projections/pull/1198). Los PNG del ejemplo se muestran en comentarios, no en la nueva pestaña.

No confundir los artefactos de Actions, las imágenes en comentarios y los artefactos propios de una PR. Son mecanismos diferentes. El registro de autorización y las evidencias históricas deben sobrevivir a la actualización de una vista.

## Automatización y revisión proporcional

[Copilot Automations](https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/) permite compartir automatizaciones, cambiar de rama con permiso y trabajar con artefactos de issues y PRs. Es especialmente interesante para reproducir incidencias y adjuntar resultados de pruebas. El anuncio restringe Automations a repositorios privados e internos con planes Copilot de pago; no daría por hecho que podemos sustituir con ello nuestras Actions públicas.

[Agent Merge](https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/) incorpora la resolución automática de feedback y alertas seleccionadas. No lo interpretaría como autorización para aprobar o mezclar cualquier cambio. Cada iteración debe invalidar evidencias anteriores si cambia el commit.

[Adaptive y Max review](https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/) son GA. Adaptive elige intensidad según riesgo y complejidad, dentro del límite configurado. Max emplea más trabajo y créditos. El cambio de valor por defecto anunciado para el 14 de enero de 2027 tiene implicaciones presupuestarias: conviene decidir el nivel máximo y revisar el coste antes de activar políticas amplias.

## Cómo lo organizaría

| Momento | Interfaz | Evidencia y control |
| --- | --- | --- |
| Descubrir | Issue y páginas colaborativas | Necesidad, alcance, supuestos |
| Diseñar | Issue Artifacts | Contrato e intención revisada |
| Implementar | Sesión del agente | Commit y entorno identificables |
| Verificar | Actions, análisis y navegador | Pruebas independientes, límites |
| Revisar | PR, PNG y PR Artifacts | Diferencias, hallazgos, procedencia |
| Entregar | Merge y despliegue | Decisión, receipt y recuperación del requisito |

Es un diseño propuesto, no un pipeline integrado que GitHub ofrezca listo para usar. No utilizaría un LLM para todo. Un extractor determinista, un test o una regla pueden ser suficientes para comprobar una propiedad concreta. Los agentes sirven cuando necesitamos explorar, interpretar o corregir algo que no hemos podido reducir a una comprobación.

La oportunidad que veo no consiste en añadir más agentes al proceso, sino en reducir la distancia entre lo que se decidió, lo que se construyó y lo que podemos comprobar.

## Referencias

- [Changelog de GitHub](https://blog.github.com/changelog/)
- [Caso de AcademyVerso](https://github.com/davidop/academyverso-2026/pull/222)
- [Prototipo de conformidad en Canvas](https://github.com/svg153/canvas-software-factory/pull/479)
- [Harness engineering for coding agent users, Birgitta Böckeler](https://martinfowler.com/articles/harness-engineering.html)

Estado del análisis: 16 de diciembre de 2026. Volver a comprobar previews y precios antes de publicar o implementar.
