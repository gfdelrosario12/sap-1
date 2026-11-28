# SAP-1 8-Bit Output Monitoring & Decimal Display Documentation

**Circuit:** [FINAL-ACTIVITY-CAO_8BIT_OUTPUT_MONITOR.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_OUTPUT_MONITOR.circ)  
**Base 8-Bit CPU (Preserved):** [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)

---

## 1. Output Monitoring Architecture

All monitoring and display components are **read-only** and isolated from the CPU datapath via Logisim `Tunnel`s, preserving all CPU timing, control signals, and instruction execution.

### Display & Monitoring Sections (`main`)
1. **FINAL OUTPUT (`OUT_8bit`):** 8-bit `OUT_Register` value latched only when `~Lo = 0` (`OUT` instruction).
2. **BINARY (`D7–D0`):** 8 individual LEDs (`D7` MSB to `D0` LSB) driven by `Splitter (3020,1260)`.
3. **HEXADECIMAL:** 2-digit `Hex Digit Display` driven by `Splitter (3060,1360)` (`[7:4]` left digit, `[3:0]` right digit).
4. **DECIMAL (`000–255`):** 3-digit `Hex Digit Display` (`DEC_Hundreds`, `DEC_Tens`, `DEC_Units`) driven by subcircuit `BIN8_TO_BCD3` from `MON_OUT_BUS` (`OUT_8bit`).
5. **LIVE REGISTER VALUES:** Independent probes `MON_ACC` (8-bit), `MON_B_Reg` (8-bit), `MON_IR` (8-bit), `MON_PC` (4-bit), and `MON_MAR` (4-bit).
6. **CPU STATUS & FLAGS:** LEDs for `FLAG_ZERO` (`ALU_Zero`), `FLAG_CARRY` (`ALU_Cout`), `FLAG_BORROW` (`Su ∧ ¬ALU_Cout`), `STATUS_HALTED` (`HALT`), `STATUS_RUNNING` (`¬HALT ∧ ¬Master_CLR`), and `STATUS_RESET` (`Master_CLR`).

---

## 2. Binary-to-Decimal Conversion (`BIN8_TO_BCD3`)

`BIN8_TO_BCD3` uses a **256 × 12-bit combinational `ROM`** (`addrWidth=8`, `dataWidth=12`) indexed directly by the 8-bit `OUT_Register` value (`0x00–0xFF`). Each entry stores the 3-digit packed BCD value `((X // 100) << 8) | (((X % 100) // 10) << 4) | (X % 10)`, split into `Hundreds`, `Tens`, and `Units` (4 bits each) for the 3-digit decimal display (`000`–`255` with consistent leading zeros).

---

## 3. Validation Test Results (16 / 16 Passed in Logisim)

| Test | Expected | Observed `OUT_8bit` (Bin / Hex / Dec) | Status |
|---|---|---|---|
| Load `0` | `0` (`00`, `000`) | `0000 0000` / `00` / `000` | **PASS** |
| Load `1` | `1` (`01`, `001`) | `0000 0001` / `01` / `001` | **PASS** |
| Load `10` | `10` (`0A`, `010`) | `0000 1010` / `0A` / `010` | **PASS** |
| Load `26` | `26` (`1A`, `026`) | `0001 1010` / `1A` / `026` | **PASS** |
| Load `31` | `31` (`1F`, `031`) | `0001 1111` / `1F` / `031` | **PASS** |
| Load `99` | `99` (`63`, `099`) | `0110 0011` / `63` / `099` | **PASS** |
| Load `100` | `100` (`64`, `100`) | `0110 0100` / `64` / `100` | **PASS** |
| Load `127` | `127` (`7F`, `127`) | `0111 1111` / `7F` / `127` | **PASS** |
| Load `128` | `128` (`80`, `128`) | `1000 0000` / `80` / `128` | **PASS** |
| Load `150` | `150` (`96`, `150`) | `1001 0110` / `96` / `150` | **PASS** |
| Load `175` | `175` (`AF`, `175`) | `1010 1111` / `AF` / `175` | **PASS** |
| Load `255` | `255` (`FF`, `255`) | `1111 1111` / `FF` / `255` | **PASS** |
| `255 + 1 = 0` | `0` (`00`, `000`) | `0000 0000` / `00` / `000` | **PASS** |
| `0 - 1 = 255` | `255` (`FF`, `255`) | `1111 1111` / `FF` / `255` | **PASS** |
| Multiple `OUT` (`26`, then `26+99=125`) | `125` (`7D`, `125`) | `0111 1101` / `7D` / `125` | **PASS** |
| Retention (`OUT 100`, then `ADD 50`) | `OUT=100`, `ACC=150` | `Dec=100` retained while `ACC=150` (`1001 0110`) | **PASS** |
