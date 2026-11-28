# SAP-1 8-Bit Upgrade Changelog

**Upgraded Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ)  
**Baseline Preserved:** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ) & [FINAL-ACTIVITY-CAO_TESTED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_TESTED.circ)

---

## Summary of Modifications

1. **Subcircuit `Accumulator`:** Upgraded `D_in`, `A_Out`, `Bus_Out`, `Register`, and `Controlled Buffer` from `width="4"` to `width="8"`.
2. **Subcircuit `B_Register`:** Upgraded `D_in`, `B_Out`, and `Register` from `width="4"` to `width="8"`.
3. **New Subcircuit `MAR_Register`:** Created a dedicated 4-bit copy of the original `B_Register` for `MAR` at `(2440,1340)` so 16-word RAM addressing stays 4-bit.
4. **Subcircuit `ALU`:**
   - Upgraded `A`, `B`, `Result`, `XOR Gate`, `Adder`, and `Controlled Buffer` from `width="4"` to `width="8"`.
   - Upgraded `Bit Extender` (`Su` inversion mask) from `out_width="4"` to `out_width="8"`.
   - Replaced the 4-bit `Splitter` + 4-input `NOR Gate` Zero-flag circuit with an 8-bit `Comparator` (`mode="unsigned"`) comparing the 8-bit `Adder` sum against `Constant(0x0, width=8)`.
5. **`main` — 8-Bit `Common_Bus` & Memory Interface:**
   - Removed `Splitter (890,1110)` (`8→4` truncation) and upgraded `Controlled Buffer (950,1090)` to `width="8"` so `RAM` drives all 8 bits onto `Common_Bus`.
   - Added zero-extending `Bit Extender (4→8)` **before** 8-bit `Controlled Buffer`s for `PC` (`Ep` at `y=800, x=1230..1270`) and `IR[3:0]` (`~Ei` at `y=800, x=1640..1680`) so inactive drivers tri-state cleanly (`xxxx xxxx`) without bus contention.
   - Added `Splitter (2280,1340)` (`8→[3:0]`) feeding `MAR_Register (2440,1340)`.
6. **`main` — `OUT_Register` & Probes:**
   - Removed `Splitter (2620,1130)` and `Constant (2590,1150)` (`0x0`); wired `ACC_Out` (`8-bit`) directly to `OUT_Register.D_in` (`8-bit`).
   - Upgraded `ACC_Out`, `B_Reg_Out`, and `Common_Bus_Out` output pins from `width="4"` to `width="8"`.
7. **Test Suite:** Expanded from 24 (4-bit) tests to **45** full 8-bit RAM-loaded tests (`TEST_01`–`TEST_45`) in [ram_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs), all verified in Logisim.
