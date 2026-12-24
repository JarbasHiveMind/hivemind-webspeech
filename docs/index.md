# hivemind-webspeech documentation
<!-- agent-hint
covers: the reading order of the documentation and the shortest working setup
source: docs/
generated: no
verify: for f in getting-started configuration architecture troubleshooting development; do test -f docs/$f.md || exit 1; done
see: getting-started.md
-->

hivemind-webspeech turns a browser tab into a microphone for your HiveMind assistant.

![The page while it listens: the credential form is filled in and the status line shows Listening](img/page.png)

## Quickstart

The server is a prerelease of hivemind-core with an assistant that accepts audio. See
[Getting started](getting-started.md#before-you-start).

```bash
hivemind-core add-client --name webspeech --allow recognizer_loop:b64_audio   # on the server
npm run serve                                                                 # in a clone of this repository
```

Open `http://localhost:8000`, fill in the form, select **CONNECT** and say one short word.

## Pages

| Page | What it covers |
| :--- | :--- |
| [Getting started](getting-started.md) | Create the client, open the page, speak |
| [Configuration](configuration.md) | The form, the settings, HTTPS and the server side |
| [How it works](architecture.md) | From the microphone to the answer, step by step |
| [Troubleshooting](troubleshooting.md) | Common messages of the page and their fixes |
| [Development](development.md) | Build, tests and pinned library versions |

## Which client to use

| Client | Runs on the device | Runs on the server |
| :--- | :--- | :--- |
| [HiveMind-cli](https://github.com/JarbasHiveMind/HiveMind-cli) | Text only | Skills |
| **hivemind-webspeech** | Microphone, speech detection, optional wake word | Speech recognition, skills |
| [hivemind-mic-satellite](https://github.com/JarbasHiveMind/hivemind-mic-satellite) | Microphone, speech detection | Wake word, speech recognition, skills, speech synthesis |
| [HiveMind-voice-relay](https://github.com/JarbasHiveMind/HiveMind-voice-relay) | Microphone, speech detection, wake word | Speech recognition, skills, speech synthesis |
| [HiveMind-voice-sat](https://github.com/JarbasHiveMind/HiveMind-voice-sat) | All speech processing | Skills |
