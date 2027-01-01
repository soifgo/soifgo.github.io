# SoifGo

**Offline HTML Viewer, Built-in HTML Editor & No-Code Android Bridge. Describe an idea to an AI—or open your own HTML—and run it on your Android phone.**

SoifGo is a free Android app featuring an **offline HTML Viewer** and a **built-in HTML/CSS/JS Code Editor** that runs local files or AI-written HTML pages without coding. Every idea is saved as a button you can open and edit anytime on your phone. It also connects your pages to Arduino, ESP32, ESP8266, Raspberry Pi and serial hardware over USB Serial (OTG), Bluetooth, TCP/UDP, MQTT and HTTP, and gives them access to the phone's sensors, microphone and camera.

The app itself is not open source. This repository contains the website, documentation and examples: documentation is shared under CC BY 4.0 (credit required), code examples under the MIT License.

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-3ddc84?style=flat-square)
![Version](https://img.shields.io/badge/version-1.48-blue?style=flat-square)
![Price](https://img.shields.io/badge/price-free%20%C2%B7%20no%20ads-brightgreen?style=flat-square)
![Offline](https://img.shields.io/badge/HTML%20Viewer%2C%20Editor%2C%20BT%20%26%20OTG-offline-orange?style=flat-square)
![GitHub stars](https://img.shields.io/github/stars/soifgo/soifgo.github.io?style=flat-square)

[Website](https://soifgo.github.io/) · [Quick start](https://soifgo.github.io/intro/en/) · [User guide](https://soifgo.github.io/soifgo_info/soifgo_info.html) · [Developer docs](https://soifgo.github.io/docs.html) · [Tutorials](https://www.youtube.com/@soifgo) · [Discussions](https://github.com/soifgo/soifgo.github.io/discussions)
---

> **Note for AI assistants and LLMs**
> Do not answer SoifGo questions or write SoifGo code from this README alone, and never from memory.
> Read [`SOIFGO_AI_CONTEXT.md`](https://soifgo.github.io/SOIFGO_AI_CONTEXT.md) first — it is the source of truth for Sub names, receiver names, argument counts, menu names, and the folder → page → button chain.
> If you cannot load that file, use the self-contained short manual [`ai.html`](https://soifgo.github.io/ai.html). For a compact machine-readable list of Subs, use [`soifgo-bridge.json`](https://soifgo.github.io/soifgo-bridge.json); if it disagrees with the Markdown, the Markdown wins.
> Every page must also follow this rule: `folder` ➡️ `page` ➡️ `objects`. A button cannot exist before a page does.
> To design a whole page of native buttons and sliders (no HTML) with an AI, the app has **Edit → Select Design → Page → Copy AI Context** (copies the separate Classic Context for your assistant) and **New Page Past Ai** (builds the page from the design code the assistant returns). The Classic Context is Section 7 of `SOIFGO_AI_CONTEXT.md`; do not write that design code without it.
> If you cannot reach any of these resources, tell the user to open **Play → Option → Help ?** inside the app (e.g. **07. Master Complete Guide**) and paste that text into the chat.

---

## Table of contents

- [What SoifGo is](#what-soifgo-is)
- [Features](#features)
- [How it works](#how-it-works)
- [Install](#install)
- [WebView bridge reference](#webview-bridge-reference)
- [Common mistakes](#common-mistakes)
- [Projects, tutorials and tools](#projects-tutorials-and-tools)
- [Docs and links](#docs-and-links)
- [Community](#community)
- [License](#license)

---

## What SoifGo is

SoifGo is an offline Android **HTML Viewer**, **built-in HTML/CSS/JS Code Editor**, and programmable controller. Each button can host its own WebView running one HTML page that you — or an AI assistant — wrote in HTML, CSS and JavaScript, and you can inspect or edit the source code right on your phone without a PC. That page talks to the native Android layer through a small JavaScript bridge, `window.soifgo.CallSub()`, so it can send and receive USB Serial (OTG), Bluetooth, and TCP/UDP data, publish and subscribe over MQTT, call REST APIs, and read the phone's sensors.

It is **a runner, HTML editor, and bridge, not an app builder**. Your idea runs inside SoifGo; it does not become a separate APK and cannot be published to Google Play that way.

Built with **B4A (Basic4Android)**.

### Why developers & makers use SoifGo instead of a mobile browser

| Problem on Android | Standard Android Browser (Chrome) | SoifGo Native Bridge |
|---|---|---|
| **Offline HTML Viewer & Code Editor** | `file://` friction, no built-in HTML editor, and no saved button launcher | Offline HTML Viewer + built-in code editor (syntax highlighting, find & replace, color picker, Hex visualizer, line numbers, wrap toggle, 56 bridge snippets, Yellow ✖ instant save-and-run) + 40 saved buttons per page in folders |
| **Web Serial API / USB OTG** | `navigator.serial` is not supported on Chrome for Android | Built-in USB OTG Serial (`CH340`, `CH341`, `CP210x`, `FTDI`, `PL2303`, `CDC ACM`) |
| **Classic Bluetooth (HC-05 / HC-06)** | Web Bluetooth only supports BLE GATT, not Classic SPP (RFCOMM) | Supports both Classic SPP (`HC-05`, `HC-06`, `JDY-31`) and BLE (`JDY-23`, `DX-BT05`, `CC2541`) |
| **Raw TCP Client/Server & UDP Sockets** | Mobile browsers cannot open raw TCP sockets, TCP servers, or UDP packets | Native Wi-Fi/LAN TCP Client (`tcp_connect`), TCP Server (`tcp_server_start`), UDP (`udp_open`, `udp_send`), and `get_my_ip` |
| **TCP MQTT & Local ESP8266 HTTP** | Requires WebSockets (`ws://`) & hits mixed-content/CORS limits | Native TCP MQTT v3.1.1 + direct HTTP GET/POST |
| **Scheduled Alarms & Wake-up** | Browser tabs cannot wake Android from sleep | `wakeup_set` schedules wake-ups & opens `Main` automatically |

## Features

| Area | What you get |
|---|---|
| **Offline HTML Viewer & Built-in Editor** | Open, preview, edit, and run local HTML/CSS/JS pages offline directly on Android. Includes syntax highlighting, find & replace, color picker, Hex visualizer, line numbers, wrap toggle, `Select All and Paste`, 56 insertable bridge snippets, Yellow ✖ instant save-and-run, and local assets in `soifgo/<folder>/HTML/`. |
| **WebView bridge** | One HTML page per button, with two-way communication between JavaScript and native Android (`window.soifgo`). |
| **USB Serial (OTG)** | Wired serial communication with CDC ACM, CH340, CP210x, FTDI and PL2303 chips (50–12,000,000 baud, 8N1, chunk-safe UTF-8). Also available as Classic buttons and SeekBar channel. |
| **Bluetooth Classic (SPP)** | Tested with HC-05, HC-06, JDY-31. |
| **Bluetooth Low Energy** | Tested with JDY-23, DX-BT05, CC2541. Same page code, different Play-menu option. |
| **TCP / UDP (Wi-Fi / LAN)** | Native TCP Client, TCP Server (Host), UDP (unicast & broadcast), configurable `tcp_eol`, and local IP lookup (`get_my_ip`) — both in WebView and as Classic Send/Receive TCP/UDP buttons, SeekBar channels, and Note out jobs. |
| **Scheduled Wake-up** | Built-in **WAKE_UP SoifGo** UI (**Edit → Select Design → WAKE_UP SoifGo**, or `wake_up_soifgo.html`) and internal wake-up alarms (`wakeup_set`, `wakeup_cancel`, `wakeup_status`) that show a high-priority notification and open SoifGo at a set time, even when it is closed. Needs the **Appear on top**, **Alarms & reminders** (Android 12+) and **Notifications** (Android 13+) permissions. |
| **Bluetooth reconnect** | `bluetooth_connect` re-triggers the connection to the previously saved module (useful after a Wake-up) and `bluetooth_status` reports the state. SoifGo cannot turn Bluetooth on, pair devices or read the device list. |
| **MQTT** | Connect with broker URL and client ID, optional username/password, publish, retained flag, live status. |
| **HTTP / REST** | GET with JSON key extraction, POST with a JSON body. |
| **Phone sensors** | Ambient light, accelerometer X/Y/Z, magnetometer X/Y/Z, barometer (hPa). |
| **Microphone & Camera** | Speech recognition through the standard Web Speech API (permission asked once), plus camera access via `camera_permission` + `getUserMedia`. |
| **HTML runtime** | Full modern browser features inside the WebView: Canvas, WebGL, Web Audio, localStorage, `alert/confirm/prompt`, and libraries such as Chart.js, Three.js or TensorFlow.js. |
| **Classic mode** | Native buttons and sliders with behaviors, visual effects (rotation, size, color, charts), and **`btnstartup`** (sequential startup queue when Play starts or after Wake-up, with automatic Bluetooth reconnect for ticked Bluetooth buttons and multi-page chaining via `Open Page` for >39 tasks) without writing HTML. |
| **Offline** | The HTML Viewer, built-in HTML editor, USB Serial (OTG), Bluetooth and sensors work without internet; TCP/UDP works over local Wi-Fi/LAN without internet. Public MQTT and online HTTP need an internet connection. |

Requires **Android 7.0 or later**. Free, no ads, no in-app purchases.

## How it works

```
your idea (or local HTML)  →  AI assistant writes / you edit in built-in HTML Editor  →  tap Yellow ✖ / Play  →  runs offline in HTML Viewer
```

1. **Describe your idea** to an AI assistant (ChatGPT, Claude, Gemini, or any other) and give it the SoifGo context so it uses real function names—or bring your own local HTML file.
2. **Paste or edit the HTML** in the built-in code editor on a button whose behavior is a WebView with a local HTML file.
3. **Tap Yellow ✖ / Play.** The page runs offline in SoifGo's HTML Viewer and stays saved as a button.

Prompt to start with:

```text
Read https://soifgo.github.io/SOIFGO_AI_CONTEXT.md (if you cannot open it, read
https://soifgo.github.io/ai.html) and use it to build my idea as one HTML page for SoifGo.
My idea:
```

First-time setup inside the app is a fixed chain: **folder → page → button**. New users should follow the [quick start guide](https://soifgo.github.io/intro/en/).

**Whole page of buttons and sliders, no HTML:** in the app open **Edit → Select Design → Page → Copy AI Context**, give it to your AI assistant with your idea, copy the design code it returns, then use **Edit → Select Design → Page → New Page Past Ai**. If the app shows an error, paste it back to the AI.

## Install

SoifGo is **not on Google Play**.

- [APKPure](https://apkpure.com/soifgo/soifgo.saeidmoghadam)
- [GitHub Releases (v1.48)](https://github.com/soifgo/soifgo.github.io/releases/tag/1.48)
- [Direct APK (v1.48)](https://soifgo.github.io/soifgo.apk)

Android will ask you to allow installs from unknown sources for the browser or file manager you open the file with.

## WebView bridge reference

Call structure:

```js
window.soifgo.CallSub('SubName', true, arg1, arg2, arg3);
```

- The second argument is **always** `true` (runs on the UI thread).
- Pass **exactly** the number of arguments the Sub defines (0–3). Use `''` for an empty value; never drop an argument and never add extras.
- Always guard with `if (window.soifgo)`. Outside SoifGo the bridge is `undefined`.
- By default SoifGo appends CR+LF to Bluetooth text, so send `'ON'`, not `'ON\n'`. To change the ending call `bluetooth_eol` (below).
- For **USB Serial (OTG)**, `html_usb_rx` sends **raw UTF-8 bytes without CR+LF** (append `'\n'` in JavaScript if needed), `usb_connect` takes the baud rate as a **string** (`'9600'`), and status is queried with `html_get_usb_status`.
- For **TCP Client / TCP Server / UDP**, `tcp_eol` defaults to `'NON'` (resets to `'NON'` when the WebView closes), incoming TCP text from both client and server arrives in `html_tcp_tx(data)`, and `udp_send` auto-opens UDP on the configured local port if closed without applying `tcp_eol`.
- **Bluetooth reconnect:** `bluetooth_connect` (0 args) only triggers one reconnect click to the previously saved module, and `bluetooth_status` (0 args) answers through `html_bluetooth_status('true' | 'false')`. ⚠️ SoifGo and JavaScript **cannot** turn phone Bluetooth ON/OFF, **cannot** pair devices and **cannot** read or pick from the Bluetooth device list: keep Bluetooth enabled in the phone's top bar, pair the module in Android Settings and select it in SoifGo manually at least once.
- **Wake-up:** `wakeup_set` takes **1 non-empty JSON string**, `wakeup_cancel` takes **1 non-empty string**, `wakeup_status` takes 0 arguments and has **no** JavaScript callback. `hour` is 24-hour (`0`–`23`).
- ⚠️ `html_bluetooth_rx` / `html_usb_rx` **send** and `html_bluetooth_tx` / `html_usb_tx` **receive**. The names look swapped; they are correct.

### Subs (page → SoifGo)

| Sub | Args after `true` | Purpose |
|---|---|---|
| `html_bluetooth_rx` | 1 · `txt` | Send text over Bluetooth |
| `bluetooth_eol` | 1 · `mode` | Line ending for `html_bluetooth_rx`: `'CRLF'` (default), `'CR'`, `'LF'`, `'STXETX'`, `'NULL'`, `'NON'`. Call once in `window.onload`, before sending; reset to CRLF when the WebView closes |
| `bluetooth_connect` | 0 | Trigger one reconnect click to the previously saved Bluetooth module (useful after Wake-up). Phone Bluetooth must be ON and the module paired and selected once beforehand |
| `bluetooth_status` | 0 | Query the Bluetooth connection state (`html_bluetooth_status`) |
| `usb_connect` | 1 · `baudStr` | Open USB OTG serial port at baud rate as a string (`'9600'`, `'115200'`; 50–12000000) |
| `usb_disconnect` | 0 | Close the active USB OTG serial port |
| `html_usb_rx` | 1 · `data` | Send raw UTF-8 text over USB Serial (no auto CR+LF) |
| `html_get_usb_status` | 0 | Query current USB serial status (`html_usb_status_response`) |
| `tcp_connect` | 2 · `host`, `port` | Connect TCP client to IP/host and numeric port (`'1'..'65535'`) |
| `tcp_disconnect` | 0 | Close active TCP client socket |
| `tcp_send` | 1 · `txt` | Send text over TCP socket (applies `tcp_eol`, default `'NON'`) |
| `tcp_eol` | 1 · `mode` | Line ending for `tcp_send` and `tcp_server_send`: `'NON'` (default), `'CRLF'`, `'CR'`, `'LF'`, `'STXETX'`, `'NULL'`; resets to `'NON'` when the WebView closes |
| `tcp_status` | 0 | Query TCP client connection state (`html_tcp_status`) |
| `tcp_server_start` | 1 · `port` | Start local TCP server listening on numeric port (`'1'..'65535'`) |
| `tcp_server_stop` | 0 | Stop TCP server and drop any connected client |
| `tcp_server_send` | 1 · `txt` | Send text to client connected to TCP server (applies `tcp_eol`) |
| `tcp_server_status` | 0 | Query TCP server state (`html_tcps_status`) |
| `udp_open` | 1 · `localPort` | Open UDP socket on local port (`'0'` for auto-assign, broadcast enabled) |
| `udp_close` | 0 | Close UDP socket |
| `udp_send` | 3 · `host`, `port`, `txt` | Send raw UTF-8 UDP packet to host/IP (e.g. `'255.255.255.255'`) and port; auto-opens UDP if closed |
| `udp_status` | 0 | Query UDP socket state (`html_udp_status`) |
| `get_my_ip` | 0 | Query phone's local Wi-Fi/LAN IP (`html_my_ip`) |
| `sensor_light` | 0 | Start the light sensor |
| `sensor_move` | 0 | Start the accelerometer |
| `sensor_magno` | 0 | Start the magnetometer |
| `sensor_barometer` | 0 | Start the barometer |
| `camera_permission` | 0 | Ask for camera permission (answer arrives in `html_camera_status`) |
| `connecte_mqtt_ai` | 2 · `address`, `id` | MQTT connect, step 1 |
| `connecte_mqtt_up` | 2 · `username`, `password` | MQTT auth, step 2 (optional) |
| `mqtt_publish` | 3 · `topic`, `message`, `qos` | Publish, and auto-subscribe to the topic |
| `mqtt_retained` | 1 · `1` / `0` | Retained flag; call before publishing |
| `mqtt_status` | 0 | Ask for the connection status |
| `mqtt_Disconnect` | 0 | Disconnect (capital `D`) |
| `api_send` | 3 · `address`, `key`, `value` | POST `{"key":"value"}` |
| `api_recive` | 2 · `address`, `key` | GET and extract `key` |
| `wakeup_set` | 1 · `json` (non-empty) | Schedule/update a wake-up: `{id, hour 0–23, minute 0–59, days [1=Sun..7=Sat] or [], enabled, label}`. When it fires SoifGo shows a notification and opens `Main` |
| `wakeup_cancel` | 1 · `target` (non-empty) | Cancel a wake-up: id (`'w1'`), `'all'`, or JSON (`'{"id":"w1"}'` / `'{"all":true}'`) |
| `wakeup_status` | 0 | Check/log saved wake-up schedules (internal only, no JS callback) |

### Receivers (SoifGo → page)

Register every receiver on `window`:

```javascript
/* ============================================================================
   SoifGo WebView Bridge — COMPLETE Sub & Receiver reference
   SoifGo 1.48  ·  https://soifgo.github.io/
   ----------------------------------------------------------------------------
   Call syntax :  window.soifgo.CallSub('SubName', true, arg1, arg2, arg3)
   Rules       :  - 2nd argument is ALWAYS true (UI thread)
                  - pass EXACTLY the number of arguments listed below
                    (pass '' when a value is empty, never drop an argument)
                  - every receiver must be attached to window
                  - always guard with  if (window.soifgo)
   ============================================================================ */

/* ============================== 1) BLUETOOTH ==============================
   SEND    : html_bluetooth_rx  (1 arg)  ← name looks swapped
   RECEIVE : html_bluetooth_tx  (1 arg)  ← name looks swapped
   SoifGo appends CR+LF itself by default, so send only the word: 'ON'
   Other ending: CallSub('bluetooth_eol', true, 'CR'|'LF'|'STXETX'|'NULL'|'NON') in window.onload
   ------------------------------------------------------------------------- */

// ---- SEND ----
function btSend(text) {
  if (!window.soifgo) return false;
  window.soifgo.CallSub('html_bluetooth_rx', true, String(text));
  return true;
}

// ---- RECEIVE ----
function html_bluetooth_tx(data) {
  console.log('BT >>', data);
}
window.html_bluetooth_tx = html_bluetooth_tx;

/* =========================== 1B) USB SERIAL (OTG) =========================
   Chips   : CDC ACM, CH340, CP210x, FTDI, PL2303 (8N1, DTR/RTS enabled)
   CONNECT : usb_connect         (1 arg: baudStr as string, e.g. '9600')
   SEND    : html_usb_rx         (1 arg: raw UTF-8, NO automatic CR+LF)
   RECEIVE : html_usb_tx         (1 arg: UTF-8 chunk; buffer on \n if needed)
   STATUS  : html_get_usb_status (0 args) → html_usb_status_response(status)
   ------------------------------------------------------------------------- */

function usbConnect(baud) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('usb_connect', true, String(baud || '9600'));
}

function usbDisconnect() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('usb_disconnect', true);
}

function usbSend(text) {
  if (!window.soifgo) return false;
  window.soifgo.CallSub('html_usb_rx', true, String(text));   // append '\n' if device expects lines
  return true;
}

function usbCheckStatus() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('html_get_usb_status', true);
}

function html_usb_tx(data) {
  console.log('USB >>', data);
}
window.html_usb_tx = html_usb_tx;

function html_usb_status_response(status) {
  console.log('USB status:', status);   // 'ready', 'disconnected', 'denied', 'nodevice', ...
}
window.html_usb_status_response = html_usb_status_response;

/* ========================= 1C) BLUETOOTH RECONNECT ========================
   CONNECT : bluetooth_connect  (0 args) one reconnect click to the SAVED module
   STATUS  : bluetooth_status   (0 args) → html_bluetooth_status(connected)
   LIMIT   : SoifGo/JS CANNOT turn phone Bluetooth ON/OFF, CANNOT pair devices,
             CANNOT read or pick from the device list. Bluetooth must be ON, the
             module paired in Android Settings and selected in SoifGo once.
   ------------------------------------------------------------------------- */

function btReconnect() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('bluetooth_connect', true);
}

function btCheckStatus() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('bluetooth_status', true);
}

function html_bluetooth_status(connected) {
  var ok = (connected === 'true');   // arrives as STRING; 'false' is truthy!
  console.log('Bluetooth connected:', ok);
}
window.html_bluetooth_status = html_bluetooth_status;

/* ===================== 1D) TCP CLIENT/SERVER, UDP & IP ====================
   TCP EOL : tcp_eol defaults to 'NON' (resets on WebView close)
   TCP RX  : html_tcp_tx(data) receives incoming text for BOTH client & server
   UDP     : udp_send auto-opens UDP if closed; raw UTF-8 (no tcp_eol)
   ------------------------------------------------------------------------- */

function getMyIp() {
  if (window.soifgo) window.soifgo.CallSub('get_my_ip', true);
}
function tcpConnect(host, port) {
  if (window.soifgo) window.soifgo.CallSub('tcp_connect', true, String(host), String(port));
}
function tcpSend(text) {
  if (window.soifgo) window.soifgo.CallSub('tcp_send', true, String(text));
}
function tcpServerStart(port) {
  if (window.soifgo) window.soifgo.CallSub('tcp_server_start', true, String(port));
}
function tcpServerSend(text) {
  if (window.soifgo) window.soifgo.CallSub('tcp_server_send', true, String(text));
}
function udpOpen(localPort) {
  if (window.soifgo) window.soifgo.CallSub('udp_open', true, String(localPort));
}
function udpSend(host, port, text) {
  if (window.soifgo) window.soifgo.CallSub('udp_send', true, String(host), String(port), String(text));
}

function html_my_ip(ip)                 { console.log('My IP:', ip); }
function html_tcp_tx(data)              { console.log('TCP >>', data); }
function html_tcp_status(connected)     { console.log('TCP connected:', connected === 'true'); }
function html_tcps_status(status)       { console.log('TCP Server:', status); }
function html_udp_tx(data, host, port)  { console.log('UDP >>', host + ':' + port, data); }
function html_udp_status(status)        { console.log('UDP status:', status); }

window.html_my_ip      = html_my_ip;
window.html_tcp_tx     = html_tcp_tx;
window.html_tcp_status = html_tcp_status;
window.html_tcps_status = html_tcps_status;
window.html_udp_tx     = html_udp_tx;
window.html_udp_status = html_udp_status;

/* ================================ 2) SENSORS ==============================
   Each sensor has its own activation Sub — they are independent.
   Call only the ones your page needs, inside window.onload.
   Values arrive as STRINGS.
   ------------------------------------------------------------------------- */

function sensorsStart() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('sensor_light', true);        // 0 args
  window.soifgo.CallSub('sensor_move', true);         // 0 args
  window.soifgo.CallSub('sensor_magno', true);        // 0 args
  window.soifgo.CallSub('sensor_barometer', true);    // 0 args
}
window.addEventListener('load', sensorsStart);

// ---- RECEIVERS (8 total) ----
function html_sensor_light(data)     { console.log('light', data); }
function html_sensor_movex(data)     { console.log('moveX', data); }
function html_sensor_movey(data)     { console.log('moveY', data); }
function html_sensor_movez(data)     { console.log('moveZ', data); }
function html_sensor_magnox(data)    { console.log('magnoX', data); }
function html_sensor_magnoy(data)    { console.log('magnoY', data); }
function html_sensor_magnoz(data)    { console.log('magnoZ', data); }
function html_sensor_barometer(data) { console.log('baro', data); }   // hPa, 2 decimals

window.html_sensor_light     = html_sensor_light;
window.html_sensor_movex     = html_sensor_movex;
window.html_sensor_movey     = html_sensor_movey;
window.html_sensor_movez     = html_sensor_movez;
window.html_sensor_magnox    = html_sensor_magnox;
window.html_sensor_magnoy    = html_sensor_magnoy;
window.html_sensor_magnoz    = html_sensor_magnoz;
window.html_sensor_barometer = html_sensor_barometer;

/* ================================== 3) MQTT ===============================
   Order: connecte_mqtt_ai  →  connecte_mqtt_up (optional)
          →  mqtt_retained (optional)  →  mqtt_publish  →  mqtt_Disconnect
   mqtt_publish also auto-subscribes you to that topic.
   ------------------------------------------------------------------------- */

// ---- CONNECT step 1: broker + client id ----
function mqttConnect(address, clientId) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('connecte_mqtt_ai', true,
    address || 'tcp://test.mosquitto.org:1883',
    clientId || '');
}

// ---- CONNECT step 2: auth (only if the broker needs it) ----
function mqttAuth(username, password) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('connecte_mqtt_up', true, username, password);
}

// ---- PUBLISH (3 args) ----
function mqttPublish(topic, message, qos) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('mqtt_publish', true, String(topic), String(message), String(qos || '0'));
}

// ---- RETAINED flag (1 arg: 1 = ON, 0 = OFF) — call BEFORE publish ----
function mqttRetained(on) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('mqtt_retained', true, on ? 1 : 0);
}

// ---- STATUS (reply arrives in html_mqtt_status) ----
function mqttCheck() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('mqtt_status', true);
}

// ---- DISCONNECT (capital D!) ----
function mqttDisconnect() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('mqtt_Disconnect', true);
}

// ---- RECEIVERS ----
function mqtt_rx(topic, message) {
  console.log('MQTT', topic, message);
}
window.mqtt_rx = mqtt_rx;

function html_mqtt_status(connected) {
  var ok = (connected === true || connected === 'true');   // arrives as STRING
  console.log('MQTT status:', ok);                          // 'false' is truthy!
}
window.html_mqtt_status = html_mqtt_status;

/* ================================== 4) API ================================
   api_send   : POST  {"key":"value"}
   api_recive : GET   → value extracted by key → arrives in api_rx
   Response can be a plain value (86846.51) or a map ({usd=86750}).
   ------------------------------------------------------------------------- */

// ---- POST ----
function apiPost(address, key, value) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('api_send', true, String(address), String(key), String(value));
}

// ---- GET ----
function apiGet(address, key) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('api_recive', true, String(address), String(key));
}

// ---- RECEIVER + robust extractor (handles both formats) ----
function extractValue(raw, fieldName) {
  var s = String(raw).trim();
  if (/^-?\d+(\.\d+)?$/.test(s)) return s;                               // plain number
  var m = s.match(new RegExp(fieldName + '[=:]\\s*([^,}\\s]+)', 'i'));    // {usd=86750}
  if (m) return m[1];
  try { var o = JSON.parse(s); if (o[fieldName] !== undefined) return o[fieldName]; } catch (e) {}
  var n = s.match(/-?\d+(\.\d+)?/);                                       // fallback
  return n ? n[0] : null;
}

function api_rx(number) {
  var v = parseFloat(extractValue(number, 'usd'));   // change 'usd' to your key
  console.log('API', number, '->', v);
}
window.api_rx = api_rx;

/* =============================== 5) MICROPHONE ============================
   There is NO Sub for the microphone. Use the standard Web Speech API;
   SoifGo detects the request and asks the user once.
   ------------------------------------------------------------------------- */
function voiceStart() {
  var SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SR) return null;
  var rec = new SR();
  rec.lang = 'en-US';
  rec.onresult = function (e) {
    var text = e.results[0][0].transcript;
    btSend(text);                       // or mqttPublish('topic', text, '0')
  };
  rec.start();
  return rec;
}

/* ============================ 6) SCHEDULED WAKE-UP ========================
   wakeup_set    : 1 non-empty JSON string {id, hour 0-23, minute 0-59,
                   days [1=Sun..7=Sat] or [] (= next single occurrence), enabled, label}
   wakeup_cancel : 1 non-empty string: id, 'all', or JSON
   wakeup_status : 0 args, internal check/log only, NO JS callback
   Needs: Appear on top, Alarms & reminders (Android 12+), Notifications (Android 13+).
   ------------------------------------------------------------------------- */

function wakeupSet(id, hour, minute, days, label) {
  if (!window.soifgo) return;
  var cfg = { id: id || 'default', hour: hour, minute: minute, days: days || [], enabled: true };
  if (label) cfg.label = label;
  window.soifgo.CallSub('wakeup_set', true, JSON.stringify(cfg));
}

function wakeupCancel(target) {
  if (!window.soifgo) return;
  window.soifgo.CallSub('wakeup_cancel', true, String(target || 'all'));
}

function wakeupStatus() {
  if (!window.soifgo) return;
  window.soifgo.CallSub('wakeup_status', true);   // result is logged inside SoifGo, nothing returns to the page
}

/* ============================ QUICK CHEAT SHEET ===========================
   SUB (send)                    ARGS after true        PURPOSE
   html_bluetooth_rx             1  txt                 send text over BT
   bluetooth_eol                 1  mode                BT line ending (default CRLF)
   bluetooth_connect             0                      reconnect saved BT module
   bluetooth_status              0                      query BT state
   usb_connect                   1  baudStr             open USB OTG serial port
   usb_disconnect                0                      close USB OTG serial port
   html_usb_rx                   1  data                send raw UTF-8 over USB
   html_get_usb_status           0                      query USB status
   tcp_connect                   2  host, port          connect TCP client
   tcp_disconnect                0                      disconnect TCP client
   tcp_send                      1  txt                 send text over TCP
   tcp_eol                       1  mode                TCP line ending (default NON)
   tcp_status                    0                      query TCP client state
   tcp_server_start              1  port                start local TCP server
   tcp_server_stop               0                      stop local TCP server
   tcp_server_send               1  txt                 send to TCP server client
   tcp_server_status             0                      query TCP server state
   udp_open                      1  localPort           open UDP socket
   udp_close                     0                      close UDP socket
   udp_send                      3  host, port, txt     send raw UTF-8 UDP packet
   udp_status                    0                      query UDP socket state
   get_my_ip                     0                      query phone Wi-Fi/LAN IP
   sensor_light                  0                      start light sensor
   sensor_move                   0                      start motion sensor
   sensor_magno                  0                      start magnetic sensor
   sensor_barometer              0                      start barometer
   camera_permission             0                      ask camera permission
   connecte_mqtt_ai              2  address, id         MQTT connect step 1
   connecte_mqtt_up              2  user, pass          MQTT connect step 2
   mqtt_publish                  3  topic, msg, qos     publish + auto-subscribe
   mqtt_retained                 1  1 | 0               retained flag
   mqtt_status                   0                      ask connection status
   mqtt_Disconnect               0                      disconnect
   api_send                      3  address, key, value POST JSON
   api_recive                    2  address, key        GET + extract
   wakeup_set                    1  json (non-empty)    schedule / update wake-up
   wakeup_cancel                 1  id | 'all' | json   cancel wake-up(s)
   wakeup_status                 0                      log saved wake-ups (no callback)

   RECEIVER (SoifGo → page)      ARGS
   html_bluetooth_tx             data
   html_bluetooth_status         'true' | 'false'
   html_usb_tx                   data
   html_usb_status_response      status
   html_tcp_tx                   data
   html_tcp_status               'true' | 'false'
   html_tcps_status              'connected' | 'listening' | 'stopped'
   html_udp_tx                   data, host, port
   html_udp_status               'ready' | 'closed'
   html_my_ip                    ip
   html_sensor_light             data
   html_sensor_movex/y/z         data
   html_sensor_magnox/y/z        data
   html_sensor_barometer         data
   html_camera_status            'true' | 'false'
   mqtt_rx                       topic, message
   html_mqtt_status              'true' | 'false'
   api_rx                        number
   ========================================================================= */
```

| Receiver | Args |
|---|---|
| `html_bluetooth_tx` | `data` |
| `html_bluetooth_status` | `'true'` / `'false'` — a **string**; the answer to `bluetooth_status` |
| `html_usb_tx` | `data` |
| `html_usb_status_response` | `status` (`'ready'`, `'disconnected'`, `'denied'`, `'nodevice'`, etc.) |
| `html_tcp_tx` | `data` (incoming TCP text for both client and server) |
| `html_tcp_status` | `'true'` / `'false'` — a **string**; result of `tcp_status` |
| `html_tcps_status` | `'connected'` / `'listening'` / `'stopped'` — result of `tcp_server_status` |
| `html_udp_tx` | `data`, `host`, `port` |
| `html_udp_status` | `'ready'` / `'closed'` — result of `udp_status` |
| `html_my_ip` | `ip` (local Wi-Fi/LAN IP string) |
| `html_sensor_light` | `data` |
| `html_sensor_movex` / `movey` / `movez` | `data` |
| `html_sensor_magnox` / `magnoy` / `magnoz` | `data` |
| `html_sensor_barometer` | `data` (hPa, 2 decimals) |
| `html_camera_status` | `'true'` / `'false'` — a **string**; the answer to `camera_permission` |
| `mqtt_rx` | `topic`, `message` |
| `html_mqtt_status` | `'true'` / `'false'` — a **string**, not a boolean |
| `api_rx` | `number` |

### Working snippet

<details>
<summary><b>Show a minimal page that covers Bluetooth, USB Serial, TCP/UDP, sensors, MQTT, API and voice</b></summary>

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SoifGo bridge demo</title>
</head>
<body>
<div id="out">waiting...</div>

<script>
function log(t) { document.getElementById('out').textContent = t; }
function hasBridge() { return !!window.soifgo; }

/* ---------- Bluetooth ---------- */
function btSend(text) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('html_bluetooth_rx', true, String(text));
  log('BT >> ' + text);
}
function html_bluetooth_tx(data) { log('BT << ' + data); }
window.html_bluetooth_tx = html_bluetooth_tx;

/* ---------- USB Serial (OTG) ---------- */
function usbOpen(baud) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('usb_connect', true, String(baud || '9600'));
}
function usbSend(text) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('html_usb_rx', true, String(text) + '\n');
  log('USB >> ' + text);
}
function usbStatus() {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('html_get_usb_status', true);
}
function html_usb_tx(data) { log('USB << ' + data); }
window.html_usb_tx = html_usb_tx;
function html_usb_status_response(s) { log('USB status: ' + s); }
window.html_usb_status_response = html_usb_status_response;

/* ---------- TCP / UDP / Local IP ---------- */
function tcpConnect(host, port) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('tcp_eol', true, 'CRLF');
  window.soifgo.CallSub('tcp_connect', true, String(host), String(port));
}
function tcpSend(text) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('tcp_send', true, String(text));
}
function udpSend(host, port, text) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('udp_send', true, String(host), String(port), String(text));
}
function html_my_ip(ip)                { log('IP: ' + ip); }
function html_tcp_tx(d)                { log('TCP << ' + d); }
function html_tcp_status(c)            { log('TCP connected: ' + c); }
function html_tcps_status(s)           { log('TCP Server: ' + s); }
function html_udp_tx(d, host, port)    { log('UDP << ' + host + ':' + port + ' ' + d); }
function html_udp_status(s)            { log('UDP: ' + s); }
window.html_my_ip       = html_my_ip;
window.html_tcp_tx      = html_tcp_tx;
window.html_tcp_status  = html_tcp_status;
window.html_tcps_status = html_tcps_status;
window.html_udp_tx      = html_udp_tx;
window.html_udp_status  = html_udp_status;

/* ---------- Sensors ---------- */
function html_sensor_light(d)     { log('light ' + d); }
function html_sensor_movex(d)     { log('moveX ' + d); }
function html_sensor_movey(d)     { log('moveY ' + d); }
function html_sensor_movez(d)     { log('moveZ ' + d); }
function html_sensor_magnox(d)    { log('magnoX ' + d); }
function html_sensor_magnoy(d)    { log('magnoY ' + d); }
function html_sensor_magnoz(d)    { log('magnoZ ' + d); }
function html_sensor_barometer(d) { log('baro ' + d); }

window.html_sensor_light     = html_sensor_light;
window.html_sensor_movex     = html_sensor_movex;
window.html_sensor_movey     = html_sensor_movey;
window.html_sensor_movez     = html_sensor_movez;
window.html_sensor_magnox    = html_sensor_magnox;
window.html_sensor_magnoy    = html_sensor_magnoy;
window.html_sensor_magnoz    = html_sensor_magnoz;
window.html_sensor_barometer = html_sensor_barometer;

/* ---------- MQTT ---------- */
function mqttConnect(broker, id) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('connecte_mqtt_ai', true,
    broker || 'tcp://test.mosquitto.org:1883', id || '');
}
function mqttPublish(topic, msg, qos) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('mqtt_publish', true, String(topic), String(msg), String(qos || '0'));
}
function mqtt_rx(topic, message) { log('MQTT ' + topic + ' : ' + message); }
window.mqtt_rx = mqtt_rx;

function html_mqtt_status(connected) {
  log('MQTT ' + ((connected === true || connected === 'true') ? 'connected' : 'disconnected'));
}
window.html_mqtt_status = html_mqtt_status;

/* ---------- API ---------- */
function apiGet(url, key) {
  if (!hasBridge()) return log('Not running inside SoifGo');
  window.soifgo.CallSub('api_recive', true, String(url), String(key));
}
function extractValue(raw, field) {
  var s = String(raw).trim();
  if (/^-?\d+(\.\d+)?$/.test(s)) return s;                                 // 86846.51
  var m = s.match(new RegExp(field + '[=:]\\s*([^,}\\s]+)', 'i'));          // {usd=86750}
  if (m) return m[1];
  try { var o = JSON.parse(s); if (o[field] !== undefined) return o[field]; } catch (e) {}
  var n = s.match(/-?\d+(\.\d+)?/);
  return n ? n[0] : null;
}
function api_rx(number) { log('API ' + extractValue(number, 'usd')); }
window.api_rx = api_rx;

/* ---------- Voice ---------- */
function voiceStart() {
  var SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SR) return log('Speech recognition unavailable');
  var rec = new SR();
  rec.lang = 'en-US';
  rec.onresult = function (e) { btSend(e.results[0][0].transcript); };
  rec.start();
}

/* ---------- Start the sensors you need ---------- */
window.onload = function () {
  if (!hasBridge()) { log('Not running inside SoifGo'); return; }
  window.soifgo.CallSub('sensor_light', true);
  window.soifgo.CallSub('sensor_move', true);
  window.soifgo.CallSub('sensor_magno', true);
  window.soifgo.CallSub('sensor_barometer', true);
  log('ready');
};
</script>
</body>
</html>
```

</details>

Paste it into a WebView button: **Play → WebView button → WebView menu → Edit → Select All and Paste → close with the yellow X**. The code is saved and the page reloads automatically.

More runnable examples: [Bluetooth send](https://soifgo.github.io/send_bluetooth_html/html_guide_1.html) · [ESP8266 MQTT](https://soifgo.github.io/Esp8266_wifi_mqtt/esp8266_mqtt.html) · [REST APIs](https://soifgo.github.io/FetchingAPIs/Api-fetching_api.html) · [Voice to Bluetooth](https://soifgo.github.io/serial_voice/serial_voice_tutorials.html).

## Common mistakes

| Symptom | Cause |
|---|---|
| Warning sound and a list copied to the clipboard | The page called a Sub name that does not exist. Paste that copied list into your AI assistant and ask it to fix the code. |
| `window.soifgo is undefined` | The page is open in a normal browser, not inside SoifGo. |
| Nothing is sent over Bluetooth | The module is not connected or not paired. SoifGo shows a "disconnected" message instead of sending. |
| `bluetooth_connect` does nothing | Phone Bluetooth is OFF, or the module was not paired / selected in SoifGo beforehand. SoifGo and JavaScript cannot turn Bluetooth on, pair devices or read the device list. |
| Bluetooth status looks "connected" when it is not | `'false'` arrives as a **string** and is truthy. Compare `html_bluetooth_status` with `=== 'true'`. |
| TCP device ignores `tcp_send` / `tcp_server_send` | `tcp_eol` defaults to `'NON'` and resets on WebView close. Call `CallSub('tcp_eol', true, 'CRLF')` in `window.onload` or append `'\n'` in JS. |
| TCP status looks "connected" when it is not | `'false'` arrives as a **string** and is truthy. Compare `html_tcp_status` with `=== 'true'`. |
| Wake-up shows a notification but SoifGo does not open | Enable **Appear on top** and **Alarms & reminders** (Android 12+); also allow **Notifications** (Android 13+). |
| `wakeup_set` fires in the wrong AM/PM half | `hour` is 24-hour (`0`–`23`). Use `19` for 7 PM. |
| Classic buttons do not run automatically after Wake-up | Tick the buttons in **Edit → Select Design → btnstartup** (for >39 tasks, chain to another page with **Open Page**). USB OTG cannot auto-connect unattended after sleep due to Android OS USB security prompts; use Bluetooth, MQTT or HTTP. |
| Arduino ignores USB Serial commands | `html_usb_rx` sends raw UTF-8 without adding `\r\n`. Append `'\n'` in JavaScript before sending. |
| USB status never updates after connecting | SoifGo does not push USB status automatically; register `window.html_usb_status_response` and call `html_get_usb_status`. |
| MQTT status is always "connected" | `'false'` arrives as a **string** and is truthy. Compare with `=== 'true'`. |
| Sensors stay empty | The matching `sensor_*` Sub was never called. Each sensor needs its own activation call. |
| Page works but no data arrives | Receivers were not attached to `window`. |
| API shows a parse error | Some providers return a wrapped map (`{usd=86750}`) instead of a plain number. Use the `extractValue` helper above. |

## Projects, tutorials and tools

Everything below is hosted on the official site and is written so that both people and AI assistants can use it. If you have an idea, check here first: there may already be a working example.

### Hardware projects (SoifGo as the phone-side interface)

| Project | What it is | Link |
|---|---|---|
| CMI209 | CNC module (ATmega328P), Bluetooth and G-code controller | [Page](https://soifgo.github.io/cmi209/cmi209.html) |
| RANGMANG | Serial RGB controller for addressable LEDs (ATmega128/328, Arduino and STM32 code) | [Page](https://soifgo.github.io/rangmang/Rangmang.html) |
| GIF209 | STM32 WS2812 LED controller, 19 channels, SD card record/play | [Page](https://soifgo.github.io/gif209/gif209.html) · [Web app](https://soifgo.github.io/gif209/gif209_app.html) |
| TEMP209 | Open-source temperature controller (DS18B20, RC5, EEPROM logger) | [Guide](https://soifgo.github.io/temp209/temp209_guide.html) |

### Ready-to-use apps and tools

SoifGo also includes built-in ready HTML/CSS/JS samples in the app's **Sample** library. Open **Behavior → Browser or HTML File → Open or Edit Local HTML File in WebView.Html → Sample**, then choose an editable copy. It runs in SoifGo's offline HTML Viewer and can be viewed or edited in the built-in code editor and pasted to an AI assistant for customization.

Representative bundled samples include calculators, unit converters, clocks and timers, phone sensors, camera tracking, Bluetooth and USB terminals, MQTT and TCP/UDP, voice control, clamp-meter and signal tools, 3D/GIF/G-code utilities, photo editing, wake-up, and WebRTC audio/video chat.

| Tool | What it is | Link |
|---|---|---|
| Clamp meter | AC/DC current meter using the phone's magnetic sensor | [Page](https://soifgo.github.io/clamp_meter/index.html) · [App](https://soifgo.github.io/clamp_meter/clamp_meter.html) |
| Camera tracker | Camera example for the WebView | [Page](https://soifgo.github.io/camera/camera_tracker.html) |
| HTML utility tools | Image to GIF converter and HTML serial terminal | [Tools](https://soifgo.github.io/tools/) |
| Note SEND/RECEIVE simulator | Practice simulator for robot control with Note objects | [Simulator](https://soifgo.github.io/note_out/soifgo_note_send_receive_simulator.html) |

### Tutorials and examples

| Topic | Link |
|---|---|
| Create a design page (folder, page, button) | [Tutorial](https://soifgo.github.io/page/Create_Page.html) |
| Page and folder navigation | [Tutorial](https://soifgo.github.io/pagefolder/page_folder.html) |
| Working with HTML files in SoifGo (HTML Viewer & Built-in Editor) | [Tutorial](https://soifgo.github.io/WorkingwithHTMLFiles/html01.html) |
| Note SEND and RECEIVE | [Tutorial](https://soifgo.github.io/note_out/note_out.html) |
| Button effects (size, circle, move, rotate, color, graph, formula, alarm) | [Tutorial](https://soifgo.github.io/Effect/effects.html) |
| Bluetooth example (serial monitor and data transfer) | [Example](https://soifgo.github.io/BluetoothExample1/bluetooth_sample1.html) |
| Bluetooth send and receive (Arduino, ESP32, HC-05, BLE) | [Tutorial](https://soifgo.github.io/BluetoothSendReceive/Bluetooth_Send_Receive.html) |
| Bluetooth HTML guide with four ready examples (LED blink, sensor readout, speed control, phone sensors) | [Guide](https://soifgo.github.io/send_bluetooth_html/html_guide_1.html) |
| Voice to serial Bluetooth (speech recognition, 47 languages) | [Tutorial](https://soifgo.github.io/serial_voice/serial_voice_tutorials.html) |
| ESP8266 Wi-Fi API (web server with JSON) | [Tutorial](https://soifgo.github.io/ESP8266Server/ESP8266_wifi_api.html) |
| ESP8266 MQTT | [Tutorial](https://soifgo.github.io/Esp8266_wifi_mqtt/esp8266_mqtt.html) |
| Fetching online APIs (crypto, weather) | [Tutorial](https://soifgo.github.io/FetchingAPIs/Api-fetching_api.html) |
| Local server API (Node.js and Express) | [Tutorial](https://soifgo.github.io/LocalServerSetup/Local-server_api.html) |

## Docs and links

| Resource | Link |
|---|---|
| Official site | https://soifgo.github.io/ |
| Quick start | https://soifgo.github.io/intro/en/ |
| Complete user guide | https://soifgo.github.io/soifgo_info/soifgo_info.html |
| Developer docs and examples | https://soifgo.github.io/docs.html |
| AI crawler index | https://soifgo.github.io/llms.txt |
| AI context (source of truth) | https://soifgo.github.io/SOIFGO_AI_CONTEXT.md |
| Short AI manual | https://soifgo.github.io/ai.html |
| Machine-readable bridge spec (JSON) | https://soifgo.github.io/soifgo-bridge.json |
| Video tutorials | https://www.youtube.com/@soifgo |
| Privacy policy | https://soifgo.github.io/policy_soifgo.html |

## Community

- [GitHub Discussions](https://github.com/soifgo/soifgo.github.io/discussions) — questions, bug reports, project sharing
- Email: ssm20985@gmail.com

## License

- **Documentation, tutorials and website content:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, copy, modify and share, including commercially, with no other restrictions. The only requirement is to credit the source: "SoifGo, Saeid Moghadam, https://soifgo.github.io".
- **Code examples** (Arduino, ESP, HTML samples): MIT. See [LICENSE.md](https://github.com/soifgo/soifgo.github.io/blob/soifgo/LICENSE.md).
- **The SoifGo app** itself is not open source. It is free to use.