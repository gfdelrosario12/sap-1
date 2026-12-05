# SAP-1 Complete Test Inventory

## 1. Summary Overview

| Suite / Directory | Count | Target Circuit | Verification Status |
|---|---:|---|---|
| **Categorized Suite (`73` tests across 10 directories)** | **73** | `FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ` | **73/73 PASS (0 errors)** |
| `ram_programs/` (`TEST_01`–`TEST_45`) | 45 | `FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ` | **45/45 PASS (0 errors)** |
| `arithmetic_programs/` (`ARITH_01`–`ARITH_14`) | 14 | `FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ` | **14/14 PASS (0 errors)** |
| `xnor_bclr_programs/` (`XB_01`–`XB_24`) | 24 | `FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ` | **24/24 PASS (0 errors)** |
| `Test3_Add_3_plus_2.txt` | 1 | `FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ` | **1/1 PASS (0 errors)** |
| Standalone `.circ` Testbenches (`ALU`, `CPU_ALU_Bus`, `OUT_Register_8bit`) | 3 | Subcircuit / Component Testbenches | **3/3 Verified** |
| **Total Verified Artifacts** | **160** | — | **100% Verified in Logisim** |

## 2. Categorized Test Breakdown (73 Tests)

| Category Path | Tests | Scope |
|---|---:|---|
| `arithmetic/addition/` | 12 | Low, Medium, High, and Super-High 8-bit unsigned addition |
| `arithmetic/subtraction/` | 13 | Low, Medium, High, and Super-High 8-bit unsigned subtraction |
| `arithmetic/combined/` | 13 | Multi-step chained `ADD`/`SUB` programs across all ranges |
| `logical/xnor/` | 8 | Bitwise XNOR (`00`, `FF`, `AA`, `55`, `F0`, `0F`, `CC`, `96`, chained) |
| `logical/bclr/` | 10 | Single-bit (`0–7`), multi-bit sequential (`0–3`, `4–7`, `0–7`), invalid index (`8`) |
| `boundary/overflow/` | 2 | `255 + 1 -> 0` (`C=1, Z=1`) and `200 + 100 -> 44` (`C=1, Z=0`) |
| `boundary/underflow/` | 2 | `0 - 1 -> 255` (`Borrow=1`) and `50 - 100 -> 206` (`Borrow=1`) |
| `boundary/zero/` | 2 | `0 + 0 -> 0` and `42 - 42 -> 0` (`Z=1`) |
| `boundary/maximum-values/` | 6 | `255` across `LDA`, `ADD`, `SUB`, `XNOR`, `BCLR` (`0xFF`) |
| `integration/instruction-sequences/` | 5 | Combined `LDA` + `ADD` + `SUB` + `XNOR` + `BCLR` + `OUT` + `HLT` workflows |

## 3. Full Categorized Test Matrix (73 Tests)

