# SAP-1 Test Cases (76 Cases)

**CPU:** [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)  
**Initial Conditions (All Tests):** `Master_CLR` pulsed `1 → 0` (`PC=0000`, `MAR=0000`, `ACC=0000 0000`, `OUT_8bit=0000 0000`), RAM loaded with the test image, run until `HLT` (`40`).

| Test ID | Source File | Expected `ACC` (Dec, Hex) | Expected `OUT_8bit` (Bin, Hex) | Expected `T6` Flags (`Z`, `C`) | Pass Criteria |
|---|---|---|---|---|---|
| **TC-01** | `TEST_01_LDA_0.txt` | `0` (`00`) | `0000 0000` (`00`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-02** | `TEST_02_LDA_1.txt` | `1` (`01`) | `0000 0001` (`01`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-03** | `TEST_03_LDA_5.txt` | `5` (`05`) | `0000 0101` (`05`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-04** | `TEST_04_LDA_10.txt` | `10` (`0A`) | `0000 1010` (`0A`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-05** | `TEST_05_LDA_15.txt` | `15` (`0F`) | `0000 1111` (`0F`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-06** | `TEST_06_LDA_16.txt` | `16` (`10`) | `0001 0000` (`10`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-07** | `TEST_07_LDA_40.txt` | `40` (`28`) | `0010 1000` (`28`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-08** | `TEST_08_LDA_50.txt` | `50` (`32`) | `0011 0010` (`32`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-09** | `TEST_09_LDA_60.txt` | `60` (`3C`) | `0011 1100` (`3C`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-10** | `TEST_10_LDA_100.txt` | `100` (`64`) | `0110 0100` (`64`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-11** | `TEST_11_LDA_150.txt` | `150` (`96`) | `1001 0110` (`96`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-12** | `TEST_12_LDA_200.txt` | `200` (`C8`) | `1100 1000` (`C8`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-13** | `TEST_13_BIT_D1_02.txt` | `2` (`02`) | `0000 0010` (`02`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-14** | `TEST_14_BIT_D2_04.txt` | `4` (`04`) | `0000 0100` (`04`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-15** | `TEST_15_BIT_D3_08.txt` | `8` (`08`) | `0000 1000` (`08`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-16** | `TEST_16_BIT_D5_20.txt` | `32` (`20`) | `0010 0000` (`20`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-17** | `TEST_17_BIT_D6_40.txt` | `64` (`40`) | `0100 0000` (`40`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-18** | `TEST_18_BIT_D7_80.txt` | `128` (`80`) | `1000 0000` (`80`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-19** | `TEST_19_BIT_55_AA_FF.txt` | `255` (`FF`) | `1111 1111` (`FF`) | `Z=0, C=0` | Halts at `MAR=0110` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-20** | `TEST_20_ADD_5_3_eq_8.txt` | `8` (`08`) | `0000 1000` (`08`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-21** | `TEST_21_ADD_10_20_eq_30.txt` | `30` (`1E`) | `0001 1110` (`1E`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-22** | `TEST_22_ADD_40_50_eq_90.txt` | `90` (`5A`) | `0101 1010` (`5A`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-23** | `TEST_23_ADD3_40_50_60_150.txt` | `150` (`96`) | `1001 0110` (`96`) | `Z=0, C=0` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-24** | `TEST_24_ADD_100_50_eq_150.txt` | `150` (`96`) | `1001 0110` (`96`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-25** | `TEST_25_ADD_100_100_eq_200.txt` | `200` (`C8`) | `1100 1000` (`C8`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-26** | `TEST_26_ADD_120_120_eq_240.txt` | `240` (`F0`) | `1111 0000` (`F0`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-27** | `TEST_27_ADD_200_50_eq_250.txt` | `250` (`FA`) | `1111 1010` (`FA`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-28** | `TEST_28_ADD_200_100_ovf_44.txt` | `44` (`2C`) | `0010 1100` (`2C`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-29** | `TEST_29_ADD_255_1_ovf_0.txt` | `0` (`00`) | `0000 0000` (`00`) | `Z=1, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-30** | `TEST_30_ADD_255_255_ovf_254.txt` | `254` (`FE`) | `1111 1110` (`FE`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-31** | `TEST_31_SUB_10_5_eq_5.txt` | `5` (`05`) | `0000 0101` (`05`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-32** | `TEST_32_SUB_50_20_eq_30.txt` | `30` (`1E`) | `0001 1110` (`1E`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-33** | `TEST_33_SUB_100_40_eq_60.txt` | `60` (`3C`) | `0011 1100` (`3C`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-34** | `TEST_34_SUB_150_50_eq_100.txt` | `100` (`64`) | `0110 0100` (`64`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-35** | `TEST_35_SUB_255_1_eq_254.txt` | `254` (`FE`) | `1111 1110` (`FE`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-36** | `TEST_36_SUB_10_10_eq_0.txt` | `0` (`00`) | `0000 0000` (`00`) | `Z=1, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-37** | `TEST_37_SUB_10_20_eq_246.txt` | `246` (`F6`) | `1111 0110` (`F6`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-38** | `TEST_38_SUB_0_1_eq_255.txt` | `255` (`FF`) | `1111 1111` (`FF`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-39** | `TEST_39_SUB_200_100_eq_100.txt` | `100` (`64`) | `0110 0100` (`64`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-40** | `TEST_40_MIX_44_08_55_11_05_AD.txt` | `173` (`AD`) | `1010 1101` (`AD`) | `Z=0, C=1` | Halts at `MAR=0110` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-41** | `TEST_41_MIX_SUB_ADD_200_80_30.txt` | `150` (`96`) | `1001 0110` (`96`) | `Z=0, C=0` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-42** | `TEST_42_MULTI_OUT_RETENTION.txt` | `200` (`C8`) | `1000 0010` (`82`) | `Z=0, C=0` | Halts at `MAR=0101` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-43** | `TEST_43_MIX6_HIGH_ADDR_A_to_F.txt` | `125` (`7D`) | `0111 1101` (`7D`) | `Z=0, C=1` | Halts at `MAR=0111` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-44** | `TEST_44_HLT_STOPS_BEFORE_NEXT.txt` | `40` (`28`) | `0010 1000` (`28`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-45** | `TEST_45_REPEATABILITY_8BIT.txt` | `173` (`AD`) | `1010 1101` (`AD`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-46** | `ARITH_01_26_12_7_eq_31.txt` | `31` (`1F`) | `0001 1111` (`1F`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-47** | `ARITH_02_32_12_9_eq_35.txt` | `35` (`23`) | `0010 0011` (`23`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-48** | `ARITH_03_45_15_10_eq_50.txt` | `50` (`32`) | `0011 0010` (`32`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-49** | `ARITH_04_50_20_15_eq_55.txt` | `55` (`37`) | `0011 0111` (`37`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-50** | `ARITH_05_60_25_20_eq_65.txt` | `65` (`41`) | `0100 0001` (`41`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-51** | `ARITH_06_75_30_25_eq_80.txt` | `80` (`50`) | `0101 0000` (`50`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-52** | `ARITH_07_90_40_35_eq_95.txt` | `95` (`5F`) | `0101 1111` (`5F`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-53** | `ARITH_08_100_50_45_eq_105.txt` | `105` (`69`) | `0110 1001` (`69`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-54** | `ARITH_09_120_60_55_eq_125.txt` | `125` (`7D`) | `0111 1101` (`7D`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-55** | `ARITH_10_150_75_50_eq_175.txt` | `175` (`AF`) | `1010 1111` (`AF`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-56** | `ARITH_11_25_25_50_eq_0.txt` | `0` (`00`) | `0000 0000` (`00`) | `Z=1, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-57** | `ARITH_12_200_100_10_ovf.txt` | `34` (`22`) | `0010 0010` (`22`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-58** | `ARITH_13_10_5_25_eq_246.txt` | `246` (`F6`) | `1111 0110` (`F6`) | `Z=0, C=0` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-59** | `ARITH_14_180_70_10_eq_240.txt` | `240` (`F0`) | `1111 0000` (`F0`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-60** | `UNSUP_01_OPCODE_D0.txt` | `0` (`00`) | `0000 0000` (`00`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-61** | `ARITH_15_55h_27h_42h_eq_3Ah.txt` | `58` (`3A`) | `0011 1010` (`3A`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-62** | `ARITH_16_STD_09_1A_2B_E0_F0_eq_3Ah.txt` | `58` (`3A`) | `0011 1010` (`3A`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-63** | `ARITH_17_MIX_B9_1A_2B_00_F0_eq_3Ah.txt` | `58` (`3A`) | `0011 1010` (`3A`) | `Z=0, C=1` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-64** | `DUAL_01_STD_LDA_9h_55.txt` | `85` (`55`) | `0101 0101` (`55`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-65** | `DUAL_02_DISAMBIG_0F_00_F0_A5.txt` | `165` (`A5`) | `1010 0101` (`A5`) | `Z=1, C=0` | Halts at `MAR=0010` (`0F`=LDA, `00`=OUT) with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-66** | `DUAL_03_STD_ADD_28_32_eq_5A.txt` | `90` (`5A`) | `0101 1010` (`5A`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-67** | `DUAL_04_STD_ADD_OVF_C8_64_eq_2C.txt` | `44` (`2C`) | `0010 1100` (`2C`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-68** | `DUAL_05_STD_ADD_OVF_ZERO_FF_01_eq_00.txt` | `0` (`00`) | `0000 0000` (`00`) | `Z=1, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-69** | `DUAL_06_STD_SUB_64_28_eq_3C.txt` | `60` (`3C`) | `0011 1100` (`3C`) | `Z=0, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-70** | `DUAL_07_STD_SUB_ZERO_32_32_eq_00.txt` | `0` (`00`) | `0000 0000` (`00`) | `Z=1, C=1` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-71** | `DUAL_08_STD_SUB_BORROW_0A_14_eq_F6.txt` | `246` (`F6`) | `1111 0110` (`F6`) | `Z=0, C=0` | Halts at `MAR=0011` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-72** | `DUAL_09_STD_OUT_RETENTION_82.txt` | `200` (`C8`) | `1000 0010` (`82`) | `Z=0, C=0` | Halts at `MAR=0101` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-73** | `DUAL_10_STD_HLT_F0_STOPS_BEFORE_NEXT.txt` | `40` (`28`) | `0010 1000` (`28`) | `Z=1, C=0` | Halts at `MAR=0010` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-74** | `DUAL_11_MIX_ALL_OPCODES_AD.txt` | `173` (`AD`) | `1010 1101` (`AD`) | `Z=0, C=1` | Halts at `MAR=0110` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-75** | `DUAL_12_MIX_REPO_LDA_STD_SUB_ADD_96.txt` | `150` (`96`) | `1001 0110` (`96`) | `Z=0, C=0` | Halts at `MAR=0100` with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
| **TC-76** | `DUAL_13_UNSUP_30_WITH_STD_E0_F0.txt` | `119` (`77`) | `0111 0111` (`77`) | `Z=1, C=0` | Halts at `MAR=0011` (`30` no-op) with matching `ACC`, `OUT_8bit`, `D7–D0`, and Hex |
