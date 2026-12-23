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

- A prerelease of [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) runs, and you
  can use its command line.
- An assistant is behind the server. Without one, a command gets no answer. By default,
  hivemind-core connects to an OpenVoiceOS message bus at `127.0.0.1:8181`.
- Something on the server turns audio into text. One of these is enough:
  - an OpenVoiceOS assistant with
    [ovos-dinkum-listener](https://github.com/OpenVoiceOS/ovos-dinkum-listener)
  - the [hivemind-audio-binary-protocol](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol)
    plugin in hivemind-core
- Your computer has Node.js, a microphone and internet access. The page loads its libraries from
  public servers.
- Your browser supports X25519 in Web Crypto.

To install the server, use a prerelease. The stable release 4.0.0 does not have protocol version 3,
which the page requires.

```bash
uv venv
. .venv/bin/activate
uv pip install --prerelease=allow hivemind-core
```

With `pip`, use `pip install --pre -U hivemind-core`.

To use the audio plugin, install it in the same environment:

```bash
uv pip install --prerelease=allow hivemind-audio-binary-protocol
```

Install speech-to-text, text-to-speech, VAD and wake-word plugins in the same environment too. The
plugin's [README](https://github.com/JarbasHiveMind/hivemind-audio-binary-protocol#readme) names
them and gives their settings. hivemind-core loads the engines when it starts. It can stop with an
error when one is missing.

Then set the `binary_protocol` key in `~/.config/hivemind-core/server.json`. hivemind-core writes
this key with the module `null` at its first start, so replace that entry and do not add a second
one. Restart hivemind-core.

```json
{"binary_protocol": {"module": "hivemind-audio-binary-protocol-plugin"}}
```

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

If the server does not run, start it with `hivemind-core listen`.

## 2. Open the page

```bash
git clone https://github.com/JarbasHiveMind/hivemind-webspeech
cd hivemind-webspeech
npm run serve
```

```text
serving src on http://localhost:8000
```

Open that address. This program listens on all network interfaces. Run it only on a network that
you trust.

When port 8000 is in use, serve the `src` folder with another program, for example
`python3 -m http.server 8080 --bind 127.0.0.1 --directory src`. The browser keeps the settings and
a key for each page address. After the first connection, use the same address.

Do not open `src/index.html` as a file. The browser does not load the script of the page that way.

## 3. Connect

| Field | Value |
| :--- | :--- |
| **IP** | The address of the server, for example `127.0.0.1` |
| **Port** | The port of the server, usually `5678` |
| **Access Key** | From step 1 |
| **Password** | From step 1 |

Select **CONNECT** and allow the microphone. The status line shows `Connected to HiveMind.` and
then `Listening.`

A page on `http://localhost` can also connect to a server on another machine.
[HTTPS and TLS](configuration.md#https-and-tls) lists the cases that need TLS.

## 4. Speak

Say one short word, such as "help". The page has no wake word by default, so it sends everything
that it hears. Two entries appear on the page:

- the audio that it sent, with a play button
- the answer, as `HiveMind says: ...`

With the default `base64` transport, one sentence can have about 1.4 seconds of audio
([issue 36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36)). That includes about
0.9 seconds that the page adds around your words, most of it the silence after the last word. So
speak for about half a second. Select **Stop VAD** to pause. The status line shows
`Microphone paused.` VAD means voice activity detection.

No answer? See [Troubleshooting](troubleshooting.md).

---
[Home](index.md) · [Configuration →](configuration.md)
