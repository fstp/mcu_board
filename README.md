# mcu_board — a minimal STM32F042 development board

A small, custom-designed USB-C breakout and bring-up board around the **STM32F042F6Px**
(ARM Cortex-M0). It is a learning and prototype board for practising KiCad workflow, USB
hardware design, hand-soldering/assembly and STM32 firmware bring-up.

The repository contains the complete KiCad 9 project, JLCPCB fabrication/assembly outputs
for the current **rev 0.6** board, and a minimal STM32CubeIDE firmware project. The goal is
that someone else can clone the repo, inspect or modify the board, manufacture it, flash
it over SWD or the built-in USB DFU bootloader, and start experimenting with the GPIO
header.

![Rev 0.3 production board](production_board_rev_03_20260114.jpg)

*Rev 0.3 production board (January 2026). The KiCad project and JLCPCB files in this
repository are the newer **rev 0.6** design.*

## What the board does

- **MCU:** STM32F042F6Px, TSSOP-20, running from its internal HSI48 oscillator at 48 MHz
  (no external crystal).
- **USB:** USB 2.0 Full Speed Type-C receptacle (GCT USB4105, 16-pin) with 5.1 kΩ CC1/CC2
  pull-downs (`R3`, `R4`), USBLC6-2SC6 ESD protection (`U3`), and a TPS25200DRVR
  current-limited power switch (`IC1`) on VBUS.
- **Power:** USB-C VBUS → TPS25200 → `5VUSB` → LP5912-3.3DRV LDO (`U2`) → `3V3`.
- **Debug:** 2-pin SMD SWD header (`J3`, labelled `SWDIO`/`SWCLK` on the silkscreen), plus
  USB DFU through the STM32 system bootloader.
- **Boot/reset:** `BOOT1` button pulls PB8/BOOT0 high to enter the system bootloader;
  `RESET1` pulls NRST low. `R1` and `R2` provide 10 kΩ pull-down/pull-up bias.
- **I/O:** 2×4 2.54 mm SMD header (`J2`) with PA0–PA5, 3V3 and GND.
- **Indicators:** `3V3` power LED (`R5` = 150 Ω) and an `MCU` LED driven from PA7 through
  low-side NMOS `Q1` (`R6` = 200 Ω to `5VUSB`).
- **Test points:** nine 1 mm test pads for power, USB, CC and MCU-LED signals.
- **PCB:** 2-layer, 1.6 mm thick, 46.9 × 34.3 mm rounded rectangle (3 mm corner radius),
  0402 passives and single-sided SMD assembly.

## Schematic (rev 0.6)

![KiCad schematic, rev 0.6](docs/schematic.png)

*Schematic (KiCad 9, rev 0.6): STM32F042 MCU, USB-C with CC pull-downs and ESD protection,
TPS25200 current-limited 5 V switch, LP5912 3.3 V LDO, GPIO/SWD headers and test points.*

## Header, pinout and test points

### J2 — GPIO and power header (2×4, 2.54 mm SMD)

Viewed from the top with the USB-C connector on the left:

| Row (top → bottom) | Left pin | Right pin |
|---|---|---|
| Top | 1 — PA0 (MCU pin 6) | 2 — PA1 (MCU pin 7) |
| 2 | 3 — PA2 (MCU pin 8) | 4 — PA3 (MCU pin 9) |
| 3 | 5 — PA4 (MCU pin 10) | 6 — PA5 (MCU pin 11) |
| Bottom | 7 — 3V3 | 8 — GND |

The board silkscreen carries the same reminder: top-left is MCU pin 6, continuing through
pin 11, with 3V3 at bottom-left and GND at bottom-right.

### J3 — SWD header (2×1, 2.54 mm SMD)

| Pad | Signal | MCU pin |
|---|---|---|
| 1 | SWDIO | PA13 (pin 19) |
| 2 | SWCLK | PA14 (pin 20) |

There is no dedicated GND or 3V3 pin on J3; take GND from `TP9` / J2 pin 8 and a 3V3
reference from `TP8` / J2 pin 7 when connecting a programmer.

