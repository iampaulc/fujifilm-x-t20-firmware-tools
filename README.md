# Fujifilm X-T20 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T20** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0013.DAT` (v2.17, 53.54 MB)
- **SHA-256**: `b37faf524e6e2c72410e615a48feff05d6d2236f73f5cc6027c25863d7d48fad`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb51000` | `0xceb018` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x43025c.bin` | `0x43025c` | 32-bit | `0x1384000` | `0x138ad58` | 1 | `decompiled/stream_01_0x43025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0013.DAT
node open-camera-firmware.mjs unpack FWUP0013.DAT unpacked/
```