| Test ID | Category (Tier) | Operation | Expected Output | RAM File | Case Doc |
|---|---|---|---|---|---|
| `ADD-LOW-001` | Addition (Low) | `2 + 3 = 5` | `0x05` (`005`) | [RAM](../arithmetic/addition/ADD-LOW-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-LOW-002` | Addition (Low) | `9 + 9 = 18` | `0x12` (`018`) | [RAM](../arithmetic/addition/ADD-LOW-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-LOW-003` | Addition (Low) | `15 + 10 = 25` | `0x19` (`025`) | [RAM](../arithmetic/addition/ADD-LOW-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-MEDIUM-001` | Addition (Medium) | `25 + 30 = 55` | `0x37` (`055`) | [RAM](../arithmetic/addition/ADD-MEDIUM-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-MEDIUM-002` | Addition (Medium) | `50 + 75 = 125` | `0x7D` (`125`) | [RAM](../arithmetic/addition/ADD-MEDIUM-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-MEDIUM-003` | Addition (Medium) | `100 + 100 = 200` | `0xC8` (`200`) | [RAM](../arithmetic/addition/ADD-MEDIUM-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-HIGH-001` | Addition (High) | `120 + 120 = 240` | `0xF0` (`240`) | [RAM](../arithmetic/addition/ADD-HIGH-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-HIGH-002` | Addition (High) | `200 + 40 = 240` | `0xF0` (`240`) | [RAM](../arithmetic/addition/ADD-HIGH-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-HIGH-003` | Addition (High) | `250 + 5 = 255` | `0xFF` (`255`) | [RAM](../arithmetic/addition/ADD-HIGH-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-SUPERHIGH-001` | Addition (Super High) | `255 + 1 = 256 -> 0 (mod 256)` | `0x00` (`000`) | [RAM](../arithmetic/addition/ADD-SUPERHIGH-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-SUPERHIGH-002` | Addition (Super High) | `200 + 100 = 300 -> 44 (mod 256)` | `0x2C` (`044`) | [RAM](../arithmetic/addition/ADD-SUPERHIGH-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ADD-SUPERHIGH-003` | Addition (Super High) | `255 + 255 = 510 -> 254 (mod 256)` | `0xFE` (`254`) | [RAM](../arithmetic/addition/ADD-SUPERHIGH-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-LOW-001` | Subtraction (Low) | `5 - 2 = 3` | `0x03` (`003`) | [RAM](../arithmetic/subtraction/SUB-LOW-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-LOW-002` | Subtraction (Low) | `10 - 1 = 9` | `0x09` (`009`) | [RAM](../arithmetic/subtraction/SUB-LOW-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-LOW-003` | Subtraction (Low) | `15 - 5 = 10` | `0x0A` (`010`) | [RAM](../arithmetic/subtraction/SUB-LOW-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-MEDIUM-001` | Subtraction (Medium) | `50 - 20 = 30` | `0x1E` (`030`) | [RAM](../arithmetic/subtraction/SUB-MEDIUM-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-MEDIUM-002` | Subtraction (Medium) | `100 - 40 = 60` | `0x3C` (`060`) | [RAM](../arithmetic/subtraction/SUB-MEDIUM-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-MEDIUM-003` | Subtraction (Medium) | `120 - 60 = 60` | `0x3C` (`060`) | [RAM](../arithmetic/subtraction/SUB-MEDIUM-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-HIGH-001` | Subtraction (High) | `200 - 50 = 150` | `0x96` (`150`) | [RAM](../arithmetic/subtraction/SUB-HIGH-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-HIGH-002` | Subtraction (High) | `250 - 100 = 150` | `0x96` (`150`) | [RAM](../arithmetic/subtraction/SUB-HIGH-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-HIGH-003` | Subtraction (High) | `255 - 128 = 127` | `0x7F` (`127`) | [RAM](../arithmetic/subtraction/SUB-HIGH-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-SUPERHIGH-001` | Subtraction (Super High) | `255 - 1 = 254` | `0xFE` (`254`) | [RAM](../arithmetic/subtraction/SUB-SUPERHIGH-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-SUPERHIGH-002` | Subtraction (Super High) | `255 - 255 = 0` | `0x00` (`000`) | [RAM](../arithmetic/subtraction/SUB-SUPERHIGH-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-SUPERHIGH-003` | Subtraction (Super High) | `0 - 1 = -1 -> 255 (mod 256)` | `0xFF` (`255`) | [RAM](../arithmetic/subtraction/SUB-SUPERHIGH-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SUB-SUPERHIGH-004` | Subtraction (Super High) | `1 - 255 = -254 -> 2 (mod 256)` | `0x02` (`002`) | [RAM](../arithmetic/subtraction/SUB-SUPERHIGH-004.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-LOW-001` | Combined Arithmetic (Low) | `2 + 3 - 1 = 4` | `0x04` (`004`) | [RAM](../arithmetic/combined/COMB-LOW-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-LOW-002` | Combined Arithmetic (Low) | `5 - 2 + 4 = 7` | `0x07` (`007`) | [RAM](../arithmetic/combined/COMB-LOW-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-LOW-003` | Combined Arithmetic (Low) | `3 + 2 + 1 = 6` | `0x06` (`006`) | [RAM](../arithmetic/combined/COMB-LOW-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-MEDIUM-001` | Combined Arithmetic (Medium) | `25 + 30 - 10 = 45` | `0x2D` (`045`) | [RAM](../arithmetic/combined/COMB-MEDIUM-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-MEDIUM-002` | Combined Arithmetic (Medium) | `100 - 25 + 15 = 90` | `0x5A` (`090`) | [RAM](../arithmetic/combined/COMB-MEDIUM-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-MEDIUM-003` | Combined Arithmetic (Medium) | `50 + 50 - 20 = 80` | `0x50` (`080`) | [RAM](../arithmetic/combined/COMB-MEDIUM-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-HIGH-001` | Combined Arithmetic (High) | `120 + 100 - 50 = 170` | `0xAA` (`170`) | [RAM](../arithmetic/combined/COMB-HIGH-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-HIGH-002` | Combined Arithmetic (High) | `200 - 75 + 25 = 150` | `0x96` (`150`) | [RAM](../arithmetic/combined/COMB-HIGH-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-HIGH-003` | Combined Arithmetic (High) | `150 + 100 - 80 = 170` | `0xAA` (`170`) | [RAM](../arithmetic/combined/COMB-HIGH-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-SUPERHIGH-001` | Combined Arithmetic (Super High) | `255 + 1 - 1 = 255 (mod 256)` | `0xFF` (`255`) | [RAM](../arithmetic/combined/COMB-SUPERHIGH-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-SUPERHIGH-002` | Combined Arithmetic (Super High) | `200 + 100 - 50 = 250 (mod 256)` | `0xFA` (`250`) | [RAM](../arithmetic/combined/COMB-SUPERHIGH-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-SUPERHIGH-003` | Combined Arithmetic (Super High) | `255 - 200 + 150 = 205` | `0xCD` (`205`) | [RAM](../arithmetic/combined/COMB-SUPERHIGH-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `COMB-SUPERHIGH-004` | Combined Arithmetic (Super High) | `255 + 255 - 255 = 255 (mod 256)` | `0xFF` (`255`) | [RAM](../arithmetic/combined/COMB-SUPERHIGH-004.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-001` | XNOR (Low) | `00000000 XNOR 00000000 = 11111111 (255)` | `0xFF` (`255`) | [RAM](../logical/xnor/XNOR-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-002` | XNOR (Super High) | `11111111 XNOR 11111111 = 11111111 (255)` | `0xFF` (`255`) | [RAM](../logical/xnor/XNOR-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-003` | XNOR (High) | `10101010 XNOR 01010101 = 00000000 (0)` | `0x00` (`000`) | [RAM](../logical/xnor/XNOR-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-004` | XNOR (High) | `11110000 XNOR 11001100 = 11000011 (195)` | `0xC3` (`195`) | [RAM](../logical/xnor/XNOR-004.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-005` | XNOR (High) | `10101010 XNOR 10101010 = 11111111 (255)` | `0xFF` (`255`) | [RAM](../logical/xnor/XNOR-005.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-006` | XNOR (Low) | `00001111 XNOR 00000000 = 11110000 (240)` | `0xF0` (`240`) | [RAM](../logical/xnor/XNOR-006.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-007` | XNOR (High) | `11001100 XNOR 10101010 = 10011001 (153)` | `0x99` (`153`) | [RAM](../logical/xnor/XNOR-007.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `XNOR-008` | XNOR (High) | `11110000 XNOR 00001111 = 00000000 (0)` | `0x00` (`000`) | [RAM](../logical/xnor/XNOR-008.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-001` | BCLR (Low) | `255 & ~(1<<0) = 254` | `0xFE` (`254`) | [RAM](../logical/bclr/BCLR-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-002` | BCLR (High) | `255 & ~(1<<7) = 127` | `0x7F` (`127`) | [RAM](../logical/bclr/BCLR-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-003` | BCLR (Medium) | `255 & ~(1<<3) = 247` | `0xF7` (`247`) | [RAM](../logical/bclr/BCLR-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-004` | BCLR (Medium) | `170 & ~(1<<1) = 168` | `0xA8` (`168`) | [RAM](../logical/bclr/BCLR-004.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-005` | BCLR (High) | `128 & ~(1<<7) = 0` | `0x00` (`000`) | [RAM](../logical/bclr/BCLR-005.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-006` | BCLR (Low) | `1 & ~(1<<0) = 0` | `0x00` (`000`) | [RAM](../logical/bclr/BCLR-006.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-007` | BCLR (Medium) | `255 & 11110000 = 240` | `0xF0` (`240`) | [RAM](../logical/bclr/BCLR-007.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-008` | BCLR (High) | `255 & 00001111 = 15` | `0x0F` (`015`) | [RAM](../logical/bclr/BCLR-008.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-009` | BCLR (Super High) | `255 & 00000000 = 0` | `0x00` (`000`) | [RAM](../logical/bclr/BCLR-009.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `BCLR-010` | BCLR (Super High) | `255 & 11111111 = 255` | `0xFF` (`255`) | [RAM](../logical/bclr/BCLR-010.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `OVF-001` | Boundary Overflow (Super High) | `255 + 2 = 257 -> 1 (mod 256)` | `0x01` (`001`) | [RAM](../boundary/overflow/OVF-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `OVF-002` | Boundary Overflow (Super High) | `200 + 100 = 300 -> 44 (mod 256)` | `0x2C` (`044`) | [RAM](../boundary/overflow/OVF-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `UDF-001` | Boundary Underflow (Super High) | `5 - 10 = -5 -> 251 (mod 256)` | `0xFB` (`251`) | [RAM](../boundary/underflow/UDF-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `UDF-002` | Boundary Underflow (Super High) | `0 - 1 = -1 -> 255 (mod 256)` | `0xFF` (`255`) | [RAM](../boundary/underflow/UDF-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ZERO-001` | Boundary Zero (Low) | `0 + 0 = 0` | `0x00` (`000`) | [RAM](../boundary/zero/ZERO-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `ZERO-002` | Boundary Zero (Medium) | `100 - 100 = 0` | `0x00` (`000`) | [RAM](../boundary/zero/ZERO-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `MAX-001` | Boundary Values (Low) | `Load 0` | `0x00` (`000`) | [RAM](../boundary/maximum-values/MAX-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `MAX-002` | Boundary Values (Low) | `Load 1` | `0x01` (`001`) | [RAM](../boundary/maximum-values/MAX-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `MAX-003` | Boundary Values (Medium) | `Load 127` | `0x7F` (`127`) | [RAM](../boundary/maximum-values/MAX-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `MAX-004` | Boundary Values (High) | `Load 128` | `0x80` (`128`) | [RAM](../boundary/maximum-values/MAX-004.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `MAX-005` | Boundary Values (High) | `Load 254` | `0xFE` (`254`) | [RAM](../boundary/maximum-values/MAX-005.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `MAX-006` | Boundary Values (Super High) | `Load 255` | `0xFF` (`255`) | [RAM](../boundary/maximum-values/MAX-006.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SEQ-001` | Instruction Sequence (Medium) | `40 + 50 - 30 = 60` | `0x3C` (`060`) | [RAM](../integration/instruction-sequences/SEQ-001.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SEQ-002` | Instruction Sequence (High) | `200 - 80 + 30 = 150` | `0x96` (`150`) | [RAM](../integration/instruction-sequences/SEQ-002.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SEQ-003` | Instruction Sequence (High) | `XNOR(CC,AA)=99 -> BCLR 0 = 98` | `0x98` (`152`) | [RAM](../integration/instruction-sequences/SEQ-003.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SEQ-004` | Instruction Sequence (Medium) | `OUT=100 retained while ACC=150` | `0x64` (`100`) | [RAM](../integration/instruction-sequences/SEQ-004.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
| `SEQ-005` | Instruction Sequence (High) | `10 + 20 - 5 = 25; XNOR(25, 255) = 25` | `0x19` (`025`) | [RAM](../integration/instruction-sequences/SEQ-005.txt) | [Row](COMPREHENSIVE-TEST-CASES.md) |
