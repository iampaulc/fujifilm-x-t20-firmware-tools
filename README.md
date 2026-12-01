# fujifilm-x-t20-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T20** (`FWUP0013.DAT`, v2.17).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T20** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0013.DAT` (v2.17, 53.54 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `b37faf524e6e2c72410e615a48feff05d6d2236f73f5cc6027c25863d7d48fad` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb51000` | `0xceb018` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x43025c.bin` | `0x43025c` | 32-bit | `0x1384000` | `0x138ad58` | 1 | `decompiled/stream_01_0x43025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0013.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0013.DAT
node open-camera-firmware.mjs unpack FWUP0013.DAT unpacked/
```
