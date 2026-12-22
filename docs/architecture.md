# How it works
<!-- agent-hint
covers: the path of one sentence, the audio format, and the protocol features that the page uses
source: src/index.js, src/audio.js, src/index.html
generated: no
verify: node --test tests/b64_payload_is_pcm.test.mjs tests/binary_transport.test.mjs
see: troubleshooting.md
-->

The page is static: one HTML file and a few scripts. This page follows one sentence from the
microphone to the answer.

```mermaid
sequenceDiagram
    participant U as You
    participant P as Page
    participant S as hivemind-core
    participant A as Assistant
    P->>S: handshake
    S-->>P: connected
    Note over P: microphone starts
    U->>P: speech
    Note over P: speech detection, wake word (optional)
    P->>S: one sentence of audio, encrypted
    S->>A: recognizer_loop:b64_audio
    A->>S: answer as text
    S->>P: answer, encrypted
    P->>U: HiveMind says ...
```

## The steps

1. **Connect.** [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js) opens the WebSocket
   and runs the handshake. The microphone starts only after that.
2. **Detect speech.** [vad-web](https://github.com/ricky0123/vad) runs the Silero model in the
   browser and finds the start and the end of each sentence. Audio without speech never leaves the
   browser.
3. **Check the wake word.** Only with the `precise-onnx-js` setting.
4. **Encode.** The page sends the whole sentence as signed 16-bit little-endian PCM, 16 kHz, one
   channel, without a WAV header. The play button on the page uses a separate WAV copy.
5. **Send.** With `base64`, the audio goes in one bus message:

   ```json
   {"type": "recognizer_loop:b64_audio", "data": {"audio": "..."}}
   ```

   The message does not state the audio format. The receiver uses its default, which is the
   format of step 4. With `binary`, the metadata has `sample_rate` 16000 and `sample_width` 2.
6. **Answer.** The assistant replies with a speech message, and the page shows its text.

## Protocol features

| Feature | Support |
| :--- | :--- |
| Protocol version | 3 only. The page refuses an older server |
| Handshake | Noise `XXpsk2` with the password or a PSK. `KKpsk0` when you enter a server key |
| Encryption | ChaCha20-Poly1305 or AES-256-GCM. The page prefers the first |
| Binary messages | Sends microphone audio. Does not receive any |
| Large messages | No. A message above 65518 bytes ends the connection ([issue 36](https://github.com/JarbasHiveMind/hivemind-webspeech/issues/36)) |

The Python client also sends large messages in parts, receives binary audio and handles every
message type. This page does not.

## Libraries

| Library | Use | Loaded from |
| :--- | :--- | :--- |
| HiveMind-js | Connection and encryption | jsDelivr, a fixed commit |
| onnxruntime-web | Runs the speech models | jsDelivr |
| vad-web | Microphone and speech detection | jsDelivr |
| @noble/ciphers, @noble/hashes | Two functions that browsers lack | esm.sh |
| Bulma | Styles | cdnjs |
| precise-onnx-js | Wake word, only when you select it | jsDelivr, a fixed commit |

---
[← Configuration](configuration.md) · [Home](index.md) · [Troubleshooting →](troubleshooting.md)
