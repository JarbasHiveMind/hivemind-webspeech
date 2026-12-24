# Configuration
<!-- agent-hint
covers: the credential form, the three settings, TLS, and what the server needs
source: src/config.js, src/index.html, src/index.js
generated: no
verify: node --test tests/config.test.mjs
see: architecture.md
-->

This page describes the form, the settings, TLS and the server side. You set everything on the web
page. The browser saves the settings. The web page does not save the credentials.

## The settings

Open **Settings**, change a value and select **SAVE SETTINGS**.

| Setting | Values | Default |
| :--- | :--- | :--- |
| **Wake word** | `off`, `precise-onnx-js` | `off` |
| **Wake-word model URL** | Address of a Precise `.onnx` model | A `hey_mycroft` model |
| **Audio transport** | `base64`, `binary` | `base64` |
| **Text to speech** | `server-text`, `phoonnx-js` | `server-text` |
| **phoonnx voice id** | The id of a voice in [phoonnx.js](https://github.com/TigreGotico/phoonnx.js), for example `pipertts_en-US_miro` | `phoonnx_en-US_miro_unicode`, which phoonnx.js does not have |

The browser keeps them in `localStorage` as `hivemind-webspeech.settings`. An empty text field
takes its default.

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
| `binary` | A binary message of type `STT_AUDIO_HANDLE` | A binary plugin, such as [hivemind-audio-binary-protocol](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol), and permission for `recognizer_loop:utterance` |

The audio is the same. `binary` is about 25 % smaller, so its limit is about 2 seconds of audio
instead of about 1.4. Both limits include about 0.9 seconds that the page adds around your words.

The plugin turns binary audio into a `recognizer_loop:utterance` message. hivemind-core checks that
message against the permissions of the client. Grant it:

```bash
hivemind-core allow-msg recognizer_loop:utterance NODE_ID
```

hivemind-core has no binary plugin by default. It then drops the audio, and the page shows no
error. The server log has `Ignoring received binary STT input`.
[Getting started](getting-started.md#before-you-start) shows how to add the plugin.

### Text to speech

`server-text` shows the answer as text. `phoonnx-js` is for speech in the browser, but its library
does not load ([issue 38](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/38)). The
page still shows the text.

## The form

**IP**, **Port**, **Access Key** and **Password** are necessary. A PSK replaces the password. The
section **Protocol v3 (Noise)** has two optional fields:

| Field | Use |
| :--- | :--- |
| **Provisioned PSK** | A key of 64 hex characters that replaces the password. `hivemind-core derive-psk --password PASSWORD --node-id SERVER_NODE_ID` prints it |
| **Server key pin** | The Noise public key of the server, 64 lowercase hex characters. The page then refuses a server with another key |

`SERVER_NODE_ID` is the RSA public key of the server, not the number that `add-client` prints. It
is the PEM text in the `public_key` field of `~/.config/hivemind/hivemind-core/_identity.json` on
the server. When that file does not exist, the server uses `~/.config/hivemind/_identity.json`.
Pass the text with real line breaks, not with the `\n` sequences that the file shows.

The [API reference](https://github.com/JarbasHiveMind/HiveMind-js/blob/dev/readme.md#api-reference)
of HiveMind-js describes both options.

## HTTPS and TLS

Browsers have two rules:

- They give the microphone only to a page on `https://` or on `localhost`.
- They do not let an `https://` page open a plain `ws://` connection to another machine.

| The page is on | The server is at | Result |
| :--- | :--- | :--- |
| `http://localhost` | `ws://` on the same machine | Works |
| `http://localhost` | `ws://` on another machine | Works |
| `https://` | `wss://` with a valid certificate | Works |
| `https://` | `ws://` on another machine | The browser blocks the connection |
| `http://` on another machine | Any | No microphone and no Web Crypto, so no connection |

For `wss://`, write the scheme in the **IP** field, for example `wss://assistant.example.org`. The
page uses `ws://` when the field has no scheme.

## The server side

The server decides which speech recognition and which skills run. The page cannot choose them.

### The key of the page

At the first connection, HiveMind-js makes a private key and saves it in `localStorage`. The server
keeps the matching public key and refuses another key for that client. The browser has one key for
each combination of the page server (address and port), **IP**, **Port** and **Access Key**. You
get another key when you do one of these:

- use another browser, or clear the site data
- serve the page on another address or port
- write another value in **IP** or **Port**, for example `localhost` for `127.0.0.1`

Then create a new client, or run `hivemind-core reset-noise-pin NODE_ID`.

---
[← Getting started](getting-started.md) · [Home](index.md) · [How it works →](architecture.md)
