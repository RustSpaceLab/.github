# Rust Space Lab

[![RustSpaceLab xtce-rs](https://altanix.dev/mission-demo/og-preview.png)](https://altanix.dev/mission-demo/)

Software for the data a spacecraft produces: the standard that describes it, the framing that
carries it, and the two ends that write and read it.

**Live Interactive Mission Demo (OrbitTrack, ECSS PUS-C HIL & 100% Client-Side WASM Engine):**
**[https://altanix.dev/mission-demo/](https://altanix.dev/mission-demo/)** — *Fly 5 live LEO satellites (`PIAST-M`, `CAMILA-1`, `EagleEye-2`, `PW-Sat3`, `OPS-SAT-2`), decode **7,200 real NASA JPSS-1 satellite packets** directly in WebAssembly (zero server upload), inspect CCSDS TM Transfer Frames & COP-1 CLCW / CLTU, inject live faults with XTCE alarm bands, and run `xtce compile` (`rust-ground`, `c-header`, `python-ctypes`, `openmct`, `wireshark`) in the browser.*

**Engineering Deep Dive:**
**[Decoding 7,200 NASA Satellite Packets in 84 µs](https://altanix.dev/mission-demo/story.html)** — *Differential testing against `lasp/space_packet_parser`, proving absence of panic paths in LLVM IR, and bidirectional `#![no_std]` codegen.*

```mermaid
flowchart LR
    COSMOS["OpenC3 COSMOS (.txt)"] -->|"xtce import"| XTCE["OMG XTCE 1.2 XML"]
    FPRIME["NASA F Prime (.json)"] -->|"xtce import"| XTCE
    XTCE -->|"xtce-codegen"| FLIGHT["xtce-flight<br/>(#![no_std] OBC, no-panic IR)"]
    XTCE -->|"xtce-decode"| CLI["xtce-rs CLI & Tools<br/>(Parquet, LSP, OpenMCT, C99, Lua)"]
    XTCE -->|"xtce-wasm"| WASM["Browser WASM Studio<br/>(Zero upload, TM/TC/CLTU)"]
    XTCE -->|"xtce-py"| PY["Python Bindings<br/>(GIL-free batch + TM Frames)"]
    XTCE -->|"xtce-gs"| GS["xtce-gs Ground Station<br/>(egui, CCSDS TM/RS, Parquet)"]
    FLIGHT <-->|"CCSDS Space Packet / TM / AOS / TC / CLTU / ECSS PUS-C"| GS
    SLE["sle-rs<br/>(TML, BER, ISP-1, RAF/RCF/F-CLTU)"] <-->|"SLE over TCP ↔ UDP"| GS
```

## Verified Performance

Measured with Criterion against [`lasp/space_packet_parser`](https://github.com/lasp/space_packet_parser) on identical mission inputs (`testdata/golden/reference_timings.json`):

| Benchmark | `xtce-rs` | `space_packet_parser` | Speedup |
|---|---:|---:|---:|
| Load 1.6 MB definition (CTIM, 9,493 parameters) | **10.5 ms** | 120 ms | **11×** |
| Decode 1,499 CTIM satellite packets | **48 ms** | 5,109 ms | **106×** |
| Decode 7,200 NASA JPSS-1 packets (interpreter) | **9.3 ms** | 954 ms | **102×** |
| Decode 7,200 NASA JPSS-1 packets (static codegen) | **84 µs** | 954 ms | **11,400×** |

## The Projects

| Repository | Role | Highlights |
|---|---|---|
| [`xtce-rs`](https://github.com/RustSpaceLab/xtce-rs) | Telemetry/Telecommand Toolchain | OMG XTCE 1.2, CCSDS Space Packet/TM/AOS/TC/CLTU/CLCW, PUS-C, Parquet, LSP, Python, WASM |
| [`xtce-flight`](https://github.com/RustSpaceLab/xtce-flight) | Flight Software (`#![no_std]`) | Zero-panic LLVM IR probes on Cortex-M4F & RISC-V |
| [`xtce-gs`](https://github.com/RustSpaceLab/xtce-gs) | Ground Station GUI | Single binary, `egui`, TM/RS/CLCW, alarms, Parquet |
| [`sle-rs`](https://github.com/RustSpaceLab/sle-rs) | Space Link Extension (SLE) | Pure-Rust zero-dep TML, BER, ISP-1 (SHA-1/SHA-256), RAF, RCF, F-CLTU, `sle-bridge` SLE↔UDP |

**[xtce-rs](https://github.com/RustSpaceLab/xtce-rs)** ([crates.io `xtce-cli`](https://crates.io/crates/xtce-cli)) — OMG XTCE 1.2, CCSDS (`Space Packet`, `TM`, `AOS`, `TC`, `CLTU/BCH(63,56)`, `CLCW`), and `#![no_std]` ECSS-E-ST-70-41C (PUS-C) toolchain:
- Differential-tested packet-for-packet (and by SHA-256 digest) across **19,025 packets** in 9 streams (6 real missions).
- Bidirectional `#![no_std]` static codegen (`decode` + `encode`), zero `unsafe`, zero heap allocation, bit-for-bit verified on JPSS-1, CTIM, and PUS-C.
- Streaming Apache Parquet export (`xtce decode --format parquet`), OpenC3 COSMOS & NASA F Prime importers, NASA OpenMCT plugin generator, ANSI C99 / Python / Wireshark Lua targets, live UDP-to-WebSocket bridge (`xtce listen`), XTCE 1.2 LSP + VS Code extension, composite GitHub Action (`action.yml`), GIL-free Python bindings (`xtce-py`), and client-side WebAssembly engine (`xtce-wasm`).

**[xtce-flight](https://github.com/RustSpaceLab/xtce-flight)** — the spacecraft side.
Compiles an XTCE definition into a `#![no_std]` Rust encoder/decoder with bare-metal probes proving **zero `core::panicking` paths in emitted LLVM IR** for `thumbv7em-none-eabihf` (Cortex-M4F) and `riscv32imac-unknown-none-elf` (RISC-V).

**[xtce-gs](https://github.com/RustSpaceLab/xtce-gs)** — a ground station in one binary.
UDP, TCP, or file replay; CCSDS transfer frames (TM / Reed-Solomon / pseudo-randomizer / CLCW); CSP; XTCE `<DefaultAlarm>` & `<ValidRangeSet>` evaluation; Parquet export; and a live `egui` interface. No JVM, no Node, no database required.

**[sle-rs](https://github.com/RustSpaceLab/sle-rs)** — pure-Rust CCSDS Space Link Extension (SLE) stack and gateway.
Zero-dependency `sle-core` (`#![forbid(unsafe_code)]`, pure `std` Rust) implementing **TML 913.1-B-2**, bounded-depth **ASN.1 BER**, **ISP-1** (SHA-1/SHA-256) authentication, **RAF 911.1-B-4**, **RCF 911.2-B-3** (`GlobalVcId` filtering), and **F-CLTU 912.1-B-4**, plus the `sle-bridge` SLE↔UDP CLI gateway. No JVM, no C++, no OpenSSL required.

## Why

The open-source mission control that exists is excellent and enormous. Yamcs runs on a JVM; OpenMCT is a front end that needs a backend behind it. Both are the right answer for an operations centre flying a constellation, and both are a lot to carry into a room where four people are testing a CubeSat on a bench.

These are built for that room.

## Licence

MIT or Apache-2.0, at your option. Vendored mission test data is BSD-3-Clause with provenance recorded in each repository.
