---
title: "Convierto un LYWSD03MMC de 12 € en un registrador BLE autónomo (y todo lo que me encontré por el camino)"
description: "Flasheo OTA del firmware PVVX sin abrir el sensor, recuperación de históricos, BTHome v2 y un adaptador Bluetooth de Windows que me obligó a usar el móvil como puente automatizado vía adb + CDP. Caso real con sus fallos y soluciones."
date: "2026-12-13"
tags: ["Home Assistant", "Bluetooth", "Xiaomi", "Firmware", "DIY"]
featured: false
---

Un Xiaomi Mi Temperature and Humidity Monitor 2 (LYWSD03MMC) cuesta poco, mide temperatura, humedad y batería, y anuncia por Bluetooth sin pareja. Con el firmware de fábrica solo sirve como registrador caprichoso de la app Mi Home. Con el firmware personalizado [PVVX/ATC MiThermometer](https://github.com/pvvx/ATC_MiThermometer) se convierte en otra cosa: un log de mediciones autónomo de ~60 días de capacidad, con publicidad BTHome v2 estándar que Home Assistant puede consumir sin nube, sin token y sin cuenta Xiaomi.

Este es el caso real completo: qué hice, en qué orden y, sobre todo, los fallos que aparecieron. Parte del diagnóstico me costó más que el flasheo en sí.

## El objetivo

Tengo Home Assistant en un PC con Windows y un proyecto de energía en casa al que quiero llevarle datos térmicos de la vivienda. El sensor va a estar normalmente lejos del Bluetooth del PC, así que el diseño es simple: el sensor registra solo todo el rato, y periódicamente lo acerco para descargar el histórico acumulado y volcarlo a Home Assistant.

Antes de tocar nada: backup completo. Histórico del firmware original con [lywsd03mmc-client](https://github.com/keks51/lywsd03mmc-client) (3.739 registros exportados a CSV), binario del firmware original descargado, y configuración anotada. Con eso, cualquier flasheo es reversible.

```mermaid
flowchart LR
    A[Backup histórico + firmware original] --> B[Desvincular de Mi Home]
    B --> C[Flash OTA firmware PVVX]
    C --> D[Config BTHome v2 + logEvery]
    D --> E[Registrador autónomo]
    E -->|periódicamente| F[Descarga de histórico]
    F --> G[JSON en Home Assistant]
```

## El flasheo, sin abrir el dispositivo

El LYWSD03MMC no se abre sin romperlo (va con encapsulado), así que la única vía es Bluetooth OTA. Dos caminos válidos:

1. **TelinkMiFlasher**, la web de pvvx que usa Web Bluetooth. Es la opción más cómoda si tu navegador y tu adaptador se llevan bien.
2. **ble_ota.py** del paquete [atc-mi-interface](https://pypi.org/project/atc-mi-interface/), desde Python con Bleak.

Yo acabé usando la segunda (con un parche local para conectar directamente por MAC cuando el scan por nombre fallaba, que es habitual tras activar el modo OTA). El dispositivo avisa con Mi+OTA durante unos tres minutos, el binario se transfiere, se verifica CRC y reinicia. El flash en sí funcionó a la primera.

Dos detalles que importan:

- **El scan tiene que ser activo.** Con scan pasivo, a veces el dispositivo simplemente no aparece.
- **Desvincula antes de Mi Home.** Una app emparejada retiene al sensor y este deja de anunciar. Me comí ese disgusto: el dispositivo "desaparecía" porque estaba conectado al móvil.

Después del flasheo el sensor tarda unos 25 segundos en volver a anunciar. Esperar antes de diagnosticar nada.

## Cuando Windows deja de verte el sensor

Aquí empieza la parte interesante. Después del flash, el PC dejó de ver cualquier publicidad del sensor. El sensor, en cambio, anunciaba perfectamente: lo veía desde el móvil.

Ese test discriminante lo acotó todo: **el fallo no era del sensor, era del stack Bluetooth del PC**. A partir de ahí, por descarte:

- ¿Pila débil? Pila CR2032 nueva. Mismo síntoma. Descartado.
- ¿Driver? Un watcher WinRT (BluetoothLEAdvertisementWatcher con el paquete `winsdk`) veía 81 anuncios de otros dispositivos en 150 segundos, así que el adaptador escaneaba bien en general.
- ¿Conexión? Todas las conexiones GATT fallaban con TimeoutError, sistemáticamente.

La causa raíz resultó ser una combinación:

1. **Una entrada de emparejamiento zombi.** Windows guardaba una entrada fantasma del dispositivo (algo tipo `BTHLE\DEV_...`) que bloqueaba la detección. Se quita desde Configuración > Bluetooth > tres puntos de la entrada > Quitar dispositivo. Sin admin, sin reiniciar. Ciclar el adaptador no lo arreglaba; quitar la entrada sí, de inmediato.
2. **Un adaptador USB que no sabe conectar.** Tras limpiar el registro (pnputil, claves BTHLE/BTHPORT), el adaptador seguía escaneando bien pero fallaba toda conexión. Conclusión honesta: ese dongle no sirve para conexión GATT fiable con este sensor. El repo de pvvx tiene issues que recogen patrones similares ([#547](https://github.com/pvvx/ATC_MiThermometer/issues/547), [#559](https://github.com/pvvx/ATC_MiThermometer/issues/559), [#290](https://github.com/pvvx/ATC_MiThermometer/issues/290)).

Lección general: "el adaptador ve anuncios pero no conecta" y "el adaptador no ve nada" son dos fallos distintos con diagnósticos distintos. Un watcher de publicidad te dice en dos minutos de cuál se trata.

## El móvil como puente: adb + DevTools Protocol (la parte profunda)

Con el PC descartado para conexión, la pregunta era cómo seguir operando el sensor (configurar, volcar histórico) sin gastar en hardware nuevo. La respuesta: un Android funciona como puente Web Bluetooth perfecto, y — esto es lo que hizo interesante el caso — se puede **automatizar casi por completo** desde el PC usando adb y el Chrome DevTools Protocol (CDP).

La arquitectura es esta:

```mermaid
sequenceDiagram
    participant PC as PC (Python)
    participant adb
    participant Movil as Móvil (Chrome)
    participant Sensor
    PC->>adb: adb forward tcp:9222 localabstract:chrome_devtools_remote
    PC->>adb: am start https://... (abrir atc-toolkit)
    PC->>Movil: CDP por WebSocket (Runtime.evaluate, Input.dispatchMouseEvent)
    Movil->>Sensor: Web Bluetooth (requestDevice + GATT)
    Sensor-->>Movil: log interno
    Movil-->>PC: volcado IndexedDB vía CDP
    PC->>PC: conversión a CSV y backup
```

### Montar el túnel, paso a paso

1. **Depuración USB** activada en el Android (7 toques en "Número de versión" en Ajustes > Sobre el teléfono) y "Permitir siempre" en el diálogo de confianza. Sin esto, el móvil solo aparece como dispositivo MTP y adb no lo ve.
2. **El túnel**: `adb forward tcp:9222 localabstract:chrome_devtools_remote`. Chrome de Android expone su socket de DevTools en ese socket abstracto sin necesidad de flags especiales. A partir de ahí, `http://localhost:9222/json` (en el PC) lista las pestañas abiertas y su URL de WebSocket.
3. **Abrir la web app** desde el PC: `adb shell am start -a android.intent.action.VIEW -d "https://adam-nemeth.github.io/atc-toolkit/"`. La página carga con `navigator.bluetooth` disponible: es Web Bluetooth de verdad, con el stack BLE del móvil.

### El primer obstáculo real: el clic que no era un clic

Con el WebSocket montado, la primera tentación es evaluar `document.querySelector('#btnConnect').click()` en la página. **No funciona.** `navigator.bluetooth.requestDevice()` exige *user activation*: un gesto de usuario genuino del navegador. El `.click()` sintético desde JavaScript no lo es, y la llamada falla silenciosamente o lanza `DOMException`.

La solución está en el propio CDP: `Input.dispatchMouseEvent` inyecta eventos de ratón por el canal de entrada del navegador, que sí cuentan como user activation. El script que acabé usando calcula el centro del elemento y dispara pulsación y liberación reales:

```python
# click genuino vía CDP (resumen)
ws.send(json.dumps({"id": 1, "method": "Runtime.evaluate", "params": {
    "expression": """
        (() => { const el = document.querySelector('%s');
          el.scrollIntoView({block:'center'});
          const r = el.getBoundingClientRect();
          return JSON.stringify({x: r.x + r.width/2, y: r.y + r.height/2}); })()
    """, "returnByValue": True}}))
# -> x,y del centro del elemento
ws.send(json.dumps({"id": 2, "method": "Input.dispatchMouseEvent",
    "params": {"type": "mousePressed", "x": x, "y": y,
               "button": "left", "clickCount": 1, "pointerType": "mouse"}}))
ws.send(json.dumps({"id": 3, "method": "Input.dispatchMouseEvent",
    "params": {"type": "mouseReleased", "x": x, "y": y,
               "button": "left", "clickCount": 1, "pointerType": "mouse"}}))
```

Con eso, el botón "Connect" de la web respondía y aparecía el picker de Bluetooth del móvil.

### El bucle de clics con condiciones de parada

Operar una web que habla con un dispositivo BLE es asíncrono y lento: la conexión GATT puede tardar segundos y el estado de la página cambia sin avisar. El patrón que funcionó para cada paso (conectar, leer config, volcar log, sincronizar reloj) es el mismo:

1. Clic genuino en el botón objetivo.
2. **Polling** de estado vía `Runtime.evaluate`: en vez de adivinar cuándo terminó la operación, se consulta la página (¿aparece "Connected to"? ¿el formulario de config tiene valores? ¿ha llegado la muestra al final del log?).
3. Condición de parada con timeout y reintento acotado (yo: intentos cortos, 1,5 s entre clics y estado).

Un detalle de UI que muerde: la sección de configuración del toolkit está dentro de un `<details>` plegado. Si no se abre (`el.open = true`) antes de clicar sus botones, las coordenadas del elemento son 0,0 y el clic se pierde en el header. Los helpers de CDP deben verificar que el elemento tiene bounding box real antes de clicar.

### Los fallos concretos (y su arreglo)

- **403 Forbidden al conectar el WebSocket.** El cliente WebSocket envía un header `Origin: http://localhost:9222` que el endpoint de CDP rechaza. Se arregla con `suppress_origin=True` en `websocket.create_connection`.
- **La consola de Windows rompe con caracteres no ASCII.** `PYTHONIOENCODING=utf-8` en cada llamada, o crashes de encoding cuando la página devuelve acentos o símbolos.
- **La pantalla del móvil se duerme y el socket CDP desaparece.** Chrome en Android deja de responder cuando la pantalla entra en doze; el túnel de adb persiste pero el socket `@chrome_devtools_remote` muere. Solución: móvil desbloqueado durante la operación, y relanzar Chrome con `am start` lo restaura. Lo peor: `adb shell input keyevent KEYCODE_WAKEUP` no funciona sin activar "USB debugging (security settings)" (en móviles Xiaomi/Redmi, `SecurityException` por falta de `INJECT_EVENTS`), así que no puedes ni despertar el móvil por software sin ese ajuste — todo hay que hacerlo vía CDP sobre Chrome.
- **El diálogo nativo del picker Bluetooth no es automatizable** (y no debería serlo): en la primera conexión, un humano tiene que elegir el dispositivo y pulsar "Permitir". Todo lo posterior (lecturas, config, volcados) sí es 100 % scriptable.
- **El "Export CSV" de la web abre el share sheet nativo de Android** (`com.android.intentresolver`), que un script no puede completar. Esto obligó a ir más allá, y el resultado fue mejor (ver abajo).

### Sacar el histórico sin downloads: IndexedDB directamente

La web del toolkit guarda el histórico descargado en IndexedDB del navegador del móvil (base `atc_history`, object store `history`). En vez de pelearse con el share sheet, se extrae con un `Runtime.evaluate` y se convierte a CSV en el PC:

```javascript
// ejecutado en la página del móvil vía CDP
const db = await new Promise((res, rej) => {
  const rq = indexedDB.open('atc_history');
  rq.onsuccess = () => res(rq.result); rq.onerror = () => rej(rq.error);
});
const tx = db.transaction('history', 'readonly');
const req = tx.objectStore('history').get('sensor'); // clave = nombre BLE del sensor
const rec = await new Promise(res => { req.onsuccess = () => res(req.result); });
// rec.samples = [[offset_segundos, temp, hum, mV], ...]
JSON.stringify(rec);
```

Las muestras vienen con timestamps como offset en segundos desde el epoch del dispositivo; en el PC se convierten a ISO-8601 y se unen al histórico existente. En mi caso: 109 lecturas volcadas, reloj sincronizado, y el backup guardado en el repo. Más fiable que cualquier descarga, y reproducible cada vez que acerques el sensor al móvil.

### Seguridad del túnel

`adb forward` expone el CDP de Chrome **en localhost del PC**, sin autenticación: cualquiera con acceso a ese puerto controla la pestaña. Durante la operación, deja el túnel solo mientras lo usas (`adb forward --remove tcp:9222` al terminar) y no lo expongas a la red. Es un puente de mantenimiento, no una superficie permanente.

## Si prefieres que una IA navegue por ti

El enfoque CDP a mano es determinista y sin dependencias, pero escribe mucho "pegamento". En 2026 hay alternativas que delegan la navegación en un agente:

- **Playwright MCP** puede adjuntarse a un Chrome existente con `--cdp-endpoint`: apuntándolo al mismo túnel de adb, un agente dirige la web del toolkit por snapshots de accesibilidad (texto, no capturas), que es más robusto que clicar por coordenadas.
- **Chrome DevTools MCP** da al agente acceso nativo al protocolo: además de clicar, puede inspeccionar consola y red cuando algo falla — útil para diagnosticar por qué el picker no aparece.
- **Agentes de navegador integrados** (los de Copilot, Claude in Chrome, browser-use) permiten pedir "conecta al sensor y volca el histórico" en lenguaje natural. Válido para operaciones puntuales y exploración de UIs nuevas; menos fiable para flujos que quieres repetir exactamente igual dentro de seis meses.

Mi recomendación, que es lo que acaba funcionando en la práctica: **la IA para descubrir, el script para repetir**. Que un agente explore la web, encuentre los selectores y resuelva los fallos raros; y después, un par de scripts CDP deterministas (eval + clic genuino + polling) para el flujo de volcado periódico. Y ojo con el límite de fondo: el diálogo nativo del picker Web Bluetooth siempre necesita a un humano la primera vez. Ningún agente lo salta, ni debería.

Extrapolando: el estándar WebMCP (Chrome 146, `navigator.modelContext`) apunta a que las propias webs expongan sus capacidades como herramientas para agentes. Si el toolkit de pvvx o el de atc-toolkit lo adoptan algún día, todo este puente se reducirá a "pídeselo al agente". Mientras tanto, adb + CDP funciona hoy y con cualquier móvil Android.

## Configuración final y sus trampas

Configuré el sensor como registrador autónomo: protocolo **BTHome v2**, broadcast cada ~2,5 s y `logEvery=30` (log interno cada ~5 minutos, capacidad de unos 60 días).

Tres trampas que me ahorraron repetir:

- **El orden de los campos numéricos de atc-toolkit no es el que parece.** El orden real de los inputs es broadcast, measure, logEvery, tempOffset, humiOffset, radio, connLatency, screen. Escribí en el cuarto campo creyendo que era logEvery y me comí una config incorrecta. Verifica los índices antes de escribir.
- **Los campos "offset" de temperatura y humedad no son calibración.** En v5.9 esos bytes guardan timing del broadcast y flags de pantalla (lo dice el propio help del toolkit). Tocarlos no calibra nada: rompe el broadcast. Los dejé como estaban.
- **El reloj.** El sensor llevaba ~499.000 horas de retraso (no tenía reloj en absoluto). El flag correcto para sincronizar la fecha es `-D` / `--set_date`. Y si el sensor no está anunciando, el CLI reintenta en silencio hasta 20 veces: parece colgado pero no lo está.

En consumo: el modo PVVX con publicidad periódica gasta más que el firmware original, a cambio de la autonomía de log. Con `logEvery=30` la pila dura meses. Es un intercambio razonable para un registrador.

## Integración con Home Assistant

Por ahora, el sensor escribe un JSON que Home Assistant consume con tres sensores REST (temperatura, humedad, batería) con scan_interval de 5 minutos. Sin nube Xiaomi, sin tokens, sin integración propietaria. Cuando migre Home Assistant a la NAS, la opción limpia será la integración BTHome pasiva de HA con un receptor Bluetooth, o un proxy ESP32 con [bluetooth_proxy de ESPHome](https://esphome.io/components/bluetooth_proxy/) si quiero cubrir toda la casa.

## Lo que me llevo

- Backup antes de flashear, siempre. El histórico y el firmware original son la red de seguridad.
- Test discriminante (¿otro dispositivo BT lo ve?) antes de asumir que el sensor está roto.
- Las entradas zombi de Bluetooth en Windows son reales y se arreglan en 30 segundos desde Configuración.
- Un Android con adb y CDP es un controlador Web Bluetooth programable. Cambia lo que se puede automatizar.
- Con los agentes de navegador, el flujo maduro es híbrido: la IA descubre selectores y resuelve fallos, los scripts deterministas repiten el volcado periódico.
- Documentar el caso. Todo esto está empaquetado como una skill reutilizable ([lywsd03mmc-pvvx-ble](https://github.com/svg153/skills)) con el playbook completo: flasheo, histórico, diagnóstico del stack Windows y puente móvil.

Referencias: [pvvx/ATC_MiThermometer](https://github.com/pvvx/ATC_MiThermometer), [TelinkMiFlasher](https://pvvx.github.io/ATC_MiThermometer/TelinkMiFlasher.html), [GraphMemo](https://pvvx.github.io/ATC_MiThermometer/GraphMemo.html), [adam-nemeth/atc-toolkit](https://github.com/adam-nemeth/atc-toolkit), [hbldh/bleak](https://github.com/hbldh/bleak), [bthome.io](https://bthome.io/).