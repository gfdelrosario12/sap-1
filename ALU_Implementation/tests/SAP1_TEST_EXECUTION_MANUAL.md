# SAP-1 8-Bit Test Execution Manual (Logisim 2.7.1)

**Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ)  
**RAM Loader Files:** [ram_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs) (`TEST_01`–`TEST_45`)

---

## 1. Opening & Loading a RAM Program
1. Open [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ) in Logisim 2.7.1 (`main` circuit).
2. Confirm **Simulate → Simulation Enabled** (`Ctrl+E`) is checked and **Ticks Enabled** (`Ctrl+K`) is off while loading.
3. Right-click `RAM` → **Load Image...** and select any `TEST_*.txt` file from [ram_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs).

## 2. Resetting & Running
1. Pulse `Master_CLR` to `1` and back to `0` (`PC=0000`, `MAR=0000`, `ACC=0000 0000`, `OUT_8bit=0000 0000`).
2. Enable **Simulate → Ticks Enabled** (`Ctrl+K`) or single-step with `Ctrl+T` until `HLT` (`40`) stops the clock (`HALT = 1`).

## 3. Observing Outputs & Flags
- **Registers:** Inspect `ACC_Out` (8-bit), `B_Reg_Out` (8-bit), `Common_Bus_Out` (8-bit), `PC Output` (4-bit), and `MAR_Out` (4-bit).
- **Displays:** Verify `OUT_8bit`, the `D7–D0` LEDs, and the 2-digit `Hex Digit Display` all agree (`00–FF`).
- **Flags (`ALU_Zero`, `ALU_Cout`):** Observe during `T6` of `ADD`/`SUB` (before `ACC` latches on the next instruction):
  - `ALU_Zero = 1` when the 8-bit ALU result is `0000 0000`.
  - `ALU_Cout = 1` on `ADD` overflow (`sum ≥ 256`), and on `SUB` when `A ≥ B` (no borrow); `ALU_Cout = 0` on `SUB` when `A < B` (borrow/underflow).

## 4. Headless CLI Verification
```bash
logisim -load "ALU_Implementation/tests/ram_programs/TEST_23_ADD3_40_50_60_150.txt" -tty table "ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ"
```
*(Terminate after ~2 seconds or run with a timeout because `HLT` freezes the CPU clock rather than exiting `-tty`.)*
