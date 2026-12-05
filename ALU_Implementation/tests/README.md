# SAP-1 8-Bit Processor Test Suite

Comprehensive, Logisim-verified test suite for the extended 8-bit SAP-1 processor ([`FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ`](../FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ)).

## Supported Instruction Set

| Opcode | Mnemonic | Description |
|---|---|---|
| `0x0` | `OUT` | Latch `ACC` into `OUT_Register` (updates Binary, Hex, and Decimal displays) |
| `0x4` | `HLT` | Halt CPU clock |
| `0x5` | `ADD addr` | `B <- RAM[addr]`; `ACC <- (ACC + B) & 0xFF` (updates `Z`, `C`) |
| `0x7` | `SUB addr` | `B <- RAM[addr]`; `ACC <- (ACC - B) & 0xFF` (updates `Z`, `C`, `Borrow`) |
| `0x8` | `BCLR bit` | Clear bit `0–7` (`IR[2:0]`) in `ACC`; `8–15` safe no-op (`mask=0xFF`) |
| `0x9` | `XNOR addr` | `B <- RAM[addr]`; `ACC <- ~(ACC ^ B) & 0xFF` (updates `Z`) |
| `0xB` | `LDA addr` | `ACC <- RAM[addr]` |

## Directory Structure

- **Categorized Test Suite (`73` tests, documented in [`COMPREHENSIVE-TEST-CASES.md`](documentation/COMPREHENSIVE-TEST-CASES.md)):**
  - `arithmetic/addition/` (`12` tests: Low, Medium, High, Super-High)
  - `arithmetic/subtraction/` (`12` tests: Low, Medium, High, Super-High)
  - `arithmetic/combined/` (`12` tests: multi-step `ADD` + `SUB` across all ranges)
  - `logical/xnor/` (`8` tests: `00`, `FF`, `AA`, `55`, `F0`, `0F`, `CC`, `96`, chained)
  - `logical/bclr/` (`10` tests: bits `0–7`, sequential multi-bit clear, invalid index `8`)
  - `boundary/overflow/` (`2` tests: `255+1`, `200+100`)
  - `boundary/underflow/` (`2` tests: `0-1`, `50-100`)
  - `boundary/zero/` (`2` tests: `0+0`, `42-42`)
  - `boundary/maximum-values/` (`6` tests: `255` / `0xFF` across all operations)
  - `integration/instruction-sequences/` (`5` tests: full multi-instruction pipelines)
- **Existing Verified Suites (`84` RAM programs + `3` `.circ` testbenches):**
  - `ram_programs/` (`45` tests), `arithmetic_programs/` (`14` tests), `xnor_bclr_programs/` (`24` tests), `Test3_Add_3_plus_2.txt` (`1` test)
  - `ALU_Testbench.circ`, `CPU_ALU_Bus_Test.circ`, `OUT_Register_8bit_Test.circ`

## Shared Reference Documentation

- [`COMPREHENSIVE-TEST-CASES.md`](documentation/COMPREHENSIVE-TEST-CASES.md) — Unified 160-row RAM-to-output master test matrix
- [`RAM-MEMORY-REFERENCE.md`](documentation/RAM-MEMORY-REFERENCE.md) — `16×8` RAM layout, `v2.0 raw` format, and instruction vs. data decoding
- [`TEST-INVENTORY.md`](documentation/TEST-INVENTORY.md) — Complete 160-artifact inventory and links to all 73 case docs
- [`TEST-RESULTS.md`](documentation/TEST-RESULTS.md) — Consolidated Logisim execution results (`160/160` verified, `0` errors)
- [`INSTRUCTION-REFERENCE.md`](documentation/INSTRUCTION-REFERENCE.md) — Opcodes, `T1–T6` micro-operations, flags, and `BCLR` specification
- [`NUMBER-SYSTEM-REFERENCE.md`](documentation/NUMBER-SYSTEM-REFERENCE.md) — Unsigned 8-bit binary/hex/decimal rules and 7-segment display notes
- [`LOGISIM-EXECUTION-GUIDE.md`](documentation/LOGISIM-EXECUTION-GUIDE.md) — Step-by-step GUI and CLI execution instructions

## Quick Run (Logisim CLI)

```bash
logisim -load "ALU_Implementation/tests/arithmetic/addition/ADD-LOW-001.txt" -tty table ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ
```
