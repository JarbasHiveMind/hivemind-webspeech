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
| `src/constants.js` | Fallback values of the binary payload types |
| `tests/` | Tests for Node.js |
| `scripts/verify_pins.mjs` | Compares the library files with their hashes |
| `.github/workflows/` | The tests, and a weekly check of the hashes |

## Tests

```bash
npm install
npm test
```

Some tests load the HiveMind-js file that the page uses. They look for it in this order:

1. the file that `HIVEMIND_JS_PATH` names
2. the `hivemind-js` package in `node_modules`
3. a `HiveMind-js` checkout next to this repository
4. `tests/vendor/`

When there is none, they download the file and store it in `tests/vendor/`. The file must have the
hash that the page has. A file with another hash from one of the first three places fails the tests.

The end-to-end test connects HiveMind-js to a real hivemind-core on a local port and checks that
one text message arrives. It does not load the page. It needs a Python with `hivescope`, which
`E2E_PYTHON` names. The default is `~/.venvs/hivemind-e2e/bin/python`. The test is skipped when
that file does not exist. To run it:

```bash
uv venv
uv pip install --prerelease=allow "hivescope>=0.5.2a1"
E2E_PYTHON=.venv/bin/python npm test
```

The test gives the server 20 seconds to start. A slow machine can exceed that limit.

No test sends audio from a real browser.

## Library versions

Each external script tag of `src/index.html` names an exact version or commit and has a `sha384`
hash. The browser refuses a changed file. `src/index.js` does the same for the two precise-onnx-js
scripts. The Bulma stylesheet and the two `@noble` modules have a fixed version but no hash. The
phoonnx.js import has neither.

To use another version, change the address and the hash in the file that names it. For
HiveMind-js, change the commit in `.github/workflows/e2e.yml` too. Then run:

```bash
npm run verify:pins
```

The script downloads the five scripts that have a hash and prints one line for each. It exits with
code 1 when a hash differs. It needs the network, so `npm test` does not run it.

## Build

```bash
npm run build
DIR=dist npm run serve
```

`build.sh` deletes `dist/`, bundles each script of `src/` with esbuild and copies the HTML file.
`npx` downloads esbuild when it is not installed.
Any static web server can serve `dist/` or `src/`. The libraries still come from their public
servers.

---
[← Troubleshooting](troubleshooting.md) · [Home](index.md)
