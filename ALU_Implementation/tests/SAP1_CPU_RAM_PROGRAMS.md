# SAP-1 CPU Ready-to-Load RAM Programs

Use these programs with **[FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)**.  
Opcodes: `LDA = B`, `ADD = 5`, `SUB = 7`, `OUT = 0`, `HLT = 4`.

You can either type the hex bytes into RAM (`Edit Contents...`) or save a `.txt` file with `v2.0 raw` and use **`Load Image...`** in Logisim's RAM right-click menu.

---

### Test 1 & 2: Load & Output (`LDA 9 → OUT → HLT`, Expected = `6`)
```text
v2.0 raw
B9 00 40 00 00 00 00 00 00 06
```

### Test 3: Basic Addition (`3 + 2 = 5`)
```text
v2.0 raw
B9 5A 00 40 00 00 00 00 00 03 02
```

### Test 4: Basic Subtraction (`7 - 3 = 4`)
```text
v2.0 raw
B9 7A 00 40 00 00 00 00 00 07 03
```

### Test 5: Repeated Arithmetic (`5 + 3 - 2 + 4 = 10 / A`)
```text
v2.0 raw
B9 5A 7B 5C 00 40 00 00 00 05 03 02 04
```

### Test 6: Addition Overflow (`15 + 1 = 0`)
```text
v2.0 raw
B9 5A 00 40 00 00 00 00 00 0F 01
```

### Test 7: Zero Result (`5 - 5 = 0`)
```text
v2.0 raw
B9 7A 00 40 00 00 00 00 00 05 05
```

### Test 8: Negative Subtraction (`3 - 5 = 14 / E`)
```text
v2.0 raw
B9 7A 00 40 00 00 00 00 00 03 05
```

### Test 10: Consecutive Output Updates (`3 → 5`)
```text
v2.0 raw
B9 00 5A 00 40 00 00 00 00 03 02
```

### Test 12: Halt Behavior (Stops Before Address `3` `BA`)
```text
v2.0 raw
B9 00 40 BA 00 00 00 00 00 06 09
```
