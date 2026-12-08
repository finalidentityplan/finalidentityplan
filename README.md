# Final Identity Plan · 最终身份计划

**English** | [简体中文](README.zh.md)

> A post-quantum public-key identity project. Current version: **v1**.

The v1 construction: root secret `K` (35 bytes) → 44 BIP39 words → four-slot derivation → four SLH-DSA-256s keys (SHA-2 / SHAKE / BLAKE2b / Skein) → a 256-byte public key set as the public identity. Signing is a four-way AND: any single failure rejects the whole thing, so security only assumes that at least one of the four hashes remains unbroken.

> The four-hash layout, the 44-word mnemonic and the 256-byte key set are **choices of v1, not the definition of the project**. Later versions may change parameters, hashes or mnemonic length; what should stay is the idea of "multi-hash hedging plus a master secret you can back up offline".

- Website: **[finalidentityplan.org](https://finalidentityplan.org)**
- Live demo: **[demo.finalidentityplan.org](https://demo.finalidentityplan.org)**
  The v1 C core and the Rust layout engine run as two WebAssembly modules inside the browser; no data leaves the machine.

## v1 repositories

| layer | repository | content |
|---|---|---|
| spec | [v1-core-spec](/v1-core-spec) | core protocol, API manual, normative test vector |
| spec | [v1-shell-cert-spec](/v1-shell-cert-spec) | certificate encoding: Crockford Base32, Data Matrix fragments |
| spec | [v1-shell-icons-spec](/v1-shell-icons-spec) | public-key hash icon mapping, 256 SVG assets |
| implementation | [v1-core-reference-implementation](/v1-core-reference-implementation) | C11 reference implementation, 15 public functions |
| implementation | [v1-shell-paper-generator](/v1-shell-paper-generator) | certificate → A4 distribution letter, Rust (native + wasm) |
| site | [v1-homepage](/v1-homepage) | the public homepage |
| site | [v1-demo](/v1-demo) | browser demo |

## How this was built

The protocol and its byte formats are human design. **Most of the documentation and the code was produced by an LLM (DeepSeek-V4.1-Flash).**

## License

Specifications are CC BY 4.0; implementations are Apache-2.0; the homepage and the icon assets are CC0. Each repository carries its own `LICENSE`.