### MCU pin usage

| MCU pin | Name | Function on this board |
|---|---|---|
| 1 | PB8/BOOT0 | `BOOT1` button to 3V3; `R1` 10 kΩ pull-down to GND |
| 2, 3 | PF0, PF1 | Not connected (no crystal) |
| 4 | NRST | `RESET1` button to GND; `R2` 10 kΩ pull-up; `C1` 0.1 µF |
| 5, 16 | VDDA, VDD | 3V3, decoupled by `C2`/`C5` (1 µF), `C7`/`C8` (100 nF) and `C9` (10 nF) |
| 6–11 | PA0–PA5 | Broken out to J2 pins 1–6 |
| 12 | PA6 | Not connected |
| 13 | PA7 | `MCU_LED` net → gate of `Q1` → MCU LED; also `TP7` |
| 14 | PB1 | Not connected |
| 15 | VSS | GND |
| 17, 18 | USB DM / DP | `USB_DM` / `USB_DP` through `U3` to the USB-C connector |
| 19, 20 | PA13, PA14 | SWDIO, SWCLK on J3 |

### Test points

| Test point | Net | What it measures |
|---|---|---|
| TP1 | `5VUSB` | Switched 5 V rail after `IC1` |
| TP2 | `Net-(IC1-IN)` | Raw USB-C VBUS before `IC1` |
| TP3 | `Net-(J1-CC2)` | USB-C CC2 / 5.1 kΩ pull-down |
| TP4 | `Net-(J1-CC1)` | USB-C CC1 / 5.1 kΩ pull-down |
| TP5 | `USB_DM` | USB D− after ESD protection |
| TP6 | `USB_DP` | USB D+ after ESD protection |
| TP7 | `MCU_LED` | PA7 / gate of `Q1` |
| TP8 | `3V3` | LDO output |
| TP9 | `GND` | Ground |

## What is in this repository

- **KiCad hardware project** — `mcu_board.kicad_pcb`, `mcu_board.kicad_sch`,
  `mcu_board.kicad_pro` (KiCad 9, rev 0.6).
- **Fabrication outputs** — `jlcpcb/gerber/` with extracted Gerbers/drills and
  `jlcpcb/production_files/` with the Gerber zip, JLCPCB BOM and pick-and-place CPL.
- **Firmware** — `mcu_firmware/`, an STM32CubeIDE project for the STM32F042F6Px with
  HAL/CMSIS drivers, startup code, linker script and a minimal PA0-toggling (0.5 Hz)
  bring-up program.
- **Hardware photos and old renders** — `production_board_rev_03_20260114.jpg` and
  `2_production_board_rev_03_20260114.jpg` show a rev 0.3 production unit;
  `rendering.png` and `rendering2.png` are early rev 0.1 KiCad renders kept for history.

## Repository layout

```
mcu_board.kicad_pcb        KiCad 9 PCB layout, rev 0.6
mcu_board.kicad_sch        KiCad 9 schematic
mcu_board.kicad_pro        KiCad 9 project settings
docs/schematic.png         Exported rev 0.6 schematic used in this README
mcu_firmware/              STM32CubeIDE firmware project (CubeMX .ioc, HAL, startup, linker, Makefile)
jlcpcb/gerber/             Gerber and Excellon files exported from KiCad 10.0.3
jlcpcb/production_files/   GERBER-mcu_board.zip, BOM-mcu_board.csv, CPL-mcu_board.csv
jlcpcb/project.db          JLCPCB/KiCad project helper database
production_board_rev_03_20260114.jpg     Rev 0.3 board photos
2_production_board_rev_03_20260114.jpg
rendering.png, rendering2.png            Early rev 0.1 renders
```

## Quick start (no hardware needed)

```bash
git clone https://github.com/fstp/mcu_board.git
cd mcu_board
```

1. Open `mcu_board.kicad_pcb` / `mcu_board.kicad_sch` in **KiCad 9** to inspect the
   schematic, layout, design rules and board outline.
