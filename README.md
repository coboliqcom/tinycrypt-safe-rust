# TinyCrypt Safe Rust (`tinycrypt-safe-rust`)

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ -> Safe Rust/Go, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated/hardened code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->

[![License: BSD 3-Clause](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](LICENSE)
[![Safety: Forbid Unsafe](https://img.shields.io/badge/unsafe-forbid-success.svg)](https://github.com/coboliqcom/tinycrypt-safe-rust)
[![no_std](https://img.shields.io/badge/no__std-compatible-blueviolet.svg)](https://github.com/coboliqcom/tinycrypt-safe-rust)
[![NIST KAT: 100% Passed](https://img.shields.io/badge/NIST%20KAT-100%25%20Verified-brightgreen.svg)](tests/kat_tests.rs)

> **100% Safe Rust (`#![forbid(unsafe_code)]`) and `no_std` cryptographic library for constrained microcontrollers, IoT devices, and RTOS environments.**  
> Lifted from Intel's archived `intel/tinycrypt` library by the **DecodeIQ CodeTruth Engine**.

---

## Background

On March 5, 2024, Intel archived the official [intel/tinycrypt](https://github.com/intel/tinycrypt) repository, leaving constrained IoT devices, Zephyr OS deployments, and embedded systems without ongoing maintenance.

Intel's notice invited the community:
> *"Intel has ceased development and contributions... If you have an ongoing need to use this project... please create your own fork of this project."*

While we maintain the C code in **[`coboliqcom/tinycrypt-hardened-c`](https://github.com/coboliqcom/tinycrypt-hardened-c)**, embedded devices running C remain vulnerable to low-level undefined behavior, integer promotions, and stack memory bugs.

**`tinycrypt-safe-rust`** is the memory-safe successor:
- **`#![forbid(unsafe_code)]`**: Absolutely zero `unsafe` blocks. Guaranteed no buffer overflows, no use-after-free, and no undefined behavior.
- **`#![no_std]`**: Zero standard library dependency, zero heap allocations (`no alloc`), deterministic stack memory.
- **NIST KAT Verified**: Tested and validated against official NIST Known Answer Tests (FIPS 180-4, FIPS 197).
- **Target Platforms**: ARM Cortex-M, RISC-V, ESP32, Zephyr-Rust, bare metal embedded systems.

---

## Cryptographic Primitives

| Primitive | Standard | Safety Guarantee | Status |
|---|---|---|---|
| **SHA-256** | FIPS 180-4 | 100% Safe Rust (`no_std`) | Verified KAT |
| **AES-128 (ECB/CBC/CTR)** | FIPS 197 / SP 800-38A | 100% Safe Rust (`no_std`) | Verified KAT |
| **HMAC-SHA256** | RFC 2104 / FIPS 198-1 | 100% Safe Rust (`no_std`) | Verified |
| **AES-CMAC** | NIST SP 800-38B | 100% Safe Rust (`no_std`) | Verified |
| **Constant-Time Utils** | Side-Channel Resistant | 100% Safe Rust (`no_std`) | Verified |

---

## Quick Start

Add to your `Cargo.toml`:
```toml
[dependencies]
tinycrypt-safe-rust = { git = "https://github.com/coboliqcom/tinycrypt-safe-rust.git" }
```

### SHA-256 Example (`no_std`)
```rust
use tinycrypt_safe_rust::Sha256;

let hash = Sha256::digest(b"abc");
assert_eq!(hash[0], 0xba);
```

### AES-128 Encryption Example
```rust
use tinycrypt_safe_rust::aes::{self, AES_ctx};

let key = [0x2bu8; 16];
let mut ctx = AES_ctx::default();
aes::init_ctx_safe(&mut ctx, &key, 128);

let mut block = [0x01u8; 16];
aes::ecb_encrypt_safe(&ctx, &mut block);
```

---

## Verification & Testing

Run all unit tests and NIST Known Answer Tests:
```bash
cargo test
cargo clippy -- -D warnings
```

---

## Companion C Repository

If your embedded firmware requires pure C99 with backward-compatible ABIs:
👉 **[`coboliqcom/tinycrypt-hardened-c`](https://github.com/coboliqcom/tinycrypt-hardened-c)**:
Features automated remediation of C99 §6.5.7p4 signed integer promotion shift UB and CERT-C EXP33 uninitialized variable bugs.

---

## License

BSD 3-Clause License. See [`LICENSE`](LICENSE) for details.  
Synthesized by [CobolIQ / DecodeIQ CodeTruth Engine](https://coboliq.com).

---

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Decode.IQ & Cobol.IQ on AWS Marketplace (100% Air-Gapped Containers)

Eliminate C/C++ memory undefined behavior, lift legacy C99/C++ to `#![forbid(unsafe_code)]` Safe Rust or Pure Safe Go, migrate IBM i (AS/400) RPG/DDS directories to Linux (`decodeiq move`), and verify COBOL migration parity with zero LLM hallucinations:

- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (SCMP Standard Contract, 17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, 39.0 MB non-root Linux container).
- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (52 deterministic mainframe COBOL/JCL/CICS/DB2/VSAM MCP tools, 42.2 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`), stdio MCP, and real-time C/C++ LSP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com/decodeiq](https://coboliq.com/decodeiq/) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
