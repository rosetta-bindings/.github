<h1 align="center">Rosetta&nbsp;Bindings</h1>

<p align="center">
  <em>One C++26 reflection engine — bindings for every language, generated, not hand-written.</em>
</p>

<p align="center">
  <a href="https://github.com/rosetta-bindings/rosetta"><img src="https://img.shields.io/badge/core-Rosetta-6a3d9a.svg" alt="Rosetta"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-26%20(P2996)-blue.svg?logo=cplusplus" alt="C++26">
  <img src="https://img.shields.io/badge/bindings-Python%20%7C%20Node%20%7C%20WASM%20%7C%20…-green.svg" alt="Bindings">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT">
</p>

---

This organization hosts **[Rosetta](https://github.com/rosetta-bindings/rosetta)** — a C++26 reflection-based, multi-language binding generator — together with the libraries that use it to expose existing C++ codebases to other languages **without modifying a single line of their source**.

The idea is always the same: point Rosetta at unmodified C++ headers via a small [`manifest.json`](https://github.com/rosetta-bindings/rosetta/blob/main/docs/MANIFEST.md), run one tool, and get a ready-to-build binding project per target language (Python, Node, WebAssembly, TypeScript, REST, Qt, Julia, …). C++26 reflection (P2996) does the discovery; the consumer libraries in this org are concrete applications of that engine to real-world codebases.

## Repositories

### Core

| Repository | Description |
|---|---|
| **[rosetta](https://github.com/rosetta-bindings/rosetta)** | The reflection engine and code generator. Discovers public fields, methods, constructors, enums, inheritance and free functions from unmodified headers, then emits self-contained binding projects across **24 generator backends** (pybind11 / nanobind, N-API, Emscripten/embind, Qt, QML, REST, OpenAPI, Julia, TypeScript, C#, Java, JSON, Markdown, HTML, ParaView, …). Opt-in annotations (`doc`, `range`, `readonly`, `combobox`) enrich the output — inline or out-of-line — without intruding on your code. |

### Libraries built on Rosetta

| Repository | Wraps | Description |
|---|---|---|
| **[pmp-rosetta](https://github.com/rosetta-bindings/pmp-rosetta)** | [PMP Library](https://github.com/pmp-library/pmp-library) | Multi-language bindings for the Polygon Mesh Processing library. From a single `manifest.json`, generates ready-to-build bindings for `SurfaceMesh` and the remeshing, smoothing, subdivision, decimation and curvature algorithms — without touching PMP's source. |

> More consumer libraries follow the same pattern: add the target codebase as an external dependency, describe what to expose in a `manifest.json`, and let Rosetta generate the bindings.

## Target compiler doesn't support reflection yet?

Generate the **expanded** bindings once on a host with a C++26 / P2996 compiler — e.g. the [Bloomberg `clang-p2996`](https://github.com/bloomberg/clang-p2996) fork — then ship and build the generated sources anywhere with a stock toolchain (plain Clang / GCC / MSVC, or a stock emsdk for WebAssembly). No reflection is required on the target. See the *expanded* backends in the [Rosetta README](https://github.com/rosetta-bindings/rosetta).

## License

Rosetta is released under the MIT license. Individual consumer libraries carry the license of their respective wrapped projects where applicable — see each repository for details.

## Author
[xaliphostes](https://github.com/xaliphostes)