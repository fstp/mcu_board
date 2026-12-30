# Pinscope schematic review: mcu_board (2026-12-30)

Tool: Faradworks Pinscope, self-hosted on the Hermes server (`/opt/data/projects/pinscope`),
project id `c3d1655852ed`, user `local`. Cost $4.36, runtime 3 min 28 s.

## Inputs

- **Schematic:** `mcu_board.kicad_sch` (the live project file; USB-A redesign: J4 USB_A,
  J1 2x23 "Breakout", IC1 TPS25200 eFuse, 3 LEDs). PADS netlist export: **34 parts, 28 nets**.
  `mcu_board.kicad_pcb` is an empty stub; `mcu_board_backup20260115` is the rev-03 production design.
- **BOM:** 34 refs with MPNs (`Reference,Value,Footprint,Manufacturer Part Number,LCSC`).
  ICs: TPS25200DRVR, STM32F042F6P6, LP5912-3.3DRVT, USBLC6-2SC6. Passives from the JLCPCB
  production parts DB; Q1 = HL3400; LEDs SZYY0603R1 / P2-0603G1TS2-06T-002.
  (Reference LCSC numbers were included; Pinscope's LCSC payload resolution is off in local mode.)
- **Datasheets uploaded (5):** TI TPS25200, TI LP5912, ST STM32F042F6, ST USBLC6-2, HL3400.

## Result: 4 findings (0 ERROR, 2 WARNING, 2 INFO), all 4 ICs reviewed

| # | Ref | Severity | Finding | Triage |
|---|---|---|---|---|
| 1 | IC1 | WARNING | FAULT pin (pin 3) unconnected, no pull-up | **Valid datasheet deviation, low electrical risk.** TPS25200 Table 4-1 p3 and §7.3.4 p12: active-low open-drain output, "connect a pull up resistor to the logic I/O voltage"; TI Fig 8-2 shows 300k to VIO. An open-drain output can safely be left open, but the fault flag is then unused. Optional: 100k/300k pull-up to 3V3 plus a testpoint or MCU pin. |
| 2 | U1 | WARNING | No 100 nF VDD decoupling and no 10 nF VDDA decoupling | **Valid.** STM32F042 datasheet Figure 13 p43: VDD needs 2 x 100 nF + 4.7 uF, VDDA needs 10 nF + 1 uF. Board has C2/C4/C5 = 3 x 1 uF on /3V3 and C1 = 0.1 uF on NRST; no 100 nF on VDD (U1 pin 16) and no 10 nF on VDDA (U1 pin 5). Add 100 nF close to pins 16/15 and 10 nF on VDDA. |
| 3 | U3 | INFO | USBLC6 VBUS pin (pin 5) sits on /5VUSB downstream of IC1, not on the connector /VBUS | **Topology choice, acceptable but diverges from datasheet Fig 13 p9.** Connector /VBUS feeds IC1 IN (pin 6); U3 pin 5 is on the eFuse output. With the TPS25200 OVP clamp present this is defensible; if you want the VBUS pin clamping the connector side, move it to /VBUS. |
| 4 | U1 | INFO | USB uses PA11/PA12 remap in place of PA9/PA10 | **Valid firmware requirement.** TSSOP20 Figure 9 p31 (Pinscope cited p30/Table 13 note 5, actual page is 31): pin 17 = PA9 [PA11] = USB_DM, pin 18 = PA10 [PA12] = USB_DP; the PA11/PA12 pair is remapped in place of PA9/PA10 via SYSCFG_CFGR1. Current `mcu_firmware` has no USB code (blink-only, HSI48), so this must be set when USB firmware is added. |

## Coverage confirmed (positive checks)

- **IC1 TPS25200:** EN pull-up R7 300k matches datasheet recommendation; ILIM R8 43k within
  33k-1100k, ~2.3 A typical limit below 2.6 A continuous; IN decoupling C6 1 uF; OUT capacitance
  C3+C7+C8 = 45 uF; exposed pad pin 7 and GND pin 5 on GND; 5 V within 2.5-6.5 V range.
- **U2 LP5912:** VIN 5 V; CIN C3 1 uF; COUT C2+C4+C5 = 3 uF (0.7-10 uF range); EN tied to VIN;
  PG floating allowed (§8.3.6); NC pin open; pad on GND; dropout 1.7 V margin.
- **U3 USBLC6-2SC6:** D-/D+ flow J4 D- to U3 I/O1 to USB_DM, J4 D+ to U3 I/O2 to USB_DP, consistent.
- **U1 STM32F042F6:** VDD 3.3 V in range; BOOT0 R1 10k pull-down, BOOT button pulls to 3V3;
  NRST C1 100 nF + R2 10k; SWD on J1 pins 13/14; HSI48 crystal-less USB (PF0/PF1 unconnected);
  PA0-PA7/PB1 to J1; unused pins left default.

## Tool notes and side findings

- Skipped at `passive_resolve`: `0402F104M500NT` (C1, 0.1 uF) - "Unsupported passive subtype for
  conversion: 'passive'" (known Pinscope bug with generic value strings). Derating table is
  incomplete as a result (rated_voltage_v null across the board); do not quote it.
- Pinscope page citations can be off by one for pinout figures (finding 4: cited p30, actual p31).
- **Schematic nit found while building the BOM:** C7/C8 = 22 u with JLCPCB part C45783
  `CL21A226MAQNNNE`, which is an **0805** part, while the schematic footprint is
  `C_0402_1005Metric`. The 0402 22 uF part used in production was C3845593
  (`GRM158R61A226ME15D`, 10 V). Fix footprint or part before layout.
- No changes applied at review time (see Actions taken below).

## Actions taken (2026-12-30, after review)

- Added C9, C10 (100 nF 50 V X7R 0402, Samsung CL05B104KB5NNNC, LCSC C960916) and C11
  (10 nF 50 V X7R 0402, Samsung CL05B103KB5NNNC, LCSC C15195) between /3V3 and GND, placed in
  the free area at the top-right of the sheet (x 234.95 / 247.65 / 260.35 mm, y 26.67 mm), with
  JLCPCB fields. C9/C10 addressed the missing VDD 100 nF decoupling, C11 the VDDA 10 nF.
- C7/C8 footprint changed from `Capacitor_SMD:C_0402_1005Metric` to
  `Capacitor_SMD:C_0805_2012Metric` to match their C45783 / CL21A226MAQNNNE part.
- Left as-is: IC1 FAULT pin 3 open (open-drain output, fault flag not used), U3 VBUS pin on
  /5VUSB, PA11/PA12 remap left for firmware.
- Verification: `kicad-cli sch erc` unchanged (3 pre-existing violations, all library
  footprint/symbol links); PADS netlist 37 parts / 28 nets (was 34 / 28), C9.2-C11.2 on /3V3
  and pin 1 on GND; rendered output checked for text/wire overlaps.

## Port to github/mcu_board (rev 0.6 schematic), 2026-12-30

- The review above was run on the sibling checkout `~/hardware/mcu_board/mcu_board.kicad_sch`
  (the USB-A redesign). This repo (`~/github/mcu_board`, rev 0.6 USB-C lineage) received the
  same decoupling fix on its schematic: added `C7`, `C8` (100 nF 50 V X7R 0402, Samsung
  CL05B104KB5NNNC, LCSC C960916) and `C9` (10 nF 50 V X7R 0402, Samsung CL05B103KB5NNNC,
  LCSC C15195) between /3V3 and GND, placed top-right of the sheet (x 144.78 / 157.48 /
  170.18 mm, y 93.98 mm).
- Verification for this repo: `kicad-cli sch erc` unchanged (4 pre-existing violations:
  2 lib_symbol_mismatch, footprint_link_issues, lib_symbol_issues); PADS netlist 37 parts /
  26 nets (was 34 / 26), C7.2-C9.2 on /3V3 and pin 1 on GND.
- PCB update (2026-12-30): added `C7` (111.925, 82.575), `C8` (125.725, 83.775, rotated 90
  degrees) and `C9` (123.625, 85.275) as `C_0402_1005Metric` footprints (pad 1 GND, pad 2
  /3V3), each tied to the existing /3V3 copper with a short F.Cu track, and refilled the
  GND zones. GND pads connect solid to the pour. Also fixed the `LED1`/`LED2`/`J3` reference
  designators (they were stored as the silkscreen labels `3V3`, `MCU`, `SWDIO/SWCLK`; the
  labels are now separate silk texts) and moved the `U2`/`C1` reference texts aside.
- Refreshed for the updated board: BOM (adds C7/C8 100 nF LCSC C960916 and C9 10 nF LCSC
  C15195), CPL (adds the three caps; LED1/LED2 designators), Gerbers, drill files/zip and
  `docs/schematic.png`. DRC on the repo board: 22 violations (21 lib_footprint_mismatch +
  1 lib_footprint_issues, all in the pre-existing library-mismatch class), 0 unconnected;
  schematic parity 30 (28 Datasheet '~' vs empty field mismatches + 2 missing Mouser field,
  no missing/extra footprints). ERC unchanged at 4 violations. Grid 0.2 mm, track 0.2 mm.
- The C7/C8 footprint finding from the review above does not apply here: rev 0.6 has no
  pre-existing C7/C8, and its 22 uF `C3` uses C3845593 (0402, matching footprint). The new
  C7/C8 in this repo are the added 100 nF decoupling caps.

## Follow-up check of this repo (2026-12-30)

- The Pinscope run covered the USB-A design, so its "coverage confirmed" list does not fully
  apply to this USB-C board. Here `C6` on the TPS25200 input is 0.1 uF (not 1 uF) and `5VUSB`
  has 22 uF (not 45 uF).
- `C8` and `C9` were moved, because their first positions (listed above) had long 3V3 paths to
  `U1`, about 8 mm and 12 mm with vias. Now `C8` is at (113.6, 81.62) beside VDD pin 16 and `C9`
  at (122.65, 81.2) beside VDDA pin 5, both rotated 270 degrees.
- The BOM still listed the LEDs as `3V3` and `MCU` while the CPL used `LED1` and `LED2`. The BOM
  now uses `LED1` and `LED2`.
- Gerbers, drill files, zip and CPL re-exported. DRC: no errors, 0 unconnected items.
