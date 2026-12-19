# JANUS-AOT GitHub Action

Lift and harden any binary across 33 CPU architectures into a verified zero-import or WASI WebAssembly module directly in GitHub Actions.

## Quick Start (3 Lines)

```yaml
- uses: NellInc/janus-aot-action@v1.5.0
  with:
    input: unix_v7_pdp11_aout
    output: dist/pdp11.wasm
    backend: direct-wasm
    harden: "true"
    verify: "true"
```

## Inputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `input` | *(required)* | Path to guest binary (ELF, PE, Mach-O, a.out, HEX, SREC, ROM) or built-in key |
| `output` | `out.wasm` | Output `.wasm` path |
| `mode` | `auto` | `auto`, `sandbox`, `posix`, `vfb`, `vfb_audio`, `sdl_vfb`, `glide`, or `dx_webgl2` |
| `target` | `zero-import` | `zero-import`, `wasi`, or `wasip2` |
| `backend` | `auto` | `auto`, `clang`, or `direct-wasm` (zero-toolchain pure Python) |
| `harden` | `true` | Enable universal `--harden` containment guards (`-11..-15`) |
| `wasm-size-opt` | `false` | Enable `-Oz` convergence (Binaryen `-tnh` banned) |
| `wasm-simd128` | `false` | Enable WebAssembly SIMD128 (`-msimd128`) |
| `emit-sourcemap` | `false` | Emit SourceMap v3 (`.wasm.map`) |
| `emit-html` | `""` | Optional standalone single-file HTML5 player path |
| `verify` | `true` | Instantiate and verify live in Node.js (and Wasmtime for WASI) |
| `version` | `v1.5.0` | `NellInc/janus-aot` release tag |

## Outputs

- `wasm-path`: Resolved path to the emitted `.wasm` binary
- `wasm-sha256`: SHA-256 hex digest of the emitted `.wasm` binary
- `wasm-bytes`: Raw byte size of the emitted `.wasm` binary
- `backend-used`: Emitter backend used (`clang` or `direct-wasm`)

## License

Apache-2.0. See [NellInc/janus-aot](https://github.com/NellInc/janus-aot) and [janusrecomp.org](https://janusrecomp.org).
