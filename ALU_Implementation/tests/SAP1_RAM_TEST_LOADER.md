# SAP-1 RAM Test Loader Guide

**8-Bit CPU Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ)  
**Arithmetic Programs Folder:** [arithmetic_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs)  
**Test Reference:** [SAP1_RAM_ARITHMETIC_TESTS.md](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/SAP1_RAM_ARITHMETIC_TESTS.md)

---

## Option A — Load `.txt` File Directly (Fastest)
1. Open [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ) in Logisim 2.7.1.
2. Ensure **Ticks Enabled** (`Ctrl+K`) is off.
3. Right-click `RAM` → **Load Image...** and select any `ARITH_*.txt` file from [arithmetic_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs).
4. Pulse `Master_CLR` (`1` → `0`) so `PC = 0000`, `MAR = 0000`, `ACC = 0000 0000`, `OUT_8bit = 0000 0000`.
5. Enable **Ticks Enabled** (`Ctrl+K`) (or step manually with `Ctrl+T`) until `HLT` (`40`) stops the clock (`HALT = 1`).
6. Compare `OUT_8bit`, `D7–D0` LEDs, and the 2-digit Hex display against [SAP1_RAM_ARITHMETIC_TESTS.md](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/SAP1_RAM_ARITHMETIC_TESTS.md).

## Option B — Enter Hex Manually in RAM Editor
1. Right-click `RAM` → **Edit Contents...**.
2. Enter the fixed program bytes at addresses `0–4`:
   - `0`: `BD`, `1`: `5E`, `2`: `7F`, `3`: `00`, `4`: `40`
3. Enter your 3 operands at `D`, `E`, `F` (e.g., `1A`, `0C`, `07` for `26 + 12 - 7 = 31`).
4. Close the RAM editor, pulse `Master_CLR` (`1` → `0`), and run ticks (`Ctrl+K`).

## Option C — Headless CLI Verification
```bash
logisim -load "ALU_Implementation/tests/arithmetic_programs/ARITH_01_26_12_7_eq_31.txt" -tty table "ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ"
```
*(Terminate after ~2 seconds or run with a timeout because `HLT` freezes the clock rather than exiting `-tty`.)*
