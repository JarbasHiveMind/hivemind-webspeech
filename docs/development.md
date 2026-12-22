# Development
<!-- agent-hint
covers: build, tests, the end-to-end test and the pinned library versions
source: package.json, build.sh, tests/, scripts/verify_pins.mjs, .github/workflows/
generated: no
verify: node --test tests/pin_parity.test.mjs tests/cdn_pins.test.mjs
see: index.md
-->

The page runs from `src/` without a build. Use this page when you change it.

## Map

| Path | Content |
| :--- | :--- |
| `src/index.html` | The page and its library versions |
| `src/index.js` | Connection, microphone and settings form |
| `src/audio.js` | Audio encoding, binary frame, wake-word gate |
| `src/config.js` | Settings and their defaults |
| `tests/` | Tests for Node.js |
| `scripts/verify_pins.mjs` | Compares the library files with their hashes |

## Tests

```bash
npm install
npm test
```

The first run downloads the HiveMind-js file that the page uses, checks its hash and stores it in
`tests/vendor/`. Set `HIVEMIND_JS_PATH` to use a local copy with the same hash.

The end-to-end test connects the client to a real hivemind-core on a local port and checks that
one text message arrives. It needs Python and is skipped when the interpreter is absent:

```bash
uv venv
uv pip install --prerelease=allow "hivescope>=0.5.2a1"
E2E_PYTHON=.venv/bin/python npm test
```

The test gives the server 20 seconds to start. On a slow machine it fails with
`hub did not print HUB_URL in time`.

No test sends audio from a real browser.

## Library versions

Each script tag names an exact version or commit and has a `sha384` hash, so the browser refuses a
changed file. To use another version, change the address and the hash in `src/index.html`. For
HiveMind-js, change the commit in `.github/workflows/e2e.yml` too. Then run:

```bash
npm run verify:pins
```

```text
5/5 pinned assets match their sha384
```

This check needs the network, so `npm test` does not run it.

## Build

```bash
npm run build
DIR=dist npm run serve
```

`build.sh` deletes `dist/`, bundles each script of `src/` with esbuild and copies the HTML file.
Any static web server can serve `dist/` or `src/`. The libraries still come from their public
servers.

---
[← Troubleshooting](troubleshooting.md) · [Home](index.md)
