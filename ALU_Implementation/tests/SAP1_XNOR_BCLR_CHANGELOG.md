# SAP-1 `XNOR` & `BCLR` Changelog

**Extended Circuit:** [FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ)  
**Base Circuit (Preserved):** [FINAL-ACTIVITY-CAO_8BIT_OUTPUT_MONITOR_FINAL.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_OUTPUT_MONITOR_FINAL.circ)

---

1. **Instruction Decoder (`main`, `x=1510..1950`):**
   - Extended `I7, ~I6, ~I5, I4, ~I4` rails to `y=680`.
   - Added `XNOR` (`1001`, `0x9`) decoder `AND Gate (1840,590)` + `Pin XNOR (1930,590)` + `Tunnel SIG_XNOR`.
   - Added `BCLR` (`1000`, `0x8`) decoder `AND Gate (1840,660)` + `Pin BCLR (1930,660)` + `Tunnel SIG_BCLR`.
2. **ALU Subcircuit (`ALU`):**
   - Added south-edge control pins `Op_XNOR (100,480)` and `Op_BCLR (140,480)` (and corresponding `<circ-port>` entries in `<appear>` at `(2640,1080)` and `(2660,1080)` in `main`).
   - Added 8-bit `XNOR Gate (340,340)` fed by `Tunnel ALU_A` and `Tunnel ALU_B`.
   - Added `Splitter (180,440)` (`8→[3:0]`), `16 × 8-bit` `ROM (340,430)` (`FE FD FB F7 EF DF BF 7F FF...`), and 8-bit `AND Gate (400,420)` for `BCLR`.
   - Added cascaded 2:1 `Multiplexer`s (`m1` at `(410,180)` selecting `Adder` vs `XNOR`; `m2` at `(440,190)` selecting `m1` vs `BCLR`) feeding `Controlled Buffer (460,170)` (`Result`) and `Comparator (500,230)` (`Zero`).
3. **Control Matrix Extension (`main`, `x=3100..3430, y=180..420`):**
   - Added `SIG_T4`, `SIG_T5`, `SIG_T6` taps on `ring-counter` rails.
   - Added non-destructive `RAW_*` → `FIN_*` overrides on `~Lm`, `~CE`, `~Ei`, `~La`, `Eu`, and `~Lb` to sequence `XNOR` (`T4: ~Ei,~Lm`; `T5: ~CE,~Lb`; `T6: Eu,~La`) and `BCLR` (`T4: ~Ei,~Lb`; `T6: Eu,~La`).
   - Rerouted `Su` wire (`y=1080` → `y=1100`) to clear `Op_XNOR`/`Op_BCLR` south pins.
4. **Verification:** Created 24 RAM programs in [xnor_bclr_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/xnor_bclr_programs); all **24 / 24** passed in Logisim with `0` errors.
5. **Direct Physical Wiring Update (No Tunnels on `XNOR & BCLR CONTROL EXTENSION`):** Replaced all 37 `SIG_*`, `RAW_*`, and `FIN_*` tunnels (`T4`–`T6`, `XNOR`/`BCLR` Decoder → ALU & Extension, and `~Lm`/`~CE`/`~Ei`/`~La`/`Eu`/`~Lb` overrides) with 112 collision-free physical wire segments. Backup saved at `ALU_Implementation/backups/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR_pre_wired_ext.circ`.
