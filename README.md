# Nikon D800E — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (28913 functions)** for the **Nikon D800E** (`D800E_0111.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D800E_0111.bin` (15.13 MB)
- **SHA-256**: `8209dd3a57fbc0f5dbc50683aae9daefee60fec016c2afcd43ebc26b9ff0a9c0`
- **Modules**: `a63em011100.bin`, `b63e111b.bin`
- **Ghidra 12.2 Decompilation**: **28913 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D800E_0111.bin
node open-camera-firmware.mjs unpack D800E_0111.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D800E_0111_mod.bin --brand nikon
```
