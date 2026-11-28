# SAP-1 4-Bit ALU Architecture, Wiring & Beginner's Guide

**Final Working Circuit:** [FINAL-ACTIVITY-CAO_ALU.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU.circ)  
**Original Authoritative Circuit (Unmodified):** [FINAL-ACTIVITY-CAO.circ](file:///home/gladwin/Documents/pagaaral/logism%202/FINAL-ACTIVITY-CAO.circ)

---

## 1. Existing CPU Architecture Summary

Inspection of `FINAL-ACTIVITY-CAO.circ` revealed the following subcircuits and blocks:
- **Existing subcircuits:** `half adder`, `Input and MAR`, `tryhalfadder`, `main`, `RAM`, `ring-counter`, `instruction-decoder`.
- **Blocks present in `main`:**
  - **Program Counter (PC):** 4-bit (`PC Output` pin, `Cp`, `Ep`, `CLK`, `CLR`).
  - **MAR:** 4-bit (`To RAM` pin, `Lm`).
  - **RAM:** 8-bit data (`Data` in, `Bus` out, `~CE` active-low enable).
  - **Instruction Register (IR):** 8-bit (`~Li` active-low load, `~Ei` active-low output enable, `To Controller` 4-bit, `To Bus` 4-bit).
  - **Instruction Decoder:** Combinational logic producing `LDA`, `ADD`, `SUB`, `OUT`, `HLT` from `I7..I4`.
  - **Control Matrix + Ring Counter:** Generates all 13 SAP-1 control signals as output pins (`Cp`, `Ep`, `~Lm`, `~CE`, `~Li`, `~Ei`, `~La`, `Ea`, `Su`, `Eu`, `~Lb`, `~Lo`, `HALT`).
- **What was missing:** `FINAL-ACTIVITY-CAO.circ` did **not** yet contain an `Accumulator`, `B_Register`, `ALU`, or a wired 4-bit `Common_Bus` connecting them.

### Integration Strategy
1. Created three dedicated, modular subcircuits:
   - **`ALU`** (4-bit Adder/Subtractor with `Controlled Buffer` output enable, plus `Zero` and `Cout` flags).
   - **`Accumulator`** (4-bit `Register` with active-low `~La` load, `CLK`, `CLR`, always-on `A_Out` to ALU, and tri-stated `Bus_Out` controlled by `Ea`).
   - **`B_Register`** (4-bit `Register` with active-low `~Lb` load, `CLK`, `CLR`, and always-on `B_Out` to ALU).
2. Left all existing PC, MAR, RAM, IR, Instruction Decoder, and Control Matrix components in `main` untouched.
3. Tapped `~La`, `Ea`, `Su`, `Eu`, `~Lb`, and `CLK` from the Control Matrix using Logisim `Tunnel`s and placed the integrated `Accumulator`, `B_Register`, `ALU`, and 4-bit `Common_Bus` cleanly below the Control Matrix.

---

## 2. Verified Signal & Wiring Mapping

| Signal / Connection | Exact Path (`Component A → Pin A → Component B → Pin B`) | Bit Width | Polarity |
|---|---|---|---|
| **Accumulator → ALU A** | `Accumulator → A_Out → ALU → A` | 4-bit | Data |
| **B Register → ALU B** | `B_Register → B_Out → ALU → B` | 4-bit | Data |
| **Subtract Control** | `Control Matrix → Su → ALU → Su` | 1-bit | Active-High (`0`=ADD, `1`=SUB) |
| **ALU Output Enable** | `Control Matrix → Eu → ALU → Eu` | 1-bit | Active-High (`1`=Drive Bus, `0`=Hi-Z) |
| **ALU → Common Bus** | `ALU → Result → Common_Bus` | 4-bit | Tri-stated by `Eu` |
| **Common Bus → Accumulator** | `Common_Bus → Accumulator → D_in` | 4-bit | Loaded on `CLK ↑` when `~La = 0` |
| **Accumulator → Common Bus** | `Accumulator → Bus_Out → Common_Bus` | 4-bit | Tri-stated by `Ea` |
| **Accumulator Load** | `Control Matrix → ~La → Accumulator → ~La` | 1-bit | Active-Low (`0`=Load, `1`=Hold) |
| **Accumulator Output Enable** | `Control Matrix → Ea → Accumulator → Ea` | 1-bit | Active-High (`1`=Drive Bus, `0`=Hi-Z) |
| **Common Bus → B Register** | `Common_Bus → B_Register → D_in` | 4-bit | Loaded on `CLK ↑` when `~Lb = 0` |
| **B Register Load** | `Control Matrix → ~Lb → B_Register → ~Lb` | 1-bit | Active-Low (`0`=Load, `1`=Hold) |
| **Clock** | `Ring Counter → CLK → Accumulator → CLK` and `B_Register → CLK` | 1-bit | Rising-Edge |
| **Clear** | `CLR_ALU → Accumulator → CLR` and `B_Register → CLR` | 1-bit | Active-High (`1`=Reset to 0) |

---

## 3. Beginner-Friendly Step-by-Step Guide (How It Works & How to Test in Logisim)

### How the 4-Bit ALU Subcircuit Works
1. **Open `ALU`:** Double-click `ALU` in the left Explorer pane of Logisim 2.7.1.
2. **Inputs:** `A` (4-bit), `B` (4-bit), `Su` (1-bit), `Eu` (1-bit).
3. **Subtraction via Two's Complement:**
   - A `Bit Extender` (`In Width = 1`, `Out Width = 4`, `Type = Sign`) turns `Su` into `0000` (when `Su = 0`) or `1111` (when `Su = 1`).
   - A 4-bit `XOR Gate` computes `B XOR {Su,Su,Su,Su}` (which is `B` for ADD, or `~B` for SUB).
   - A 4-bit `Adder` receives `A`, the XOR output, and `Cin = Su`:
     - When `Su = 0`: `A + B + 0 = A + B`.
     - When `Su = 1`: `A + ~B + 1 = A - B`.
4. **Tri-State Bus Output:**
   - The 4-bit `Adder` sum goes into a 4-bit `Controlled Buffer` whose enable pin is `Eu`.
   - When `Eu = 1`, `Result` drives the `Common_Bus`. When `Eu = 0`, `Result` is High-Impedance (`xxxx`, blue wire in Logisim) so other devices can use the bus safely.
5. **Flags:** A 4-bit `Splitter` + 4-input `NOR Gate` produces `Zero = 1` when the sum is `0000`, and `Adder.Cout` drives `Cout`.

### How to Test the Integrated ALU Yourself in `main`
1. Open [FINAL-ACTIVITY-CAO_ALU.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU.circ) in Logisim 2.7.1.
2. Scroll down below the Control Matrix to the section labeled **`4-BIT ALU, ACCUMULATOR, B REGISTER & COMMON BUS INTEGRATION`**.
3. Select the **Poke Tool** (hand icon) in the toolbar.
4. To test **loading `A` and `B` and running `ADD` / `SUB`:**
   - Set `CLR_ALU = 1`, pulse `CLK` (at top-left of Ring Counter) `0 → 1 → 0`, then set `CLR_ALU = 0`. Both `ACC_Out` and `B_Reg_Out` are `0000`.
   - Set `Bus_In = 0111` (7) and `Load_Bus_In = 1`. Observe `Common_Bus_Out = 0111`.
   - While `~La = 0`, pulse `CLK` `0 → 1 → 0` to load `7` into `Accumulator` (`ACC_Out = 0111`).
   - Set `Bus_In = 0010` (2). While `~Lb = 0` (and `~La = 1` so `Accumulator` holds `7`), pulse `CLK` `0 → 1 → 0` to load `2` into `B_Register` (`B_Reg_Out = 0010`).
   - Set `Load_Bus_In = 0` (so `Bus_In` stops driving the bus — no contention!).
   - With `Eu = 1` and `Su = 0` (ADD), observe `Common_Bus_Out = 1001` (9).
   - Toggle `Su = 1` (SUB) with `Eu = 1`, and observe `Common_Bus_Out = 0101` (5).
   - Note: In normal CPU operation, `~La`, `Ea`, `Su`, `Eu`, and `~Lb` are driven automatically by the Control Matrix.
