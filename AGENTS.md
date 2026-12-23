# hivemind-webspeech

A static web page that sends microphone speech to hivemind-core over an encrypted connection.

## Map

See the table in [docs/development.md](docs/development.md#map). The documentation index is
[docs/index.md](docs/index.md).

## Commands

- Install the test dependencies: `npm install`
- Run the tests: `npm test`
- Check the library hashes (needs the network): `npm run verify:pins`
- Serve the page: `npm run serve`

## Rules

- Each external script tag in `src/index.html` names an exact version or commit and has a `sha384`
  hash. `tests/cdn_pins.test.mjs` checks this.
- The HiveMind-js commit in `.github/workflows/e2e.yml` equals the commit in `src/index.html`.
  `tests/pin_parity.test.mjs` checks this.
- The `base64` transport sends PCM without a WAV header. `tests/b64_payload_is_pcm.test.mjs` checks
  this.