2. Inspect the fabrication package without unzipping:

   ```bash
   unzip -l jlcpcb/production_files/GERBER-mcu_board.zip
   ```

3. Review the assembly files:
   `jlcpcb/production_files/BOM-mcu_board.csv` (LCSC part numbers) and
   `jlcpcb/production_files/CPL-mcu_board.csv` (component positions/rotations).
4. Open `mcu_firmware/` as an existing project in STM32CubeIDE to inspect or build the
   firmware (see [Firmware](#firmware)).

## Manufacturing the board

The Gerbers and drill files in `jlcpcb/` were exported from the rev 0.6 design with
KiCad 10.0.3. The BOM and CPL match the rev 0.6 board: the rev 0.5 BOM plus the `C7`, `C8`
(100 nF; LCSC `C960916`) and `C9` (10 nF; LCSC `C15195`) decoupling capacitors.

### PCB fabrication

Upload `jlcpcb/production_files/GERBER-mcu_board.zip` to JLCPCB (or another fab that
accepts standard Gerber/Excellon files). Suggested order options:

- 2-layer, 1.6 mm thickness
- 46.9 × 34.3 mm board outline
- 1 oz copper
- SMD assembly on the top side if you want a populated board; hand-soldering is also
  feasible with the 0402 passives

### Assembly

`BOM-mcu_board.csv` contains the LCSC part numbers and `CPL-mcu_board.csv` the placement
data for JLCPCB's SMD assembly service. Notes before ordering:

- The BOM/CPL cover the main SMD parts; the **2-pin SWD header J3**
  (`PinHeader_2x01_P2.54mm_Vertical_SMD`, LCSC `C703015`) is present in the KiCad
  schematic/layout but is **not** in the committed BOM/CPL, so add it manually if you
  want J3 populated (or hand-solder it).
- The test points `TP1`–`TP9` are bare 1 mm PCB pads and have no placement entries in the
  CPL; they are not parts to be fitted.
- Check the JLCPCB placement preview for `J1` (USB-C), `U1`, `U2`, `IC1`, `Q1` and `U3`
  orientation/rotation before approving the order.

### First power-up check

Before connecting a computer or programmer:

1. Check for shorts between `5VUSB`/`GND`, `3V3`/`GND` and VBUS/`GND`.
2. Plug in a USB-C cable that provides 5 V (a data cable is needed for USB/DFU testing).
3. Measure `TP2` (raw VBUS) ≈ 5 V, `TP1` (`5VUSB`) ≈ 5 V, `TP8` (`3V3`) ≈ 3.3 V and
   `TP9` (`GND`) = 0 V.
4. The `3V3` power LED should light. `RESET1` restarts the MCU; holding `BOOT1` while
   resetting or powering up puts the STM32 into its ROM USB DFU bootloader.

## Firmware

`mcu_firmware/` is an STM32CubeIDE project for the STM32F042F6Px (STM32CubeMX project file
`mcu_firmware.ioc`, STM32Cube FW_F0 V1.11.5, HAL drivers included). The current
application is a minimal bring-up test:

- configures HSI48 as the 48 MHz system clock;
- configures **PA0** (J2 pin 1) as a push-pull output, initially high;
- toggles PA0 once per second in the main loop (a 0.5 Hz square wave).

> **Note:** on the rev 0.6 board the on-board `MCU` LED is driven from **PA7** via `Q1`
> (net `MCU_LED`, also available at `TP7`), while the included firmware toggles **PA0**.
> PA0 is a convenient scope/header heartbeat on J2 pin 1.

> **Warning — do not drive the `MCU_LED` pin high on a rev 0.2, 0.3 or 0.5 board** (see
> the `FSTP v0.x` silkscreen). `Q1` is wired wrong there: the `MCU` LED does not work, and
> driving `MCU_LED` high (`PA7` on rev 0.3/0.5, `PA3` on rev 0.2) can forward-bias `Q1`'s
> body diode into GND. Leave that pin as an input, or remove `Q1`. This is fixed in
> rev 0.6, see the [revision history](#revision-history).

### Build in STM32CubeIDE

1. Install STM32CubeIDE with the STM32F0 device support (the project was created with
   STM32CubeMX 6.16.1 / STM32Cube FW_F0 V1.11.5).
2. Import/open the `mcu_firmware/` directory as an existing STM32CubeIDE project.
3. Build the **Debug** or **Release** configuration. The project is configured to produce
   both ELF (`mcu_firmware.elf`) and binary (`mcu_firmware.bin`) outputs.
4. The CubeMX `.ioc` file can be opened in STM32CubeMX to regenerate initialization code;
   keep custom code inside the `USER CODE` sections.

### Build from the command line

With `arm-none-eabi-gcc` (including newlib) and `make` installed:

```bash
cd mcu_firmware
make            # build/mcu_firmware.elf and .bin
make flash-dfu  # flash over USB; put the board in DFU mode first
make clean      # remove build/
```

### Flash over SWD with ST-Link

Connect an ST-Link (or compatible SWD probe) to the board:

| SWD side | Board connection |
|---|---|
| SWDIO | `J3` pad 1 |
| SWCLK | `J3` pad 2 |
| GND | `TP9` / `J2` pin 8 |
| 3V3 reference | `TP8` / `J2` pin 7 |

Power the board from USB-C (or supply 3.3 V safely) and connect GND between the probe and
the board. Flash using STM32CubeProgrammer or STM32CubeIDE's Run/Debug action. If the
probe cannot connect, check the SWDIO/SWCLK orientation, common ground and target power,
and try pressing `RESET1` while starting the connect.

### Flash over USB DFU (no programmer needed)

The STM32F042 ROM bootloader supports USB DFU on the same USB-C connector:

1. Hold `BOOT1` (pulls BOOT0/PB8 high).
2. While holding it, plug in USB-C or press and release `RESET1`.
3. Release `BOOT1`. The MCU should enumerate as an STM32 DFU device.
4. Check with `dfu-util -l`, then flash the built binary:

   ```bash
   # command-line build, from the repository root:
   make -C mcu_firmware flash-dfu

   # or flash a CubeIDE build explicitly (path from repo root):
   dfu-util -a 0 -s 0x08000000:leave -D mcu_firmware/Debug/mcu_firmware.bin
   ```

   CubeIDE outputs live in `mcu_firmware/Debug/` or `mcu_firmware/Release/`; the
   command-line build writes `mcu_firmware/build/mcu_firmware.bin`.
5. Press `RESET1` to boot the flashed application.

## Using the board

- **Power:** connect a USB-C source/cable. The `3V3` LED indicates the LDO is running;
  `TP1`/`TP2` let you verify `5VUSB` and raw VBUS.
- **GPIO experiments:** J2 exposes PA0–PA5, 3V3 and GND. With the included firmware, PA0
  (J2 pin 1) changes state every second (0.5 Hz), so an LED + resistor or a scope probe
  on J2 pin 1 confirms the MCU is running. PA0 can also be driven from your own firmware
  as a normal GPIO.
- **User LED:** drive PA7 high to turn on the `MCU` LED through `Q1` (rev 0.6 only,
  see the [`Q1` warning](#firmware)); `TP7` exposes the
  gate signal for probing. The `3V3` LED is a direct power indicator.
- **SWD/debug:** use J3 with an ST-Link for single-step debugging and register inspection.
- **USB:** the USB-C port provides power and the STM32 USB device pins (`USB_DM`/`USB_DP`,
  with `USBLC6-2SC6` ESD protection). The current firmware has no USB stack; USB DFU is
  provided by the STM32 ROM bootloader, and a USB device application can be added later.
- **Boot/reset controls:** `RESET1` restarts the MCU; `BOOT1` selects the system
  bootloader when held during reset/power-up (normal operation leaves BOOT0 pulled low by
  `R1`).

## Requirements and tooling

| Task | Needs |
|---|---|
| View/edit PCB and schematic | KiCad 9.0 or newer |
| Inspect Gerbers / fab outputs | any unzip/Gerber viewer |
| Manufacture and assemble | JLCPCB or a fab accepting Gerber + BOM/CPL; soldering tools for hand assembly |
| Build firmware | STM32CubeIDE with STM32F0 support or `make` + `arm-none-eabi-gcc` |
| Flash firmware | ST-Link/SWD programmer or USB-C cable + `dfu-util` / STM32CubeProgrammer |
| Power/use | USB-C 5 V source; optionally a multimeter/scope on the test points |

## Revision history

### Rev 0.6 (December 2026)

- **Fixed the `Q1` pinout.** Rev 0.2, 0.3 and 0.5 used a simulation symbol whose pin order
  does not match the fitted SOT-23 MOSFET (LCSC `C7431445`):

  | `Q1` pin | MOSFET function | Rev 0.2–0.5 net (wrong) | Rev 0.6 net (fixed) |
  |---|---|---|---|
  | 1 | Gate | MCU LED cathode | `MCU_LED` (PA7) |
  | 2 | Source | `MCU_LED` (PA7; PA3 on rev 0.2) | GND |
  | 3 | Drain | GND | MCU LED cathode |

- `Q1` now uses the `Transistor_FET:Q_NMOS_GSD` symbol, the traces around it are rerouted,
  and two new GND vias at `Q1` and near `C3` replace the two old LED-cathode vias.
- Silkscreen changed to `FSTP v0.6` and Gerbers re-exported. No parts were changed or
  moved; the BOM and CPL are unchanged.
- **Decoupling for the STM32F042 (Pinscope review, 2026-12-30).** Added `C7`/`C8` (100 nF,
  50 V X7R 0402, LCSC `C960916`) from `3V3` to `GND` next to `U1` and `C9` (10 nF, 50 V
  X7R 0402, LCSC `C15195`) on the VDDA supply; routed on `F.Cu` into the existing GND pour,
  and nudged the `U2`/`C1` silkscreen designators to make room. Also fixed the `LED1`,
  `LED2` and `J3` reference designators in the layout (they were stored as the silkscreen
  labels `3V3`, `MCU`, `SWDIO/SWCLK`), with the visible silkscreen text now placed as
  separate silk texts. BOM/CPL, Gerbers and drill files re-exported; `docs/schematic.png`
  updated.

### Rev 0.5 and earlier

- Rev 0.5 is the USB-C board with a 2×4 GPIO header and SWD header. The `MCU` LED does not
  work on rev 0.2, 0.3 or 0.5 because of the `Q1` pinout error above (rev 0.2 drives
  `MCU_LED` from PA3; rev 0.3/0.5 from PA7).

## Status and next steps

- **Hardware rev 0.6:** schematic, layout, Gerbers and BOM/CPL are in the repo; earlier
  rev 0.2/0.3 backups were removed during repository cleanup. Rev 0.3 hardware is shown
  in the photos.
- **Firmware:** minimal CubeMX/HAL bring-up skeleton only (48 MHz HSI48, PA0 toggle).
  Next steps: drive the on-board MCU LED on PA7, add a USB device/DFU-friendly
  application, and exercise the broken-out GPIOs.
- **Possible future hardware changes:** add GND and 3V3 to the SWD header and break out
  more GPIO. The board stays on USB-C.

## Related

- [STM32F042F6 datasheet](https://www.st.com/resource/en/datasheet/stm32f042f6.pdf) and
  [STM32F0 reference manuals](https://www.st.com/en/microcontrollers-microprocessors/stm32f0-series.html)
- [KiCad](https://www.kicad.org/) · [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
  · [dfu-util](https://dfu-util.sourceforge.net/)
- [vdsscope](https://github.com/fstp/vdsscope) — Python oscilloscope toolkit used for
  bench measurements
- [plantlight](https://github.com/fstp/plantlight) — another hardware/PCB project in the
  same style

## License

MIT — see [`LICENSE`](LICENSE).
