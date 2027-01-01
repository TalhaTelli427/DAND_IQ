# Hardware

The complete Dand-IQ PMOD board: KiCad 9 project, schematic and fabrication files.

| File | What it is |
|------|------------|
| [`schematic.pdf`](schematic.pdf) | Schematic, one page |
| [`kicad/`](kicad/) | KiCad 9 project, rev B |
| [`fab/rev-a/`](fab/rev-a/), [`fab/rev-b/`](fab/rev-b/) | Gerbers and drill files, zipped for upload |
| [`fab/bom.csv`](fab/bom.csv) | Bill of materials, same for both revisions |
| [`fab/cpl.csv`](fab/cpl.csv) | Placement file for the SMD parts, same for both revisions |

<img src="schematic.png" alt="Dand-IQ PMOD schematic" width="100%">

## How it works

| Block | Part | Job |
|-------|------|-----|
| Radio | SX1255 (U1) | LNA, PA driver, mixers, RX and TX PLLs, ΣΔ ADC and DAC |
| Reference | 36 MHz crystal (Y1) | Sets every frequency on the board and clocks the FPGA through `CLK_OUT` |
| Control | STM32G031F6P6 (U2) | Configures the radio over SPI, runs the UART console |
| Level shifter | TXU0104 (U3) | Brings `CLK_IN`, `I_IN` and `Q_IN` from 3.3 V down to 3.0 V |
| Supply | TPS7A2030 (U4) | 3.0 V for the radio and the MCU, with a ferrite bead at the input |

**Receive path.** RX SMA → match (L1, L2) → SX1255 → `I_OUT`, `Q_OUT` and `CLK_OUT` straight to the PMOD at 3.0 V.

**Transmit path.** PMOD → TXU0104 → `I_IN`, `Q_IN` → SX1255 → match (C18, C19) → TX SMA. All three inputs share one shifter, which keeps the skew between them small.

**RF layout.** The SMA traces are 0.30 mm grounded coplanar waveguides over a solid ground plane on layer 2. Rows of vias tie the top ground to that plane and separate RX from TX, because both run at the same time.

## Ordering a board

| Setting | Value |
|---------|-------|
| Layers, thickness | 4 layers, 1.6 mm |
| Stackup | JLC04161H-7628 |
| Size | 45.72 × 20.63 mm |
| Smallest drill | 0.3 mm |

- Set the stackup in the order form. The stackup stored in the KiCad file is the KiCad default.
- `cpl.csv` holds KiCad's raw rotations. Check U1, U2, U3, U4 and the LEDs in the assembly preview.
- Solder the SMAs, the PMOD header and the SWD header by hand.

**Leave these empty:** C14, C16, C17, C20 (spare matching pads), R12 and J5 (external clock input). Two parts are 0 Ω links in other footprints: C15 and L3.

**U1** reads SX1257 in the schematic because the two chips share a footprint and pinout. Fit an **SX1255** for 400–510 MHz. The matching values are for that band.

## Revisions

| Rev | Date | Change |
|-----|------|--------|
| A | 2026-07-21 | First build. The measurements in this repository were taken on it. |
| B | 2026-07-23 | SMA ground pads joined to the surface ground pour on the top and bottom layers. In rev A they reach ground only through their vias. `I_OUT` has a small reroute. Schematic, parts, drills and inner layers are the same. |

## Known issues

- **Spur at 432 MHz.** This is the 12th harmonic of the 36 MHz reference (12 × 36 = 432), 1 MHz below the 433 MHz channel used in example 01.
- **No IQ or DC calibration yet**, so carrier leakage and the image sideband are uncorrected.

## Opening the project

Open `kicad/dand-iq-pmod.kicad_pro` in KiCad 9 or newer. All symbols and footprints are stored inside the schematic and the board file, so it opens without extra libraries. KiCad will warn that the `poorsdr` library is missing; that is expected.

The 3D models of the crystal, LDO, SMAs, SX1255 and level shifter belong to their vendors and are not included. To see them, download the STEP files from the vendors and put them in `kicad/3dmodels/`.

## Credits

Two library parts come from [SX1257-PMOD](https://github.com/xil-se/SX1257-PMOD) by xil-se: the `SX1257` schematic symbol and the `CON-SMA-EDGE` footprint. That project has no license file, so these two parts are **not** covered by the license below. The circuit and the board layout are original.

## License

[CERN-OHL-S-2.0](LICENSE). You may use, change, make and sell this design. If you distribute a changed version or boards made from it, you must publish your sources under the same license.

Copyright © 2026 Talha Telli. Source: <https://github.com/TalhaTelli427/DAND_IQ>
