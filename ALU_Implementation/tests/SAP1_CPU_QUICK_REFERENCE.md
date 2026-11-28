# SAP-1 CPU Quick Reference & Troubleshooting Guide

**Circuit:** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)

---

## 1. Visual Data Paths

1. **RAM to Accumulator (`LDA`):**  
   `RAM[MAR_Addr] → Controlled Buffer (NOT ~CE) → Common_Bus → Accumulator (D_in, ~La=0)`
2. **Accumulator to ALU:**  
   `Accumulator (A_Out) → ALU (A)`
3. **B Register to ALU:**  
   `B_Register (B_Out) → ALU (B)`
4. **ALU to Accumulator (`ADD` / `SUB` at `T6`):**  
   `ALU (Result, Eu=1) → Common_Bus → Accumulator (D_in, ~La=0)`
5. **Accumulator to Display (`OUT` at `T4`):**  
   `Accumulator (Bus_Out, Ea=1) → Common_Bus → OUT_Register (D_in, ~Lo=0) → OUT_Display & Hex Digit Display`

---

## 2. Control Signal Polarities

| Signal | Polarity | Active Meaning |
|---|---|---|
| `Cp` | Active-High (`1`) | Increment `PC` on falling `Master_CLK` |
| `Ep` | Active-High (`1`) | `PC` drives `Common_Bus` |
| `~Lm` | Active-Low (`0`) | `MAR_Reg` loads `Common_Bus` on `CLK_N ↑` |
| `~CE` | Active-Low (`0`) | `RAM` outputs `mem[MAR_Addr]` onto `Common_Bus` |
| `~Li` | Active-Low (`0`) | `IR` loads 8-bit `RAM` data on `CLK_N ↑` |
| `~Ei` | Active-Low (`0`) | `IR` drives lower 4 bits onto `Common_Bus` |
| `~La` | Active-Low (`0`) | `Accumulator` loads `Common_Bus` on `CLK_N ↑` |
| `Ea` | Active-High (`1`) | `Accumulator` drives `Common_Bus` |
| `Su` | Active-High (`1`) | `0` = `ADD` (`A + B`), `1` = `SUB` (`A - B`) |
| `Eu` | Active-High (`1`) | `ALU` drives `Common_Bus` |
| `~Lb` | Active-Low (`0`) | `B_Register` loads `Common_Bus` on `CLK_N ↑` |
| `~Lo` | Active-Low (`0`) | `OUT_Register` loads `Common_Bus` on `CLK_N ↑` |
| `HALT` | Active-High (`1`) | Freezes `CLK` (`CLK = Master_CLK AND NOT HALT`) |

---

## 3. Recommended Probe Points in Logisim
These probes are already built into the right side of the Datapath in `FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ`:
- **`ACC_Out`** (4-bit), **`B_Reg_Out`** (4-bit), **`Common_Bus_Out`** (4-bit), **`OUT_Display`** (4-bit), **`ALU_Zero`** (1-bit), **`ALU_Cout`** (1-bit), plus **`Hex Digit Display`**.

---

## 4. Troubleshooting Table

| Observation | Possible Problem | What to Inspect |
|---|---|---|
| `PC` does not increment | `HALT = 1`, `Master_CLR = 1`, or `Cp = 0` | Check `Master_CLR` is `0`, `HALT` is `0`, and `Cp` pulses `1` at `T2` |
| `MAR` remains unchanged | `~Lm` stays `1` or `CLK_N` missing | Check `~Lm = 0` at `T1` and `T4`, and `CLK_N` toggles |
| `RAM` outputs `00` | Wrong address or RAM not loaded | Verify `Edit Contents...` has your hex bytes and `MAR_Reg` holds the right address |
| `Accumulator` stays `0` | Wrong opcode (`LDA` is `B`, not `0`!) or `~La = 1` | Check `IR` upper nibble is `1011` (`B`) and `~La = 0` at `T5` (`LDA`) or `T6` (`ADD`/`SUB`) |
| `B_Register` stays `0` | `~Lb` stays `1` or operand address empty | Check `~Lb = 0` at `T5` of `ADD`/`SUB` and `RAM[addr]` is non-zero |
| `ALU` gives wrong result | `Su` polarity or wrong `A`/`B` | Check `Su = 0` for `ADD`, `Su = 1` for `SUB`, and `ACC_Out` / `B_Reg_Out` |
| `Common_Bus_Out` is red (`E`) | Two bus drivers active at once | Check `Ep`, `~CE`, `~Ei`, `Ea`, `Eu` — only one should be active |
| `OUT_Display` stays `0` | `OUT` opcode (`00`) not executed | Check `Ea = 1` and `~Lo = 0` at `T4` of `OUT` (`00`) |
| `Hex Digit Display` blank | Disconnected `OUT_Val` wire | Check wire from `OUT_Register` `(2720,1160)` to `Hex Digit Display` `(2880,1180)` |

### How to Distinguish a Wrong RAM Value from a Wiring Problem
- **Wrong RAM Value:** `RAM Bus` shows `0000 0000` (or the wrong byte) during `T3` or `T5` when `MAR_Reg` has the correct address and `~CE = 0`.
- **Wiring Problem:** `RAM Bus` shows the *correct* byte, but `Common_Bus_Out`, `IR`, `Accumulator`, or `B_Register` does not receive it when its load signal (`~Li`, `~La`, `~Lb`) is `0`.
