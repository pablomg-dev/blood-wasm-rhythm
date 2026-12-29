# Blood Rhythm — Tap Tempo & Metronome (WASM)

Interactive Tap Tempo, metronome, and rhythm counter with all state and logic written in **Blood `0.0.26`** and compiled to standalone WebAssembly (`wasm32-unknown-unknown`, `cdylib`).

- **Live demo (GitHub Pages):** https://pablomg-dev.github.io/blood-wasm-rhythm/
- **Module size:** `18,827` bytes raw (`6,715` bytes gzipped with `gzip -9 -n`)
- **Host imports:** `0` (state stored inside Blood via `std.hot` opaque `u64` handles)
- **Frontend:** single dark HTML file (`dist/index.html`), zero frameworks or external dependencies

## Features

- Tap Tempo with rolling 8-interval average BPM (`30–300` BPM) and auto-reset after pauses `> 3000 ms`
- Start / Stop metronome driven by Blood's `rhythm_interval_ms`
- Configurable time signature (`2/4`, `3/4`, `4/4`, `5/4`, `6/8`, `7/8`)
- Keyboard shortcuts: `Space`/`T` (Tap), `P`/`Enter` (Start/Stop), `↑`/`↓` (±1 BPM, hold `Shift` for ±5), `R` (Reset)
- Optional synthesized click audio via Web Audio API

## Build & Test

Requires Blood `0.0.26` and `wasm-ld` (`lld`).

```sh
blood check
blood test
blood build rhythm.root --target wasm32-unknown-unknown --emit cdylib --opt z -o dist/app.wasm
```

Serve `dist/` over HTTP (with MIME `application/wasm` for `.wasm` files).
