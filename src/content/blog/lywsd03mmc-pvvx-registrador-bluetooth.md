---
title: "Convierto un LYWSD03MMC de 12 € en un registrador BLE autónomo (y todo lo que me encontré por el camino)"
description: "Flasheo OTA del firmware PVVX sin abrir el sensor, recuperación de históricos, BTHome v2 y un adaptador Bluetooth de Windows que me obligó a usar el móvil como puente. Caso real con sus fallos y soluciones."
date: "2026-12-13"
tags: ["Home Assistant", "Bluetooth", "Xiaomi", "Firmware", "DIY"]
featured: false
---

Un Xiaomi Mi Temperature and Humidity Monitor 2 (LYWSD03MMC) cuesta poco, mide temperatura, humedad y batería, y anuncia por Bluetooth sin pareja. Con el firmware de fábrica solo sirve como registrador caprichoso de la app Mi Home. Con el firmware personalizado [PVVX/ATC MiThermometer](https://github.com/pvvx/ATC_MiThermometer) se convierte en otra cosa: un log de mediciones autónomo de ~60 días de capacidad, con publicidad BTHome v2 estándar que Home Assistant puede consumir sin nube, sin token y sin cuenta Xiaomi.

Este es el caso real completo: qué hice, en qué orden y, sobre todo, los fallos que aparecieron. Parte del diagnóstico me costó más que el flasheo en sí.

## El objetivo

Tengo Home Assistant en un PC con Windows y un proyecto de energía en casa al que quiero llevarle datos térmicos de la vivienda. El sensor va a estar normalmente lejos del Bluetooth del PC, así que el diseño es simple: el sensor registra solo todo el rato, y periódicamente lo acerco para descargar el histórico accumulated y volcarlo a Home Assistant.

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

El LYWSD03MMC no se abre sin romperlo (va con encapsulado), así que la única vía es Bluetooth OTA. Dos caminhos válidos:

1. **TelinkMiFlasher**, la web de pvvx que usa Web Bluetooth. Es la opción más cómoda si tu navegador y tu adaptador se llevan bien.
2. **ble_ota.py** del paquete [atc-mi-interface](https://pypi.org/project/atc-mi-interface/), desde Python con Bleak.

Yo acabé usando la segunda (con un parche local para conectar directamente por MAC cuando el scan por nombre fallaba, que es habitual tras activar el modo OTA). El dispositivo avisa con Mi+OTA durante unos tres minutos, el binario se transfiere, se verifica CRC y reinicia. El flash en sí funcionó a la primera.

Dos detalles que importan:

- **El scan tiene que ser activo.** Con scan pasivo, a veces el dispositivo simplemente no aparece.
- **Desvincula antes de Mi Home.** Una app emparejada retiene al sensor y este deja de anunciar. Me comí ese disgusto: el dispositivo "desaparecía" porque estaba engaged con el móvil.

Después del flasheo el sensor tarda unos 25 segundos en volver a anunciar. Esperar antes de diagnosticar nada.

## Cuando Windows deja de verte el sensor

Aquí empieza la parte interesting. Después del flash, el PC dejó de ver cualquier publicidad del sensor. El sensor, en cambio, anunciaba perfectamente: lo Veía desde el móvil.

Ese test discriminante lo acotó todo: **el fallo no era del sensor, era del stack Bluetooth del PC**. A partir de ahí, por descarte:

- ¿Pila débil? Pila CR2032 nueva. Mismo síntoma. Descartado.
- ¿Driver? Un watcher WinRT (BluetoothLEAdvertisementWatcher con el paquete `winsdk`) veía 81 anuncios de otros dispositivos en 150 segundos, así que el adaptador escaneaba bien en general.
- ¿Conexión? Todas las conexiones GATT fallaban con TimeoutError, sistemáticamente.

La causa raíz resultó ser una combinación:

1. **Una entrada de emparejamiento zombi.** Windows guardaba una entrada fantasma del dispositivo (algo tipo `BTHLE\DEV_...`) que bloqueaba la detección. Se quita desde Configuración > Bluetooth > tres puntos de la entrada > Quitar dispositivo. Sin admin, sin reiniciar. Ciclar el adaptador no lo arreglaba; quitar la entrada sí, de inmediato.
2. **Un adaptador USB que no sabe conectar.** Tras limpiar el registro (pnputil, claves BTHLE/BTHPORT), el adaptador seguía escaneando bien pero fallaba toda conexión. Conclusión honesta: ese dongle no sirve para conexión GATT fiable con este sensor. El repo de pvvx tiene issues que recogen patrones similares ([#547](https://github.com/pvvx/ATC_MiThermometer/issues/547), [#559](https://github.com/pvvx/ATC_MiThermometer/issues/559), [#290](https://github.com/pvvx/ATC_MiThermometer/issues/290)).

Lección general: "el adaptador ve anuncios pero no conecta" y "el adaptador no ve nada" son dos fallos distintos con diagnósticos distintos. Un watcher de publicidad te dice en dos minutos de cuál se trata.

## El móvil como puente: adb + DevTools Protocol

Con el PC descartado para conexión, la pregunta era cómo seguir operando el sensor (configurar, volcar histórico) sin gastar en hardware nuevo. La respuesta: el móvil ya funciona como puente Web Bluetooth, y se puede **automatizar** sin tocar la pantalla cada vez.

La receta:

1. Depuración USB activada en el Android y "permitir siempre" en el diálogo.
2. `adb forward tcp:9222 localabstract:chrome_devtools_remote`. Chrome de Android expone su socket DevTools sin necesidad de flags especiales.
3. Abrir la web app de [atc-toolkit](https://adam-nemeth.github.io/atc-toolkit/) en el móvil con `adb shell am start` y la URL.
4. Controlar la página por CDP desde el PC (WebSocket con `suppress_origin=True`, y `PYTHONIOENCODING=utf-8` en Windows para no batallar con la consola).

Con eso, volcar el histórico interno del firmware PVVX (109 lecturas en mi caso) se hizo clicando botones desde el script. Un detalle: el "descargar CSV" de la web dispara el share sheet nativo de Android, que un script no puede completar. La solución fue ir un paso más allá y extraer los datos **directamente de IndexedDB** (base `atc_history`, object store `history`) vía CDP, y convertirlos a CSV en el PC. Más fiable que cualquier descarga.

```mermaid
sequenceDiagram
    participant PC
    participant adb
    participant Movil as Móvil (Chrome)
    participant Sensor
    PC->>adb: adb forward tcp:9222
    PC->>adb: am start atc-toolkit
    PC->>Movil: CDP (websocket)
    Movil->>Sensor: Web Bluetooth
    Sensor-->>Movil: log interno
    Movil-->>PC: IndexedDB extract (CDP)
```

## Configuración final y sus trampas

Configuré el sensor como registrador autónomo: protocolo **BTHome v2**, `logEvery=30` (log interno cada ~5 minutos) y un offset de temperatura de +1.0 °C, porque el de fábrica leía bajo.

Dos trampas que me ahorraron repetir:

- **El orden de los campos numéricos de atc-toolkit no es el que parece.** El orden real de los inputs es broadcast, measure, logEvery, tempOffset, humiOffset, radio, connLatency, screen. Escribí en elcuatro creyendo que era logEvery y me comí una config incorrecta. Verifica índices antes de escribir.
- **El reloj.** El flag correcto para sincronizar la fecha es `-D` / `--set_date`. Y si el sensor no está anunciando, el CLI reintenta en silencio hasta 20 veces: parece colgado pero no lo está.

En consumo: el modo PVVX con publicidad periódica gasta más que el firmware original, a cambio de la autonomía de log. Con `logEvery=30` la capacidad es de unos 60 días y la pila dura meses. Es un intercambio razonable para un registrador.

## Integración con Home Assistant

Por ahora, el sensor escribe un JSON que Home Assistant consume con tres sensores REST (temperatura, humedad, batería) con scan_interval de 5 minutos. Sin nube Xiaomi, sin tokens, sin integración propietaria. Cuando migre Home Assistant a la NAS, la opción limpia será la integración BTHome pasiva de HA con un receptor Bluetooth, o un proxy ESP32 con [bluetooth_proxy de ESPHome](https://esphome.io/components/bluetooth_proxy/) si quiero cubrir toda la casa.

## Lo que me llevo

- Backup antes de flashear, siempre. El histórico y el firmware original son la red de seguridad.
- Test discriminante (¿otro dispositivo BT lo ve?) antes de asumir que el sensor está roto.
- Las entradas zombi de Bluetooth en Windows son reales y se arreglan en 30 segundos desde Configuración.
- Un Android con adb y CDP es un controlador Web Bluetooth programable. Cambia lo que se puede automatizar.
- Documentar el caso. Todo esto está empaquetado como una skill reutilizable ([lywsd03mmc-pvvx-ble](https://github.com/svg153/skills)) con el playbook completo: flasheo, histórico, diagnóstico del stack Windows y puente móvil.

Referencias: [pvvx/ATC_MiThermometer](https://github.com/pvvx/ATC_MiThermometer), [TelinkMiFlasher](https://pvvx.github.io/ATC_MiThermometer/TelinkMiFlasher.html), [GraphMemo](https://pvvx.github.io/ATC_MiThermometer/GraphMemo.html), [adam-nemeth/atc-toolkit](https://github.com/adam-nemeth/atc-toolkit), [hbldh/bleak](https://github.com/hbldh/bleak), [bthome.io](https://bthome.io/).