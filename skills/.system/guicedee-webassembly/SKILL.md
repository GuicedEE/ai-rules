---
name: guicedee-webassembly
description: Build or debug Guiced WebAssembly with TeaVM Wasm GC in browsers or WASI on Wasmtime. Use for host imports, Guice probes, browser bundles and transport verification.
---

# Guiced WebAssembly

## Choose the host

Identify the entry point, host imports and required operations. Inspect [GuicedEE/WebAssembly](https://github.com/GuicedEE/WebAssembly) and [examples](https://github.com/GuicedEE/Examples/tree/master/WebAssembly) at compatible revisions. Record the commit and tool versions. Keep the pinned Maven inputs when reproducing a probe. Use Linux x86-64, JDK 25 and Python 3.12+ for the reference workflow. Run commands from the WebAssembly repository root.

## Browser

1. Use Node 24 and the browser lockfile. Build the Java entry point with `./browser/build.sh`. Run `cd browser && npm ci && npx --no-install playwright install chromium firefox && npm test` in a subshell.
2. Stage the contents of `browser/fixture/` with both `fixture.wasm` and `fixture.wasm-runtime.js` from the same `browser/target/bundle/` build. Serve over HTTP with `application/wasm`. Check loader, host.js and serial.js responses for missing assets or HTML fallbacks.
3. Verify `window.probe.exports.twice(13)` returns 26 in the fixture. For an application, exercise a real UI action through the export and back. Check generated routes and assets after compileApp. Keep credentials and server services behind a JVM API.

## WASI command

Run `ulimit -s 32768`, then `python3 scripts/run_probe.py guice-minimal` and `python3 scripts/run_probe.py guice`. Inspect `target/evidence/guice/result.json` and replay the command on the target host:

```sh
wasmtime run -W exceptions=y -W timeout=30s target/c/guice/guice.wasm
```

Require a successful exit and `WASI_GUICE_OK constructor provider singleton scope interceptor`. Register additional interceptor selections before compiling. Check SDK and Wasmtime versions and host imports on failure. Grant only required host capabilities.

Report browser and WASI results separately. For HTTP, WebSockets or device support, require a real request and validated response across the intended transport. Label fixture-only results and unexecuted probes explicitly.
