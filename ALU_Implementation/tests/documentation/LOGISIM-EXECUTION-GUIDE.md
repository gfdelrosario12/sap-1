# Logisim Execution & Verification Guide

## 1. Target Circuit

All SAP-1 RAM programs in this test suite run on:
- [`ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ`](../../FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ)

Standalone component testbenches are also provided under `ALU_Implementation/tests/`:
- [`ALU_Testbench.circ`](../ALU_Testbench.circ)
- [`CPU_ALU_Bus_Test.circ`](../CPU_ALU_Bus_Test.circ)
- [`OUT_Register_8bit_Test.circ`](../OUT_Register_8bit_Test.circ)

## 2. Executing a Test in Logisim GUI

1. Open `ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ` in Logisim.
2. Locate the `RAM` component (`16 × 8`). Right-click -> **Load Image...** and select any `.txt` file (`v2.0 raw` format), or use **Edit Contents...** to enter hex bytes manually (see [`RAM-MEMORY-REFERENCE.md`](RAM-MEMORY-REFERENCE.md) Section 5 for how to construct and encode RAM images).
3. Click **Reset** (or **Simulate -> Reset Simulation**, `Ctrl+R`) to initialize `PC=0`, `MAR=0`, `IR=0`, `ACC=0`, `B=0`, `OUT=0`, and ring counter `T1`.
4. Run the simulation:
   - **Auto-run:** **Simulate -> Ticks Enabled** (`Ctrl+K`).
   - **Single-step:** **Simulate -> Tick Once** (`Ctrl+T`) to observe `T1`–`T6` micro-steps.
5. Wait until `HLT` (`0x40`) stops the clock, then inspect the **Output Monitoring** section:
   - **Binary LEDs (`D7–D0`)**
   - **2-Digit Hex Display** (note `B -> b`, `D -> d`)
   - **3-Digit Decimal Display (`000–255`)**
   - **Live Registers (`ACC`, `B_Reg`, `PC`, `MAR`, `IR`)** and **Flags (`ALU_Zero`, `ALU_Cout`, `FLAG_BORROW`)**

## 3. Executing Tests via Logisim CLI (Headless)

Run any RAM program from the workspace root:
```bash
logisim -load "ALU_Implementation/tests/arithmetic/addition/ADD-LOW-001.txt" -tty table ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ
```

To verify a standalone `.circ` testbench:
```bash
logisim -tty table ALU_Implementation/tests/OUT_Register_8bit_Test.circ
```

In `-tty table` output, verify that:
1. No `E` (error) or `X` (unknown) bus states appear in data columns.
2. The final row's `OUT_8bit` (`col 38`), `ACC` (`col 26`), and `DEC` (`cols 31–33`) match expected values.
3. The `T6` row of the final ALU instruction has the expected `ALU_Zero` (`col 22`) and `ALU_Cout` (`col 23`).
