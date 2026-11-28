# SAP-1 Changelog (4-Bit Verified → 8-Bit Completed)

**Final Circuit:** [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)  
**Preserved Verified Source:** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)

---

1. **Fixed Destructive RAM Read & LED Orientation (`FINAL-ACTIVITY-CAO_TESTED.circ`):**
   - Tied floating `RAM` `str` pin `(690,1150)` to `Constant(0x0)` at `(690,1170)` so reads never overwrite `RAM[MAR]`.
   - Set `D7–D0` `LED`s to `facing="north"` so input pins align with `y=1140` splitter wires.
2. **Full 8-Bit Datapath Upgrade (`FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ`):**
   - Upgraded `Accumulator`, `B_Register`, `ALU`, `Common_Bus`, `RAM` `Controlled Buffer (950,1090)`, and probes (`ACC_Out`, `B_Reg_Out`, `Common_Bus_Out`) from 4-bit to **8-bit**.
   - Created dedicated 4-bit `MAR_Register` + `Splitter (2280,1340)` (`8→[3:0]`) to keep 16-word RAM addressing at 4 bits.
   - Added zero-extending `Bit Extender (4→8)` + 8-bit `Controlled Buffer`s for `PC` (`Ep`) and `IR[3:0]` (`~Ei`) to eliminate tri-state contention.
   - Replaced 4-bit `Zero` NOR logic in `ALU` with an 8-bit `Comparator` (`= 0x00`).
   - Connected `ACC_Out` (`8-bit`) directly to `OUT_Register.D_in` (`8-bit`), removing the `0x0` upper-nibble padding.
3. **Presentation Polish (`FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ`):**
   - Added bold section headers (`PROGRAM COUNTER (4-BIT)`, `MEMORY (16x8 RAM)`, `INSTRUCTION REGISTER (8-BIT)`, `CONTROL UNIT & RING COUNTER (T1-T6)`, `8-BIT COMMON BUS`, `DATAPATH: ACC & B REG (8-BIT)`, `MAR (4-BIT)`, `8-BIT ALU & FLAGS`, `8-BIT OUTPUT REG`, and `8-BIT OUTPUT: BINARY (D7..D0) & HEX DISPLAY`) without altering any verified electrical connections.
   - Re-verified all Section 5 arithmetic, overflow, underflow, and direct-load tests in Logisim.
