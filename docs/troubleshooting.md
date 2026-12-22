# Troubleshooting
<!-- agent-hint
covers: each status message of the page, its cause and its fix
source: src/index.js:setStatus, src/index.js:handleUtterance, src/index.js:startMic
generated: no
verify: for t in 'HiveMind connection lost.' 'Microphone failed: ' 'Failed to send audio: '; do grep -q "$t" src/index.js || exit 1; done
see: development.md
-->

Read the status line under the **Start VAD** button first. The browser console (F12) has more
detail.

## The page does not connect

### `... credentials rejected by server (close code 1008): invalid api key`

The access key is wrong, or the client was deleted on the server.

### `... Noise handshake authentication failure (wrong PSK/password or tampered negotiation)`

The password or the PSK is wrong.

### `... connection refused before handshake completed`

The browser did not reach the server, or blocked the connection. Check the address and the port.
Then compare your setup with [HTTPS and TLS](configuration.md#https-and-tls).

### `HiveMind connection lost.` directly after `Connected to HiveMind.`

The server has another key for this client, because you used it in another browser or cleared the
site data. The server log has `contradicts the pinned key`. Create a new client, or run
`hivemind-core reset-noise-pin NODE_ID`.

### The status line stays on `Not connected.`

You opened the page as a file, or the browser could not load a script. Serve the page over HTTP,
and look for failed requests in the console.

## The connection drops when you speak

`HiveMind connection lost.` after a sentence means that the audio was too long: above about 1.5
seconds with `base64`, or 2 seconds with `binary`
([issue 36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36)). The server log has
`rejecting invalid Noise transport message`. Select **CONNECT** again and speak shorter commands.

## The page does not hear you

### `Microphone failed: ...`

The text after the colon has the cause. Allow the microphone for this site, or connect one, and
select **Start VAD** to try again. The page also shows this message when the speech model did not
load.

### `Listening.` and nothing happens when you speak

The console shows `Speech start` and `Speech end` for each sentence. When it does not, check the
input device and its volume in the settings of your computer. With a wake word, the page shows
nothing before it hears the wake word.

### One sentence arrives in two parts

A pause ends the sentence. Play the entries on the page to hear what it sent.

## The page sends audio and no answer comes

1. Read the server log. `policy denied 'recognizer_loop:b64_audio'` means that the client may not
   send audio. Run `hivemind-core allow-msg recognizer_loop:b64_audio NODE_ID`.
2. `Ignoring received binary STT input` means that the server has no binary plugin. Set **Audio
   transport** to `base64`.
3. When the log shows neither, the assistant received the audio. Check in its log that it has a
   listener, that it understood the words and that a skill answered.

---
[← How it works](architecture.md) · [Home](index.md) · [Development →](development.md)
