<div align="center">

<img src="docs/images/board-front.png" alt="Dand-IQ PMOD board, front" width="720">

# Dand-IQ PMOD

**A 400–510 MHz I/Q radio on a PMOD. The board handles the RF; your FPGA gets the raw bits.**

![RF](https://img.shields.io/badge/RF-SX1255-1f6f4a)
![Band](https://img.shields.io/badge/Band-400–510%20MHz-6d4aff)
![MCU](https://img.shields.io/badge/MCU-STM32G031-03234B)
![Code](https://img.shields.io/badge/Code-MIT-blue)
![Hardware](https://img.shields.io/badge/Hardware-CERN--OHL--S%202.0-blue)

[Hardware](hardware/) · [Firmware](firmware/) · [Examples](examples/) · [Türkçe konsol kılavuzu](docs/KULLANIM.md)

</div>

## What it is

Dand-IQ is a small full-duplex radio front end built around the Semtech SX1255. It plugs into a 12-pin PMOD header and leaves all of the signal processing to you.

- **The radio is raw.** The SX1255 runs in Mode A, so the FPGA sends and receives 1-bit ΣΔ I/Q at 36 MHz. There is no modem or filter in between.
- **Control is separate from data.** An STM32G031 sets frequency, gain and mode from a serial console. Retuning never touches the bitstream.
- **Everything is in this repository.** KiCad project, gerbers, firmware, VHDL, GNU Radio receiver and host tools.

```mermaid
flowchart LR
    PC["PC terminal"] <-->|"UART 115200"| MCU
    FPGA["Your FPGA"] -->|"I, Q (1-bit)"| LS
    subgraph BOARD["Dand-IQ PMOD"]
        MCU["STM32G031<br/>control"] <-->|SPI| SX["SX1255<br/>radio"]
        LS["Level shifter<br/>3.3 V to 3.0 V"] --> SX
    end
    SX -->|"I, Q (1-bit) + 36 MHz clock"| FPGA
    SX -->|TX SMA| A1(("TX"))
    A2(("RX")) -->|RX SMA| SX
```

## Examples

Each example is a complete project in its own folder: FPGA source, receiver, host tools and a write-up.

| # | Example | What it shows | FPGA board | Status |
|---|---------|---------------|------------|--------|
| 01 | [QPSK UART transmitter](examples/01-qpsk-uart-tx/) | Type text into a serial port, send it as 100 ksym/s QPSK at 433 MHz, read it back with GNU Radio | Z-Turn V2 (Zynq-7020) | Working |

<a href="examples/01-qpsk-uart-tx/"><img src="examples/01-qpsk-uart-tx/docs/block-design.svg" alt="Block design of example 01" width="100%"></a>

## Getting started

1. **Get a board.** Order it with the gerbers, BOM and placement file in [`hardware/fab`](hardware/fab/). [`hardware/README.md`](hardware/README.md) covers the order settings.
2. **Flash the STM32** over the 3-pin SWD header. See [`firmware/README.md`](firmware/README.md).
3. **Put an antenna or a 50 Ω load on the TX SMA, then apply power.** The firmware switches the transmitter and its PA on at start-up, at 446.1 MHz.
4. **Open the console** at 115200 8N1, type `freq 433`, then `stat` to check that both PLLs are locked.
5. **Run [example 01](examples/01-qpsk-uart-tx/).**

## Board at a glance

| | |
|---|---|
| Radio | Semtech SX1255, separate RX and TX PLLs, full duplex |
| Frequency | 400–510 MHz |
| Output power | up to about +7 dBm |
| Baseband interface | 1-bit ΣΔ I/Q in and out, clocked by the board at 36 MHz |
| Control | STM32G031F6P6, UART console on the PMOD |
| Supply | 3.3 V from the PMOD, 3.0 V on-board LDO |
| Connectors | 2 × SMA (RX, TX), 12-pin PMOD, 3-pin SWD |
| Size | 45.7 × 20.6 mm, 4 layers |

**PMOD pinout**, as printed on the back of the board:

| Row A | `CLK_OUT` | `CLK_IN` | `QIN` | `QOUT` | `GND` | `3V3` |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Row B** | `MCU_TX` | `MCU_RX` | `IIN` | `IOUT` | `GND` | `3V3` |

> **Check before you plug it in.** Make sure 3V3 and GND line up with your header and that the FPGA bank runs at 3.3 V. The SX1255 drives 3.0 V logic, which will damage a 1.8 V bank.

## Repository layout

```
hardware/     KiCad project, schematic PDF, gerbers, BOM, placement file
firmware/     STM32CubeIDE project: the serial control console
examples/     one folder per example, each self-contained
tools/        board bring-up: decode a logic-analyzer capture, no FPGA needed
docs/         console and firmware guides (Turkish), images
```

## Roadmap

- [ ] Testbenches for the example RTL
- [ ] AXI4-Stream backpressure through the whole transmit chain
- [ ] IQ and DC offset calibration, then 16QAM
- [ ] Receive example: CIC decimation and capture to memory
- [ ] BER curve over SNR

## Transmitting legally

Follow your local rules on power, duty cycle and antennas, also inside the 433 MHz ISM band. On the bench, use a cable and attenuators instead of an antenna, and put 30–40 dB in front of a spectrum analyzer or SDR input.

## Credits

- The form factor was inspired by [SX1257-PMOD](https://github.com/xil-se/SX1257-PMOD) by xil-se. Dand-IQ has its own circuit and layout; [`hardware/README.md`](hardware/README.md#credits) lists the two library parts that came from there.
- The GNU Radio receiver in example 01 is based on lesson 20 of Jason Gallicchio's [learnSDR](https://gallicchio.github.io/learnSDR/) course.

## License

| Part | License |
|------|---------|
| HDL, firmware, host tools, documentation | [MIT](LICENSE) |
| `hardware/` | [CERN-OHL-S-2.0](hardware/LICENSE) |
| `firmware/stm32g031/Drivers/` | STM32 HAL: BSD-3-Clause. CMSIS: Apache-2.0 |
| `examples/01-qpsk-uart-tx/gnuradio/` | MIT, [learnSDR notice](examples/01-qpsk-uart-tx/gnuradio/LICENSE.learnSDR) |
