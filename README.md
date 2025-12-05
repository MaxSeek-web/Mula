# Mula# Mula — прототип голосовых звонков (WebRTC + Signaling)

Этот документ содержит минимальный рабочий прототип голосовых звонков для мессенджера **Mula**: сервер сигнализации на Node.js (WebSocket) и простую веб-страницу-клиент, которая позволяет двум пользователям звонить друг другу (audio-only) через WebRTC.

> Важно: это **MVP-прототип**. Для продакшена нужно добавить аутентификацию, STUN/TURN, обработку сбоев, UI/UX, шифрование сигналов и масштабирование.

---

## Что делает проект

* Сервер поддерживает WebSocket-сигнализацию между подключёнными клиентами.
* Клиент запрашивает доступ к микрофону, создает RTCPeerConnection и использует сигналы (offer/answer/ice) через WebSocket.
* Поддерживается вызов один-на-один: пользователь «A» нажимает "Call", создаёт оффер и отправляет его пользователю «B».
* Простая адресация по `peerId` (создайте ID вручную в поле).

---

## Файлы в проекте

1. `server.js` — Node.js (Express + ws) для статических файлов и WebSocket сигналов.
2. `public/index.html` — веб-клиент (HTML + JS) с UI кнопками и логикой WebRTC.

---

## Как запустить (локально)

1. Установите Node.js (v16+).
2. Создайте папку проекта, поместите `server.js` и папку `public` с `index.html`.
3. В терминале:

```bash
npm init -y
npm install express ws
node server.js
```

4. Откройте два окна браузера на `http://localhost:3000` (или один на другом устройстве в локальной сети). Введите разные `peerId` (например `alice` и `bob`).
5. Нажмите **Call** у одного — другой увидит входящий оффер и сможет принять.

> Примечание: для работы getUserMedia и WebRTC в некоторых браузерах требуется HTTPS. На `localhost` большинство браузеров разрешают (Chrome/Firefox). Для удаленного хостинга используйте SSL и TURN-сервер (см. раздел "Дальше").

---

## `server.js`

