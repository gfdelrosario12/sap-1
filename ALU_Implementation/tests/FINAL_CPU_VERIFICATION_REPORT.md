# Final SAP-1 CPU Verification Report

**Verified Circuit:** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)  
**Pre-Verification Backup:** [FINAL-ACTIVITY-CAO_ALU_INTEGRATED_pre_verify.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/backups/FINAL-ACTIVITY-CAO_ALU_INTEGRATED_pre_verify.circ)  
**Simulator:** Logisim 2.7.1 (`logisim -load <prog> -tty table`)

---

## A. Wiring Inspection

1. **Red Wires (`E`) Found:** **0** red wires across all 11 circuits (`main` and all 10 subcircuits) in both structural BFS inspection and full-CPU Logisim 2.7.1 simulations (`E_rows = 0` in every test).
   - *Note on earlier red wires:* The red wires previously observed during early testing were caused by (a) collinear/crossing wire overlaps in the initial manual routing and (b) transient states when editing while simulation was active. Logisim GUI's wire merge (172 → 133 wires in `main`) and the collision-free routing in `v07` eliminated all overlaps.
2. **Moved Wires & Labels Audit:**
   - `Master_CLK` was moved from `(2060,1000)` to `(1930,1000)` and `Master_CLR` was moved from `(2060,1100)` to `(1930,1100)`—both remain electrically connected to their intended nets.
   - BFS connectivity check from `Master_CLR` `(1930,1100)` confirmed active electrical paths to `PC_CLR` `(120,460)`, `IR_CLR` `(930,1460)`, `ACC_CLR` `(2380,1050)`, `B_CLR` `(2380,1170)`, `OUT_CLR` `(2620,1190)`, and `MAR_CLR` `(2380,1370)`.
   - Control Matrix short-circuit BFS check confirmed **0** unintended shorts among all 13 control signals (`Cp`, `Ep`, `~Lm`, `~CE`, `~Li`, `~Ei`, `~La`, `Ea`, `Su`, `Eu`, `~Lb`, `~Lo`, `HALT`).
3. **Tunnels & Geometry:** **0** `Tunnel` components remain in `main` (all connections use visible physical wires); **0** diagonal wires across all circuits.
4. **Bit-Width & Bus Contention:** All 4-bit bus drivers (`PC`, `RAM[3:0]`, `IR[3:0]`, `Accumulator`, `ALU`) are tri-stated by mutually exclusive enables (`Ep`, `~CE`, `~Ei`, `Ea`, `Eu`); **0** bus contention observed.

---

## B. Integration Verification

- **Accumulator (`Accumulator`):** Instantiated in `main`; `D_in` connected to 4-bit `Common_Bus`, `A_Out` connected to `ALU → A`, `Bus_Out` tri-stated by `Ea` onto `Common_Bus`, `~La` active-low load, `CLK_N` falling-edge synchronized, `CLR` connected to `Master_CLR`.
- **B Register (`B_Register`):** `D_in` connected to `Common_Bus`, `B_Out` connected to `ALU → B`, `~Lb` active-low load, `CLK_N` and `CLR` connected.
- **ALU (`ALU`):** Receives `A_Out` and `B_Out`, selects ADD (`Su=0`) or SUB (`Su=1`), outputs 4-bit `Result` onto `Common_Bus` through `Controlled Buffer` (`Eu`), plus `ALU_Zero` and `ALU_Cout`.
- **Common Bus:** 4-bit bus cleanly shared by `PC`, `RAM[3:0]`, `IR[3:0]`, `Accumulator`, `B_Register`, `MAR_Reg`, `ALU`, and `OUT_Register`.
- **OUT Register & Hex Digit Display (`OUT_Register`):** Latches `Common_Bus` on `CLK_N ↑` when `~Lo = 0`, driving `OUT_Display` and the `Hex Digit Display`.
- **Control Matrix & Instruction Decoder:** Decodes `LDA` (`0xB`), `ADD` (`0x5`), `SUB` (`0x7`), `OUT` (`0x0`), `HLT` (`0x4`) and generates `T1`–`T6` control signals with correct polarities.
- **PC, MAR, RAM, Ring Counter:** Verified fetch (`T1`–`T3`), execute (`T4`–`T6`), PC increment, MAR addressing, and RAM read (`~CE = 0`).

