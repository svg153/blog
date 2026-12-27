---
title: "De WalkPad a mi Toputure TP6 en Home Assistant: protocolo, repos y seguridad"
description: "Cómo pasé de un post sobre una cinta gamificada a integrar mi Toputure TP6 en Home Assistant: pruebas BLE, protocolo FitShow, cuatro repos separados, revisión de seguridad y contribución upstream."
date: "2026-12-27"
tags: ["Home Assistant", "Bluetooth", "Open Source", "DIY", "AI Agents"]
featured: false
---

Tengo una cinta de correr Toputure TP6 en el despacho, al lado de la mesa elevable, y Home Assistant funcionando en Docker Desktop sobre Windows. Un día vi en Twitter/X un post sobre cómo alguien había convertido su cinta de andar en un panel gamificado con rachas, niveles y un Camino de Santiago virtual. La idea me gustó lo suficiente como para buscar el proyecto original: [`mutonby/walkpad`](https://github.com/mutonby/walkpad).

La pregunta era sencilla: ¿podía montar algo parecido para mi TP6 sin pelearme con la app oficial y sin dejar de usar Home Assistant como cerebro de la casa?

La respuesta acabó siendo más grande que un simple dashboard. Terminé separando el trabajo en cuatro repositorios, escribiendo una librería de protocolo desde cero, publicando una integración de Home Assistant, montando un panel web local y añadiendo un servidor MCP para agentes. Esto es todo lo que pasó por el camino.

## La idea: WalkPad

[`mutonby/walkpad`](https://github.com/mutonby/walkpad) es un proyecto MIT publicado a finales de diciembre de 2026. Su README lo describe muy bien: un dashboard gamificado para la KingSmith WalkingPad Z1 en macOS, totalmente local, que lee pasos, distancia y velocidad por Bluetooth y añade objetivo diario, rachas, niveles, logros, un Camino de Santiago virtual de 770 km y control remoto de la cinta.

Por debajo usa **FTMS** (Fitness Machine Service) más un handshake propietario de KingSmith. No necesita la app oficial ni conexión a Internet. Para una cinta de escritorio con Home Assistant ya funcionando, era exactamente el tipo de idea que apetece copiar.

Pero había una diferencia importante: mi cinta no es una KingSmith. Es una Toputure TP6 con módulo `FITSHOW FS-BT-C1`, firmware `V2.6.3`, y su Bluetooth no se comporta igual.

Podría haber hecho un fork de WalkPad y adaptarlo, pero habría sido un fork con una divergencia enorme: WalkPad habla BLE directamente y está pensado para macOS. En mi casa Home Assistant ya es quien debe poseer la conexión Bluetooth. Dos procesos peleando por la misma cinta solo traen desconexiones y rarezas. Ese fue el primer cambio de enfoque: **no replicar WalkPad, sino construir una integración que encajara con Home Assistant** y reutilizar la idea de gamificación como capa visual.

Esto conecta bastante con lo que conté en [Antes de generar código: ¿USE, CONTRIBUTE, FORK o BUILD?](/blog/posts/use-contribute-fork-build/): la decisión no era “forkear o copiar”, sino entender qué parte del problema ya estaba resuelta y cuál faltaba.

## Primeras pruebas: qué es realmente la TP6

Antes de escribir nada definitivo, tocaba escuchar a la cinta. Con Python y [Bleak](https://github.com/hbldh/bleak) escaneé el Bluetooth de casa y encontré la TP6 anunciando dos servicios interesantes:

- **FTMS** (`0x1826`): el estándar de máquinas deportivas, con Treadmill Data (`0x2ACD`), rango de velocidad (`0x2AD4`), Control Point (`0x2AD9`) y estado (`0x2ADA`).
- **FitShow** (`0xFFF0`, notify `0xFFF1`, write `0xFFF2`), más una variante legacy en `0xFFE0`. Las tramas empiezan por `0x02`, terminan por `0x03` y llevan un XOR de comprobación.

El primer descubrimiento incómodo: la TP6 anuncia FTMS, pero los datos que da por esa vía están incompletos. La **distancia total de FTMS es siempre 0**, incluso después de caminar, y la extensión de pasos (`0x2001`, bit 13) también es siempre 0.

La distancia real aparece en las respuestas FitShow `0x51`. En una trama de 14 bytes, los campos que importan son el estado en el byte 1, la velocidad multiplicada por 10 en el byte 2, la inclinación en el 3, el tiempo en `4..5`, la **distancia en metros en `6..7`** (uint16 little endian), la energía en `8..9`, los pasos en `10..11` y la frecuencia cardiaca en el 12. El estado es un enum nada trivial: `0` idle, `2` starting, `3` running, `4` stopped, `6` llave de seguridad retirada, `7` calibrando y `10` pausado, entre otros. La llave de seguridad merece mención aparte: en estado `6` la respuesta es corta (`51 06`) y la cinta no arranca.

Para el control usé las tramas FitShow `0x53`: `01` para iniciar con un payload de 10 bytes, `02 <velocidad*10> <inclinación>` para velocidad objetivo mientras la cinta está en marcha, `03` para parar, `06` para pausar y `00` para el perfil de usuario. La velocidad máxima y mínima la responde la propia cinta con `50 02`, que devuelve `50 02 78 0A`, es decir, 12,0 y 1,0 km/h.

Con la llave roja puesta y una persona delante probé el flujo real: Start, 1,0 → 2,0 → 3,0 km/h y Stop con rampa de bajada. Funcionó. Después hice una prueba caminando 21 segundos a 2,0 km/h: la distancia llegó a 10 metros y los pasos siguieron en 0. Conclusión práctica: en la TP6 los pasos hay que estimarlos a partir de la distancia y una longitud de zancada configurable, marcándolos como `estimated`.

### El problema del Bluetooth en Windows

Home Assistant corre en Docker Desktop. El contenedor no puede acceder al Bluetooth del host, así que monté un proxy BLE en Windows con [`yuzi-co/btproxy`](https://github.com/yuzi-co/btproxy) v0.11.0 (MIT, WinRT). Expone una API compatible con ESPHome y Home Assistant lo descubre como proxy Bluetooth. A partir de ahí la arquitectura queda limpia: **Home Assistant es el único que habla con la cinta** y todo lo demás consume sus entidades.

## Del prototipo a cuatro componentes

El primer prototipo fue rápido porque cogí [`dwyschka/treadmill_hacs`](https://github.com/dwyschka/treadmill_hacs), una integración FitShow para Home Assistant, y le fui tocando el parser para probar la TP6. Funcionó como campo de pruebas, pero salió un problema legal: ese repositorio **no tiene archivo de licencia**. Cualquier código derivado se queda sin una base clara para redistribuirse.

Así que rehíce las piezas publicables desde cero, separando responsabilidades en cuatro repositorios con licencia MIT:

| Repo | Responsabilidad |
| --- | --- |
| [`svg153/fitshow-treadmill`](https://github.com/svg153/fitshow-treadmill) | Librería Python asíncrona, códec del protocolo FitShow/FTMS, cliente Bleak, simulador, CLI y tests |
| [`svg153/ha-toputure-tp6`](https://github.com/svg153/ha-toputure-tp6) | Integración personalizada de Home Assistant: descubrimiento, sensores, controles, diagnóstico y opciones |
| [`svg153/treadmill-dashboard`](https://github.com/svg153/treadmill-dashboard) | Panel web local: sesiones en SQLite, estadísticas, gamificación, CSV y controles protegidos |
| [`svg153/treadmill-mcp`](https://github.com/svg153/treadmill-mcp) | Servidor MCP para agentes: lectura de estado y sesiones, pausa/parada opcionales y **nunca** arrancar ni cambiar velocidad |

La arquitectura final queda así:

```mermaid
flowchart LR
  TP6["Toputure TP6"] -->|BLE| BT["btproxy (Windows)"]
  BT -->|API ESPHome| HA["Home Assistant + toputure_tp6"]
  HA -->|REST API| DASH["treadmill-dashboard"]
  DASH -->|HTTP local| MCP["treadmill-mcp"]
```

La separación no es burocracia. La librería se puede probar con un `SimulatedTransport` sin cinta delante; la integración de HA solo gestiona entidades y conexión; el dashboard es un consumidor de la API REST de HA que no necesita el token en el navegador; y el MCP es una capa fina y sin permisos de movimiento.

### La integración de Home Assistant

[`ha-toputure-tp6`](https://github.com/svg153/ha-toputure-tp6) descubre dispositivos que anuncien FTMS o FitShow y también permite elegir cualquier dispositivo BLE con nombre. Expone sensores de velocidad, distancia, tiempo, inclinación, calorías, frecuencia cardiaca, pasos y estado; un `number` de velocidad objetivo; botones de start, pause y stop; un switch de conexión Bluetooth para liberar la cinta a la app oficial; un sensor binario de conectividad y un botón de reconexión manual. Las opciones permiten cambiar la zancada y el peso corporal.

El detalle de seguridad más importante está en el estado: `safety_key` aparece como estado propio y la integración sabe que en ese estado no se puede arrancar. La idea del sensor de conectividad y del botón de reconexión está inspirada en `mcdax/hass-walkingpad` y `FloF317/ha-merach-treadmill`; la implementación es propia y el crédito está en el README.

### El dashboard y el MCP

[`treadmill-dashboard`](https://github.com/svg153/treadmill-dashboard) lee las entidades de Home Assistant por REST y guarda las sesiones en SQLite. Muestra estado en vivo, estadísticas por día, semana, mes, año y total, racha, nivel, XP, logros, un Camino de Santiago virtual de 770 km, gráfica de siete días, exportación CSV y controles de start, pausa, parada y velocidad objetivo. Los controles piden confirmación en el navegador y el servidor vuelve a comprobar `confirm: true`, que la cinta esté en marcha para cambiar velocidad y que no falte la llave de seguridad. La gamificación está inspirada en WalkPad y así queda acreditado.

[`treadmill-mcp`](https://github.com/svg153/treadmill-mcp) expone ese mismo estado a agentes por stdio. Por defecto es solo lectura; pausa y parada requieren activar una variable de entorno. No existe herramienta para arrancar la cinta ni para cambiar la velocidad. Es una decisión deliberada: el control físico y la parada de emergencia tienen que seguir siendo humanos.

## Mirar el ecosistema antes (y después) de construir

Antes de escribir código revisé varios proyectos. No todos encajaban, pero todos dejaron algo:

| Repo | Licencia | Qué aportó |
| --- | --- | --- |
| [`mutonby/walkpad`](https://github.com/mutonby/walkpad) | MIT | Inspiración de producto: objetivo diario, rachas, niveles, logros y Camino de Santiago |
| [`mcdax/hass-walkingpad`](https://github.com/mcdax/hass-walkingpad) | MIT | Integración HA para WalkingPad con FTMS, WiLink y Sperax. Idea del sensor de conectividad y del botón de reconexión |
| [`FloF317/ha-merach-treadmill`](https://github.com/FloF317/ha-merach-treadmill) | MIT | Otra implementación FitShow en HA; contraste de protocolo e idea del sensor de conectividad |
| [`dudanov/hassio-ftms`](https://github.com/dudanov/hassio-ftms) | Apache-2.0 | Referencia de FTMS genérico en HA |
| [`cagnulein/qdomyos-zwift`](https://github.com/cagnulein/qdomyos-zwift) | GPL-3.0 | Conocimiento comunitario de protocolos deportivos; solo referencia, sin código |
| [`ph4r05/ph4-walkingpad`](https://github.com/ph4r05/ph4-walkingpad) | MIT | Controlador WiLink clásico; idea del registro JSON de estados en el CLI |
| [`dwyschka/treadmill_hacs`](https://github.com/dwyschka/treadmill_hacs) | Sin licencia | Observaciones iniciales de FitShow; no se reutilizó código en los repos publicados |

La parte interesante fue devolver conocimiento. Abrí cuatro issues upstream con los hallazgos de la TP6: [mcdax/hass-walkingpad#42](https://github.com/mcdax/hass-walkingpad/issues/42), [FloF317/ha-merach-treadmill#1](https://github.com/FloF317/ha-merach-treadmill/issues/1), [dwyschka/treadmill_hacs#1](https://github.com/dwyschka/treadmill_hacs/issues/1) y [dudanov/hassio-ftms#64](https://github.com/dudanov/hassio-ftms/issues/64). En todos los casos el foco eran las limitaciones reales de FTMS en esta cinta y las tramas FitShow que sí funcionan.

También hubo una lección de higiene de licencias. Durante la revisión de créditos detecté que el componente de HA todavía tenía demasiada semejanza con el código sin licencia del prototipo. Lo reescribí limpio antes de publicarlo y dejé por escrito qué ideas venían de cada proyecto. Si algo no se puede redistribuir, se reimplementa o se deja fuera; no se disimula con un crédito.

## Seguridad en algo que mueve una cinta

Una cinta de correr no es un blog. Si el software falla, hay una persona encima y un motor debajo. Por eso las reglas de seguridad se aplicaron en todas las capas:

- La llave roja es obligatoria y la cinta no arranca en estado `safety_key`.
- No hay automatización de arranque por voz, agenda ni agente. El dashboard pide confirmación y el servidor la exige también. El MCP no expone `start` ni velocidad. El CLI necesita `--yes` y limita la velocidad a 6 km/h salvo que se pase `--allow-high-speed`.
- En la revisión de seguridad del dashboard aparecieron CSRF, DNS rebinding y falta de validación de `Content-Type`. Se corrigieron con allowlist de `Host`, comparación de `Origin` con el `Host` y exigencia de JSON en las mutaciones.
- La API del dashboard devolvía detalles de errores de Home Assistant y `last_error` con el mensaje crudo. Ahora el detalle va al log del servidor y el cliente recibe códigos genéricos.
- El parser FTMS podía lanzar `IndexError` con una trama truncada. Se añadió comprobación de longitud y un test.
- El flujo de configuración de HA podía lanzar `KeyError` si el formulario llegaba obsoleto. Ahora comprueba que el dispositivo siga en la lista visible.
- La integración dependía de `fitshow-treadmill` desde PyPI, un nombre que ni siquiera está publicado por nosotros. Eso es un riesgo de supply chain y un paso manual de instalación. La versión 0.2.1 **vendoriza el runtime MIT** dentro de `_vendor/fitshow_treadmill/`, deja `requirements: []` en el manifest y funciona aunque desinstales el paquete del contenedor. Lo verifiqué así.

En GitHub, los cuatro repos tienen workflows con acciones fijadas por SHA, permisos mínimos y `persist-credentials: false`, además de secret scanning, push protection, Dependabot y CodeQL activados. La librería tiene 17 tests, el dashboard 11, el MCP 5 y la integración una validación estática que comprueba manifest, traducciones y runtime vendorizado.

## Lo que me llevo

La primera lección es que **buscar antes de construir no significa solo copiar**. A veces significa descubrir que el 80% del protocolo ya está documentado por la comunidad, que un proyecto es la inspiración correcta pero no la base técnica, o que el hueco real es la integración con tu dispositivo y tu casa.

La segunda es que la separación de componentes no es un lujo para proyectos grandes. Tener una librería con simulador, una integración de HA fina, un consumidor web y un MCP independiente hizo que cada pieza se pudiera probar y asegurar por separado. Cuando apareció un fallo de seguridad en el dashboard, no hubo que tocar el protocolo Bluetooth. Cuando cambié la dependencia de PyPI, la lógica de la cinta no se movió.

La tercera es que el hardware real manda. Un agente puede generar muchísimo código, pero la distancia real apareció en el byte 6 de una trama FitShow, la llave de seguridad devolvió un `51 06` y los pasos siguieron en 0. Eso solo se descubre conectando la cinta, midiendo y dejando tests que reproduzcan esas tramas.

Al final, WalkPad me dio la idea, Twitter/X el empujón inicial y Home Assistant la excusa perfecta para integrar la cinta en casa. El resto fue protocolo, pruebas, licencias, seguridad y separar responsabilidades hasta que cada pieza tuvo sentido por sí sola.

## Referencias

- [`mutonby/walkpad`](https://github.com/mutonby/walkpad)
- [`svg153/fitshow-treadmill`](https://github.com/svg153/fitshow-treadmill)
- [`svg153/ha-toputure-tp6`](https://github.com/svg153/ha-toputure-tp6)
- [`svg153/treadmill-dashboard`](https://github.com/svg153/treadmill-dashboard)
- [`svg153/treadmill-mcp`](https://github.com/svg153/treadmill-mcp)
- [`mcdax/hass-walkingpad`](https://github.com/mcdax/hass-walkingpad)
- [`FloF317/ha-merach-treadmill`](https://github.com/FloF317/ha-merach-treadmill)
- [`dudanov/hassio-ftms`](https://github.com/dudanov/hassio-ftms)
- [`cagnulein/qdomyos-zwift`](https://github.com/cagnulein/qdomyos-zwift)
- [`ph4r05/ph4-walkingpad`](https://github.com/ph4r05/ph4-walkingpad)
- [`yuzi-co/btproxy`](https://github.com/yuzi-co/btproxy)
