# Getting started
<!-- agent-hint
covers: from a running hivemind-core to a spoken command in the browser
source: src/index.html, src/index.js:onConnect, src/index.js:startMic
generated: no
verify: node --test tests/index_ui.test.mjs
see: configuration.md
-->

Do these steps to speak one command to your assistant from a browser on your own computer.

## Before you start

- [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) runs, and you can use its
  command line.
- Something on the server turns audio into text. One of these is enough:
  - an OpenVoiceOS assistant with
    [ovos-dinkum-listener](https://github.com/OpenVoiceOS/ovos-dinkum-listener)
  - the [hivemind-audio-binary-protocol](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol)
    plugin in hivemind-core
- Your computer has Node.js, a microphone and internet access. The page loads its libraries from
  public servers.

## 1. Create the client

On the server:

```bash
hivemind-core add-client --name webspeech --allow recognizer_loop:b64_audio
```

The command prints a node ID, an access key and a password. Keep the last two for step 3. A
client may send nothing that you did not allow, so do not leave out `--allow`.

For a client that exists, use its node ID:

```bash
hivemind-core allow-msg recognizer_loop:b64_audio NODE_ID
```

## 2. Open the page

```bash
git clone https://github.com/JarbasHiveMind/hivemind-webspeech
cd hivemind-webspeech
npm run serve
```

```text
serving src on http://localhost:8000
```

Open that address. When port 8000 is in use, serve the `src` folder with another program, for
example `python3 -m http.server 8080 --directory src`.

Do not open `src/index.html` as a file. Browsers do not load its scripts that way.

## 3. Connect

| Field | Value |
| :--- | :--- |
| **IP** | The address of the server, for example `127.0.0.1` |
| **Port** | The port of the server, usually `5678` |
| **Access Key** | From step 1 |
| **Password** | From step 1 |

Select **CONNECT** and allow the microphone. The status line shows `Connected to HiveMind.` and
then `Listening.`

A server on another machine needs TLS. [Configuration](configuration.md#https-and-tls) tells you
why.

## 4. Speak

Say a short command, such as "what time is it". The page has no wake word by default, so it sends
everything that it hears. Two entries appear on the page:

- the audio that it sent, with a play button
- the answer, as `HiveMind says: ...`

Keep each command below about 1.5 seconds
([issue 36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36)). Select **Stop VAD**
to stop the microphone. VAD means voice activity detection.

No answer? See [Troubleshooting](troubleshooting.md).

---
[Home](index.md) · [Configuration →](configuration.md)
