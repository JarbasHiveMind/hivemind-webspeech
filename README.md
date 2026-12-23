# hivemind-webspeech
<!-- agent-hint
covers: what the page does, its limits, one quickstart, links to all documentation
source: src/index.html, src/index.js, package.json
generated: no
verify: node --test tests/index_ui.test.mjs tests/pin_parity.test.mjs
see: docs/index.md
-->

Talk to your [HiveMind](https://github.com/JarbasHiveMind/HiveMind-core) assistant from a web
page. The page listens to the microphone, finds each sentence and sends it to the server over
an encrypted connection. The server does the speech recognition, runs the skills and sends the
answer, and the page shows it as text.

> [!WARNING]
> With the default settings, a sentence with more than about 1.4 seconds of audio disconnects the
> page ([issue 36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36)). About 0.9
> seconds of that is padding that the page adds, so only about half a second of speech fits. Use
> the page for tests.

![The page while it listens: the credential form is filled in and the status line shows Listening](docs/img/page.png)

## Quickstart

You need a running [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) with an
assistant that accepts audio. [Getting started](docs/getting-started.md) lists the requirements.
Install a prerelease of the server. The stable release 4.0.0 does not have protocol version 3,
which the page requires:

```bash
uv venv
. .venv/bin/activate
uv pip install --prerelease=allow hivemind-core
```

On the server, create a client that may send audio:

```bash
hivemind-core add-client --name webspeech --allow recognizer_loop:b64_audio
```

On your computer, serve the page:

```bash
git clone https://github.com/JarbasHiveMind/hivemind-webspeech
cd hivemind-webspeech
npm run serve
```

Open `http://localhost:8000`, fill in the address, the port, the access key and the password,
and select **CONNECT**. The status line shows `Listening.` Say one short word, such as "help".
The answer appears as `HiveMind says: ...`.

Serve the page yourself. The page at `jarbashivemind.github.io/hivemind-webspeech` is a build
that asks for a crypto key. hivemind-core issues no crypto key, and that build cannot connect
([issue 37](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/37)).

## Documentation

| Page | When to read it |
| :--- | :--- |
| [Getting started](docs/getting-started.md) | You connect the page for the first time |
| [Configuration](docs/configuration.md) | You want a wake word, another transport, or access from another machine |
| [How it works](docs/architecture.md) | You want to know what leaves the browser, and in which form |
| [Troubleshooting](docs/troubleshooting.md) | The page does not connect, hear you or answer |
| [Development](docs/development.md) | You build the page, run its tests or change a library version |
| [HiveMind community docs: WebSpeech Browser Satellite](https://jarbashivemind.github.io/HiveMind-community-docs/satellites/webspeech/) | You want to see this client as part of a HiveMind network |

## Related projects

- [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js): the client library of this page
- [HiveMind-webchat](https://github.com/JarbasHiveMind/HiveMind-webchat): a text chat page
- [hivemind-mic-satellite](https://github.com/JarbasHiveMind/hivemind-mic-satellite): a Python
  client with the same role

## License

Apache-2.0
