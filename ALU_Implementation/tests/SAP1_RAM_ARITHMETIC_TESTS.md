# SAP-1 RAM Arithmetic Tests (`A + B - C`)

**Target 8-Bit CPU:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ)  
**RAM Loader Files:** [arithmetic_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs)

---

## 1. Verified Program Structure & Opcode Encoding

All 14 tests use the verified instruction encoding from `instruction-decoder`:
- `0x0`: `BD` (`LDA 0xD`) — `1011 1101` (`ACC ← RAM[0xD]`)
- `0x1`: `5E` (`ADD 0xE`) — `0101 1110` (`ACC ← (ACC + RAM[0xE]) mod 256`)
- `0x2`: `7F` (`SUB 0xF`) — `0111 1111` (`ACC ← (ACC - RAM[0xF]) mod 256`)
- `0x3`: `00` (`OUT`) — `0000 0000` (`OUT_Register ← ACC`)
- `0x4`: `40` (`HLT`) — `0100 0000` (`Halt`)
- `0x5–0xC`: `00` (unused)
- `0xD`, `0xE`, `0xF`: 8-bit operands `A`, `B`, `C`

> **Flag Convention (`T6` of `SUB`):** `Z = 1` when 8-bit result is `0000 0000`; `C = 1` when `A + B ≥ C` (no borrow), `C = 0` when `A + B < C` (borrow/underflow).

---

## 2. Master Verification Table (14 / 14 Passed in Logisim)

| ID | Expression | `0xD` (`A`) | `0xE` (`B`) | `0xF` (`C`) | Expected & Observed `OUT_8bit` | Hex | `T6` Flags (`Z`, `C`) | Status |
|---|---|---|---|---|---|---|---|---|
| **ARITH-01** | `26 + 12 - 7 = 31` | `1A` | `0C` | `07` | `0001 1111` | `1F` | `Z=0, C=1` | **PASS** |
| **ARITH-02** | `32 + 12 - 9 = 35` | `20` | `0C` | `09` | `0010 0011` | `23` | `Z=0, C=1` | **PASS** |
| **ARITH-03** | `45 + 15 - 10 = 50` | `2D` | `0F` | `0A` | `0011 0010` | `32` | `Z=0, C=1` | **PASS** |
| **ARITH-04** | `50 + 20 - 15 = 55` | `32` | `14` | `0F` | `0011 0111` | `37` | `Z=0, C=1` | **PASS** |
| **ARITH-05** | `60 + 25 - 20 = 65` | `3C` | `19` | `14` | `0100 0001` | `41` | `Z=0, C=1` | **PASS** |
| **ARITH-06** | `75 + 30 - 25 = 80` | `4B` | `1E` | `19` | `0101 0000` | `50` | `Z=0, C=1` | **PASS** |
| **ARITH-07** | `90 + 40 - 35 = 95` | `5A` | `28` | `23` | `0101 1111` | `5F` | `Z=0, C=1` | **PASS** |
| **ARITH-08** | `100 + 50 - 45 = 105` | `64` | `32` | `2D` | `0110 1001` | `69` | `Z=0, C=1` | **PASS** |
| **ARITH-09** | `120 + 60 - 55 = 125` | `78` | `3C` | `37` | `0111 1101` | `7D` | `Z=0, C=1` | **PASS** |
| **ARITH-10** | `150 + 75 - 50 = 175` (>127) | `96` | `4B` | `32` | `1010 1111` | `AF` | `Z=0, C=1` | **PASS** |
| **ARITH-11** | `25 + 25 - 50 = 0` (Zero) | `19` | `19` | `32` | `0000 0000` | `00` | `Z=1, C=1` | **PASS** |
| **ARITH-12** | `200 + 100 - 10 = 34` (Add ovf `300→44`) | `C8` | `64` | `0A` | `0010 0010` | `22` | `Z=0, C=1` | **PASS** |
| **ARITH-13** | `10 + 5 - 25 = 246` (Underflow) | `0A` | `05` | `19` | `1111 0110` | `F6` | `Z=0, C=0` | **PASS** |
| **ARITH-14** | `180 + 70 - 10 = 240` (>127) | `B4` | `46` | `0A` | `1111 0000` | `F0` | `Z=0, C=1` | **PASS** |

---

## 3. Individual RAM Content Tables (Easy Copy/Entry)

### ARITH-01 (`26 + 12 - 7 = 31`, `0x1F`) — [ARITH_01_26_12_7_eq_31.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_01_26_12_7_eq_31.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 1A 0C 07`

### ARITH-02 (`32 + 12 - 9 = 35`, `0x23`) — [ARITH_02_32_12_9_eq_35.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_02_32_12_9_eq_35.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 20 0C 09`

### ARITH-03 (`45 + 15 - 10 = 50`, `0x32`) — [ARITH_03_45_15_10_eq_50.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_03_45_15_10_eq_50.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 2D 0F 0A`

### ARITH-04 (`50 + 20 - 15 = 55`, `0x37`) — [ARITH_04_50_20_15_eq_55.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_04_50_20_15_eq_55.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 32 14 0F`

### ARITH-05 (`60 + 25 - 20 = 65`, `0x41`) — [ARITH_05_60_25_20_eq_65.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_05_60_25_20_eq_65.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 3C 19 14`

### ARITH-06 (`75 + 30 - 25 = 80`, `0x50`) — [ARITH_06_75_30_25_eq_80.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_06_75_30_25_eq_80.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 4B 1E 19`

### ARITH-07 (`90 + 40 - 35 = 95`, `0x5F`) — [ARITH_07_90_40_35_eq_95.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_07_90_40_35_eq_95.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 5A 28 23`

### ARITH-08 (`100 + 50 - 45 = 105`, `0x69`) — [ARITH_08_100_50_45_eq_105.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_08_100_50_45_eq_105.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 64 32 2D`

### ARITH-09 (`120 + 60 - 55 = 125`, `0x7D`) — [ARITH_09_120_60_55_eq_125.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_09_120_60_55_eq_125.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 78 3C 37`

### ARITH-10 (`150 + 75 - 50 = 175`, `0xAF`) — [ARITH_10_150_75_50_eq_175.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_10_150_75_50_eq_175.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 96 4B 32`

### ARITH-11 (`25 + 25 - 50 = 0`, `0x00`) — [ARITH_11_25_25_50_eq_0.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_11_25_25_50_eq_0.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 19 19 32`

### ARITH-12 (`200 + 100 - 10 = 34`, `0x22`) — [ARITH_12_200_100_10_ovf.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_12_200_100_10_ovf.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 C8 64 0A`

### ARITH-13 (`10 + 5 - 25 = 246`, `0xF6`) — [ARITH_13_10_5_25_eq_246.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_13_10_5_25_eq_246.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 0A 05 19`

### ARITH-14 (`180 + 70 - 10 = 240`, `0xF0`) — [ARITH_14_180_70_10_eq_240.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs/ARITH_14_180_70_10_eq_240.txt)
`BD 5E 7F 00 40 00 00 00 00 00 00 00 00 B4 46 0A`
