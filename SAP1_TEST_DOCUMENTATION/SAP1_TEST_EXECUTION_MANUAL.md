# SAP-1 Test Execution Manual

**CPU Circuit:** [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)  
**RAM Loaders:** [ram_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs), [arithmetic_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/arithmetic_programs), [ram_loaders](file:///home/gladwin/Documents/pagaaral/logism%202/SAP1_TEST_DOCUMENTATION/ram_loaders)

---

## 1. Loading & Running in Logisim GUI
1. Open [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ) in Logisim 2.7.1.
2. Disable ticks (**Simulate → Ticks Enabled**, `Ctrl+K` off).
3. Right-click `RAM` → **Load Image...** and select a `.txt` file (or **Edit Contents...** to enter the 16 hex bytes from [SAP1_RAM_TEST_PROGRAMS.md](file:///home/gladwin/Documents/pagaaral/logism%202/SAP1_TEST_DOCUMENTATION/SAP1_RAM_TEST_PROGRAMS.md)).
4. Pulse `Master_CLR` (`1` → `0`) to reset `PC`, `MAR`, `ACC`, and `OUT_Register` to `0`.
5. Enable ticks (`Ctrl+K`) or step (`Ctrl+T`) until `HALT = 1`.
6. Read `OUT_8bit`, `D7–D0` LEDs, and the 2-digit Hex display; inspect `ALU_Zero` and `ALU_Cout` during `T6` of `ADD`/`SUB`.

## 2. Reproducing via Headless CLI
```bash
logisim -load "ALU_Implementation/tests/arithmetic_programs/ARITH_01_26_12_7_eq_31.txt" -tty table "ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ"
```
*(Terminate after ~2 seconds or run with a timeout because `HLT` stops `Master_CLK` rather than exiting `-tty`.)*
