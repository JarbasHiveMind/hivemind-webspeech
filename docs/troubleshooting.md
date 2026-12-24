# Troubleshooting
<!-- agent-hint
covers: the common status messages of the page, their causes and their fixes
source: src/index.js:setStatus, src/index.js:handleUtterance, src/index.js:startMic
generated: no
verify: for t in 'HiveMind connection lost.' 'Microphone failed: ' 'Failed to send audio: '; do grep -q "$t" src/index.js || exit 1; done
see: development.md
-->

This page lists the common messages of the web page, their causes and their fixes. Read the status
line under the **Start VAD** button first. The browser console (F12) has more detail.

## The page does not connect

### `... credentials rejected by server (close code 1008): invalid api key`

The access key is wrong, or the client was deleted on the server.

### `... credentials rejected by server (close code 1008): password below strength policy`

The server refuses the stored password of this client. Create a client, and let `add-client` make
the password.

### `... Noise handshake authentication failure (wrong PSK/password or tampered negotiation)`

The password or the PSK is wrong.

### `... server Noise static key mismatch — possible man-in-the-middle`

The key of the server differs from the **Server key pin** field. Check the value. It is in
lowercase.

### `... failed to initialize Noise handshake: ...` or `... handshake failed: ...`

One cause is that the browser cannot run the encryption. This occurs when the browser has no
X25519 in Web Crypto, or when the page is on `http://` on another machine. Use another browser, or
serve the page on `localhost` or `https://`. The first message also appears when the
**Server key pin** field is not valid hex and the server holds the key of the page.

### `... credentials rejected by server (close code 1008): handshake failure: ...`

The access key is correct, but the handshake failed on the server. This occurs when the
**Server key pin** field is filled in, the server has a stored key for this client, and one value
does not match. Check the pin, the password and the PSK. If they are correct, the stored key
differs from the key of the page. See [The key of the page](configuration.md#the-key-of-the-page).

### `... credentials rejected by server (close code 1008): too many failed handshakes`

The server refuses this client for a time after repeated failures. By default, the limit is 5
failures for one access key, or 20 for one IP address, in 60 seconds. Correct the credentials,
wait, and connect again.

### `... connection refused before handshake completed`

When a text follows the close code, it is the reason that the server gave, for example
`client database unavailable`. Without a text, the usual causes are these: the browser did not
reach the server, the **Password** field is empty and there is no PSK, or the server does not offer
protocol version 3.

Check the address, the port, the password and the version of hivemind-core. Then compare your setup
with [HTTPS and TLS](configuration.md#https-and-tls).

### `Connection failed: ...`

The page stopped before it opened the connection. `psk must be exactly 32 bytes` and
`invalid hex string` refer to the **Provisioned PSK** field. Other texts come from the browser when
it refuses the address.

### The connection closes directly after `Connected to HiveMind.`

One cause is that the server has another key for this client. See
[The key of the page](configuration.md#the-key-of-the-page). The server log then has
`contradicts the pinned key`. Create a new client, or run
`hivemind-core reset-noise-pin NODE_ID`.

The status line shows `HiveMind connection lost.`. It can also show `Listening.`, because the
microphone can start after the connection closes. The next sentence then shows
`Failed to send audio: Not connected: handshake not complete`.

### The status line stays on `Not connected.`

You opened the page as a file, or the browser could not load HiveMind-js or the `@noble` libraries.
Serve the page over HTTP, and look for failed requests in the console.

## The connection drops when you speak

One cause of `HiveMind connection lost.` after a sentence is audio that is too long: above about 1.4
seconds with `base64`, or 2 seconds with `binary`
([issue 36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36)). The audio includes
about 0.9 seconds that the page adds around your words. The play button on the page plays the audio
that it sent. The server log then has `rejecting invalid Noise transport message`. Select
**CONNECT** again and speak for a shorter time.

## The page does not hear you

### `Microphone failed: ...`

The text after the colon has the cause. Allow the microphone for this site, or connect one, and
select **Start VAD** to try again. The page also shows this message when the speech model did not
load.

### `Listening.` and nothing happens when you speak

The console shows `Speech start` and `Speech end` for each sentence. When it does not, check the
input device and its volume in the settings of your computer.

With a wake word, the page shows nothing before it hears the wake word. It also shows nothing when
the wake-word library or model does not load. To test, set **Wake word** to `off`.

### One sentence arrives in two parts

A pause ends the sentence. Play the entries on the page to hear what it sent.

## The page sends audio and no answer comes

The page shows only spoken answers. It does not show a refusal of the server. Read the server log.

1. `policy denied 'recognizer_loop:b64_audio'` means that the client may not send audio. Run
   `hivemind-core allow-msg recognizer_loop:b64_audio NODE_ID`.
2. `policy denied 'recognizer_loop:utterance'` or `policy denied binary payload` occurs with the
   `binary` transport. Run `hivemind-core allow-msg recognizer_loop:utterance NODE_ID`.
3. `Ignoring received binary STT input` means that the server has no binary plugin. Add the plugin,
   or set **Audio transport** to `base64`.
4. When the log shows none of these, check the assistant. It must run, have something that turns
   audio into text, understand the words and have a skill that answers.

---
[← How it works](architecture.md) · [Home](index.md) · [Development →](development.md)
