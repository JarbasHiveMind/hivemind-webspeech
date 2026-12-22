# Configuration
<!-- agent-hint
covers: the credential form, the three settings, TLS, and what the server needs
source: src/config.js, src/index.html, src/index.js
generated: no
verify: node --test tests/config.test.mjs
see: architecture.md
-->

Everything is set on the page. The browser saves the settings, but not the credentials.

## The settings

Open **Settings**, change a value and select **SAVE SETTINGS**.

| Setting | Values | Default |
| :--- | :--- | :--- |
| **Wake word** | `off`, `precise-onnx-js` | `off` |
| **Wake-word model URL** | Address of a Precise `.onnx` model | A `hey_mycroft` model |
| **Audio transport** | `base64`, `binary` | `base64` |
| **Text to speech** | `server-text`, `phoonnx-js` | `server-text` |
| **phoonnx voice id** | A voice of [phoonnx.js](https://github.com/TigreGotico/phoonnx.js) | `phoonnx_en-US_miro_unicode` |

The browser keeps them in `localStorage` as `hivemind-webspeech.settings`.

### Wake word

- `off`: the page sends each sentence that it hears.
- `precise-onnx-js`: the page sends nothing until it hears the wake word. It then shows
  `Wake word detected`, sends the next sentence, and waits for the wake word again. Pause between
  the wake word and the command.

The detection runs in the browser with
[precise-onnx-js](https://github.com/TigreGotico/precise-onnx-js). For another wake word, enter
the address of its model. That server must permit requests from other sites (CORS).

### Audio transport

| Value | What the page sends | What the server needs |
| :--- | :--- | :--- |
| `base64` | A `recognizer_loop:b64_audio` message | Permission for that type, and one of the two listeners from [Getting started](getting-started.md#before-you-start) |
| `binary` | A binary message of type `STT_AUDIO_HANDLE` | A binary plugin, such as [hivemind-audio-binary-protocol](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol) |

The audio is the same. `binary` is about 25 % smaller, so its limit is about 2 seconds.
hivemind-core has no binary plugin by default. It then logs this line and drops the audio, and
the page shows no error:

```text
Ignoring received binary STT input: 46080 bytes
```

### Text to speech

`server-text` shows the answer as text. `phoonnx-js` is for speech in the browser, but its library
does not load ([issue 38](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/38)). The
page still shows the text.

## The form

**IP**, **Port**, **Access Key** and **Password** are necessary. The section **Protocol v3
(Noise)** has two optional fields:

| Field | Use |
| :--- | :--- |
| **Provisioned PSK** | A key of 64 hex characters that replaces the password. `hivemind-core derive-psk` prints it |
| **Server key pin** | The public key of the server, 64 hex characters. The page then refuses a server with another key |

[Handshake and keys](https://github.com/JarbasHiveMind/HiveMind-js/blob/dev/docs/handshake.md)
in HiveMind-js explains both.

## HTTPS and TLS

Browsers have two rules:

- They give the microphone only to a page on `https://` or on `localhost`.
- They do not let an `https://` page open a plain `ws://` connection to another machine.

| The page is on | The server is at | Result |
| :--- | :--- | :--- |
| `http://localhost` | `ws://` on the same machine | Works |
| `http://localhost` | `ws://` on another machine | Works, and the page is only on your computer |
| `https://` | `wss://` with a valid certificate | Works |
| `https://` | `ws://` on another machine | The browser blocks the connection |
| `http://` on another machine | Any | No microphone |

For `wss://`, write the scheme in the **IP** field, for example `wss://assistant.example.org`. The
page uses `ws://` when the field has no scheme.

## The server side

The server decides which speech recognition and which skills run. The page cannot choose them.
The server also keeps the public key of the page from its first connection. When you use another
browser or clear the site data, create a new client or run
`hivemind-core reset-noise-pin NODE_ID`.

---
[← Getting started](getting-started.md) · [Home](index.md) · [How it works →](architecture.md)