```javascript
// server.js
const express = require('express');
const http = require('http');
const WebSocket = require('ws');
const path = require('path');

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

app.use(express.static(path.join(__dirname, 'public')));

// Простая карта peerId -> ws
const peers = new Map();

wss.on('connection', (ws) => {
  ws.on('message', (msg) => {
    let data;
    try { data = JSON.parse(msg); } catch (e) { return; }

    const { type, from, to, payload } = data;

    if (type === 'register') {
      // Регистрация peerId
      peers.set(from, ws);
      ws.peerId = from;
      console.log(`Registered: ${from}`);
      return;
    }

    // Ретранслируем сообщение целевому peerId
    if (to && peers.has(to)) {
      const target = peers.get(to);
      if (target && target.readyState === WebSocket.OPEN) {
        target.send(JSON.stringify({ type, from, payload }));
      }
    }
  });

  ws.on('close', () => {
    if (ws.peerId) {
      peers.delete(ws.peerId);
      console.log(`Disconnected: ${ws.peerId}`);
    }
  });
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => console.log(`Server listening on http://localhost:${PORT}`));
```

---

## `public/index.html`

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Mula Call Prototype</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    input, button { margin: 6px 0; }
    #log { white-space: pre-wrap; background:#f4f4f4; padding:10px; height:200px; overflow:auto }
  </style>
</head>
<body>
  <h2>Mula — прототип голосовых звонков</h2>
  <div>
    <label>Ваш peerId: <input id="peerId" placeholder="alice" /></label><br/>
    <label>Порт peerId для вызова: <input id="targetId" placeholder="bob" /></label><br/>
    <button id="registerBtn">Register</button>
    <button id="callBtn">Call</button>
    <button id="hangupBtn">Hangup</button>
  </div>

  <h3>Локальный микрофон</h3>
  <audio id="localAudio" autoplay muted></audio>
  <h3>Удалённый аудио</h3>
  <audio id="remoteAudio" autoplay></audio>

  <h3>Лог</h3>
  <div id="log"></div>

  <script>
    const logEl = document.getElementById('log');
    const peerIdInput = document.getElementById('peerId');
    const targetIdInput = document.getElementById('targetId');
    const registerBtn = document.getElementById('registerBtn');
    const callBtn = document.getElementById('callBtn');
    const hangupBtn = document.getElementById('hangupBtn');
    const localAudio = document.getElementById('localAudio');
    const remoteAudio = document.getElementById('remoteAudio');

    let ws;
    let pc;
    let localStream;
    let currentTarget = null;

    const cfg = {
      iceServers: [
        { urls: 'stun:stun.l.google.com:19302' } // минимальный STUN
      ]
    };

    function log(...args) { logEl.textContent += args.join(' ') + '\n'; logEl.scrollTop = logEl.scrollHeight; }

    async function ensureMedia() {
      if (!localStream) {
        try {
          localStream = await navigator.mediaDevices.getUserMedia({ audio: true });
          localAudio.srcObject = localStream;
          log('Local media acquired');
        } catch (e) {
          log('getUserMedia error', e);
          throw e;
        }
      }
    }

    function connectWS() {
      if (ws && ws.readyState === WebSocket.OPEN) return;
      ws = new WebSocket((location.protocol === 'https:' ? 'wss://' : 'ws://') + location.host);

      ws.addEventListener('open', () => log('WS open'));
      ws.addEventListener('message', async (evt) => {
        const msg = JSON.parse(evt.data);
        const { type, from, payload } = msg;
        log('WS recv', type, 'from', from);

        if (type === 'offer') {
          // Входящий вызов
          await ensureMedia();
          currentTarget = from;
          await createPeerConnection();
          await pc.setRemoteDescription(new RTCSessionDescription(payload));
          const answer = await pc.createAnswer();
          await pc.setLocalDescription(answer);
          sendSignal('answer', from, pc.localDescription);
          log('Sent answer');
        } else if (type === 'answer') {
          await pc.setRemoteDescription(new RTCSessionDescription(payload));
          log('Set remote answer');
        } else if (type === 'ice') {
          if (pc) {
            try { await pc.addIceCandidate(payload); log('Added ICE candidate'); } catch (e) { console.warn(e); }
          }
        }
      });

      ws.addEventListener('close', () => log('WS closed'));
      ws.addEventListener('error', (e) => log('WS error', e));
    }

    function sendSignal(type, to, payload) {
      if (!ws || ws.readyState !== WebSocket.OPEN) return log('WS not open');
      ws.send(JSON.stringify({ type, from: peerIdInput.value, to, payload }));
    }

    async function createPeerConnection() {
      pc = new RTCPeerConnection(cfg);

      // локальные треки
      if (localStream) {
        for (const t of localStream.getTracks()) pc.addTrack(t, localStream);
      }

      pc.addEventListener('track', (ev) => {
        // один поток
        log('Remote track received');
        remoteAudio.srcObject = ev.streams[0];
      });

      pc.addEventListener('icecandidate', (ev) => {
        if (ev.candidate) {
          sendSignal('ice', currentTarget, ev.candidate);
        }
      });

      pc.addEventListener('connectionstatechange', () => {
        log('PC state', pc.connectionState);
        if (pc.connectionState === 'disconnected' || pc.connectionState === 'failed' || pc.connectionState === 'closed') {
          closeCall();
        }
      });
    }

    registerBtn.addEventListener('click', () => {
      const id = peerIdInput.value && peerIdInput.value.trim();
      if (!id) return alert('Введите ваш peerId');
      connectWS();
      ws.addEventListener('open', () => {
        ws.send(JSON.stringify({ type: 'register', from: id }));
        log('Registered as', id);
      });
    });

    callBtn.addEventListener('click', async () => {
      const target = targetIdInput.value && targetIdInput.value.trim();
      if (!target) return alert('Введите target peerId');
      currentTarget = target;
      await ensureMedia();
      await createPeerConnection();

      const offer = await pc.createOffer();
      await pc.setLocalDescription(offer);

      sendSignal('offer', target, pc.localDescription);
      log('Sent offer to', target);
    });

    hangupBtn.addEventListener('click', () => { closeCall(); });

    function closeCall() {
      if (pc) {
        try { pc.close(); } catch (e) { }
        pc = null;
      }
      currentTarget = null;
      remoteAudio.srcObject = null;
      log('Call closed');
    }
  </script>
</body>
</html>
```

---

## Дальше — что добавить для реального мессенджера

1. **TURN сервер** (coturn) — необходим, чтобы обеспечить связность при NAT/Firewall.
2. **Аутентификация + авторизация** — регистрация по номеру, токены. Сервер должен проверять `register` и запрещать подмену `from`.
3. **Сигнализация через авторизованные каналы** — например, через REST + JWT или защищённые WebSocket.
4. **UI**: экран входящего вызова, кнопки mute/unmute, переключение устройств, индикаторы уровня микрофона.
5. **Запись / логирование** вызовов (в соответствии с законами о приватности).
6. **Шифрование сигналов** и медиапотока (SRTP используется автоматически RTCPeerConnection + DTLS): для E2EE медиапотока нужна отдельная архитектура (e.g., insertable streams).

---

Если хочешь — могу:

* Сделать версию для React (single-file React component) и сервер под неё.
* Подключить пример TURN (coturn) и показать конфигурацию.
* Превратить это в прототип для мобильного (React Native / Flutter) с использованием WebRTC (react-native-webrtc).

Скажи, какой вариант предпочитаешь, и я расширю прототип прямо в этом документе.
