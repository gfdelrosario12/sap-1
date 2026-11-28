# SAP-1 Binary & Hex Display Debug Report (8-Bit Upgrade)

**Upgraded Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ)

---

## 1. Root Causes Resolved

1. **4-Bit Datapath Truncation (Resolved by 8-Bit Upgrade):** Previously, `Splitter (890,1110)` discarded `RAM[7:4]`, and `Splitter (2620,1130)` + `Constant(0x0)` padded `OUT_Register[7:4]` with zeros. Upgrading `Common_Bus`, `Accumulator`, `B_Register`, and `ALU` to 8 bits and wiring `ACC_Out` directly into `OUT_Register.D_in` delivers all 8 bits (`00–FF`) end-to-end.
2. **LED Pin Orientation:** All 8 LEDs (`D7–D0` at `(3060..3270,1140)`) use `facing="north"` so their input pins connect directly to the `y=1140` wires from `Splitter (3020,1260)`.
3. **RAM Destructive-Read Bug:** `RAM` `str` pin `(690,1150)` is tied to `Constant(0x0)` at `(690,1170)`, preventing reads from overwriting `RAM[MAR]`.
4. **7-Segment Hex Glyphs (`b`, `d`):** Logisim's `Hex Digit Display` renders `0xB` as `b` and `0xD` as `d` (standard 7-segment hex glyphs so `B`/`D` remain distinct from `8`/`0`).

---

## 2. `D7–D0` & Hex Mapping

- `OUT_Register (2680,1160)` → `OUT_8bit (3020,1400)`, `Splitter (3060,1360)` (Left Hex `[7:4]` at `(3100,1320)`, Right Hex `[3:0]` at `(3150,1320)`), and `Splitter (3020,1260)` (`D7` at `(3060,1140)` down to `D0` at `(3270,1140)`).
- Walking-1s (`01, 02, 04, 08, 10, 20, 40, 80`) and bit-pattern tests (`55, AA, FF`) all execute end-to-end through the 8-bit CPU (`TEST_02`, `TEST_06`, `TEST_13`–`TEST_19`) with exact `D7–D0` and 2-digit Hex agreement.