---

## C. Test Results

All tests below were **actually simulated** in Logisim 2.7.1 using `FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ` (with `Test J` verified via `/tmp/test_reset2.circ` holding `Master_CLR = 1` and `Test I` verified within `Test E`).

| Test | Expected | Actual | Status |
|---|---|---|---|
| **Test A:** RAM to Accumulator (`LDA 9`, `RAM[9]=06`) | `ACC = 6` (`0110`) | `OUT_Display = 0110`, `E_rows = 0` (`35` lines) | **PASS** (Simulated) |
| **Test B:** OUT (`LDA 9 → OUT → HLT`) | `OUT_Display = 0110` (`6`) | `OUT_Display = 0110`, `E_rows = 0` (`35` lines) | **PASS** (Simulated) |
| **Test C:** ADD (`3 + 2`) | `5` (`0101`) | `OUT_Display = 0101`, `B_Reg = 0010`, `E_rows = 0` (`49` lines) | **PASS** (Simulated) |
| **Test D:** SUB (`7 - 3`) | `4` (`0100`) | `OUT_Display = 0100`, `B_Reg = 0011`, `E_rows = 0` (`49` lines) | **PASS** (Simulated) |
| **Test E:** Repeated arithmetic (`5 + 3 - 2 + 4`) | `10` (`1010`) | `OUT_Display = 1010`, `B_Reg = 0100`, `E_rows = 0` (`77` lines) | **PASS** (Simulated) |
| **Test F:** Overflow (`15 + 1`) | `0` (`0000`) | `OUT_Display = 0000`, `B_Reg = 0001`, `E_rows = 0` (`49` lines) | **PASS** (Simulated) |
| **Test G:** Zero result (`5 - 5`) | `0` (`0000`) | `OUT_Display = 0000`, `B_Reg = 0101`, `E_rows = 0` (`49` lines) | **PASS** (Simulated) |
| **Test H:** Negative subtraction (`3 - 5`) | `14` (`1110`) | `OUT_Display = 1110`, `B_Reg = 0101`, `E_rows = 0` (`49` lines) | **PASS** (Simulated) |
| **Test I:** Register retention | Values retained when `~La/~Lb/~Lo = 1` | `ACC`, `B_Reg`, `OUT_Reg` retain values across consecutive instructions in Test E | **PASS** (Simulated) |
| **Test J:** Reset recovery (`Master_CLR = 1`) | Registers clear to `0000` | `OUT_Display = 0000`, `B_Reg = 0000`, `MAR = 0000` (`Master_CLR` connected to all 6 register clears) | **PASS** (Simulated) |
| **Test K:** Halt (`B9 00 40 BA ...`) | Stops before executing `BA` | `OUT_Display = 0110` (`6`), `B_Reg = 0000`, halted at `35` lines | **PASS** (Simulated) |

---

## D. Final Deliverables, Modifications & Limitations

- **Final Verified Circuit:** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)
- **Modifications:** No circuit logic changes were required after your wire/label repositioning because all electrical connections, bit widths, and zero-short invariants passed inspection.
- **Remaining Limitation:** The original `ring-counter` subcircuit has no `CLR` pin; after pulsing `Master_CLR = 1` mid-instruction, it completes its remaining T-states before `NOR(T1..T6)` re-seeds `T1`.
- **Manual Repeat Procedure:** Open `FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ` in Logisim 2.7.1, load any hex program from Section C into RAM (`Edit Contents...`), pulse `Master_CLR` `1 → 0`, and press `Ctrl+K` (or `Ctrl+T`) to run until `HLT` (`40`).
