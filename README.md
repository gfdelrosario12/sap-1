# 8-Bit SAP-1 CPU (Logisim)

An extended 8-bit **SAP-1 (Simple-As-Possible)** processor implemented in Logisim, featuring an 8-bit datapath, binary/hexadecimal/unsigned-decimal (`000`–`255`) output monitoring, status flags (`Zero`, `Carry`, `Borrow`), and extended `XNOR` and `BCLR` instructions.

## Primary Circuit

- **Main CPU:** [`ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ`](ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ)
- **Original Baseline:** [`FINAL-ACTIVITY-CAO.circ`](FINAL-ACTIVITY-CAO.circ)

## Supported Instruction Set

| Opcode (`IR[7:4]`) | Mnemonic | Operand (`IR[3:0]`) | Description |
|---|---|---|---|
| `0x0` | `OUT` | `0` | Latch `ACC` into `OUT_Register` (Binary, Hex, and Decimal displays) |
| `0x4` | `HLT` | `0` | Halt CPU clock |
| `0x5` | `ADD addr` | 4-bit RAM addr | `B <- RAM[addr]`; `ACC <- (ACC + B) & 0xFF` (`Z`, `C`) |
| `0x7` | `SUB addr` | 4-bit RAM addr | `B <- RAM[addr]`; `ACC <- (ACC - B) & 0xFF` (`Z`, `C`, `Borrow`) |
| `0x8` | `BCLR bit` | 3-bit index `0–7` | Clear bit `0–7` (`IR[2:0]`) in `ACC`; `8–15` safe no-op (`0xFF`) |
| `0x9` | `XNOR addr` | 4-bit RAM addr | `B <- RAM[addr]`; `ACC <- ~(ACC ^ B) & 0xFF` (`Z`) |
| `0xB` | `LDA addr` | 4-bit RAM addr | `ACC <- RAM[addr]` |

## Repository Structure

- `ALU_Implementation/` — Evolution of the 8-bit SAP-1 `.circ` circuits, architecture guides, and final reports
- [`ALU_Implementation/tests/README.md`](ALU_Implementation/tests/README.md) — Complete test suite (`160` verified test artifacts: `73` categorized RAM tests, `84` feature/legacy RAM programs, and `3` `.circ` testbenches)
- [`ALU_Implementation/tests/documentation/COMPREHENSIVE-TEST-CASES.md`](ALU_Implementation/tests/documentation/COMPREHENSIVE-TEST-CASES.md) — Unified 160-row RAM-to-output master test matrix
- [`ALU_Implementation/tests/documentation/RAM-MEMORY-REFERENCE.md`](ALU_Implementation/tests/documentation/RAM-MEMORY-REFERENCE.md) — `16×8` RAM layout, `v2.0 raw` format, and how to fill in RAM
- [`ALU_Implementation/tests/documentation/TEST-RESULTS.md`](ALU_Implementation/tests/documentation/TEST-RESULTS.md) — Consolidated Logisim execution results (`160/160` verified, `0` errors)
- `SAP1_TEST_DOCUMENTATION/` — Earlier test planning and summary documents

## Quick Run (Logisim)

### GUI
1. Open [`ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ`](ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ) in Logisim.
2. Right-click `RAM` → **Load Image...** and select any `.txt` program (e.g., [`ADD-LOW-001.txt`](ALU_Implementation/tests/arithmetic/addition/ADD-LOW-001.txt)).
3. Pulse **Reset** (`Ctrl+R`) and enable clock ticks (`Ctrl+K`) until `HLT`.

### Headless CLI
```bash
logisim -load "ALU_Implementation/tests/arithmetic/addition/ADD-LOW-001.txt" -tty table ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ
```
