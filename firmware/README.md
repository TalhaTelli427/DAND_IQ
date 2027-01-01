# Firmware

A serial console on the STM32G031 that controls the SX1255: frequency, gain, mode and raw registers. It never touches the I/Q data, which goes straight to the FPGA.

Turkish guides: [using the console](../docs/KULLANIM.md) · [how the code works](../docs/KOD_REHBERI.md)

## Build and flash

1. In STM32CubeIDE choose **File → Open Projects from File System** and pick `firmware/stm32g031`.
2. Build it. The CubeMX file, HAL drivers and linker script are included.
3. Flash it over the 3-pin SWD header: `GND`, `SWCLK`, `SWIO`.

To use the console in your own project, copy `Core/Src/main.c` over the generated one and check three settings in CubeMX:

- USART2 global interrupt enabled. Without it no command is received.
- SPI1 NSS disabled, with CS as a normal GPIO.
- USART2 at 115200 8N1.

## First power-up

> **Connect an antenna or a 50 Ω load to the TX SMA before you apply power.** The firmware enables RX, TX and the PA at start-up, at 446.1 MHz.

The console UART is on the PMOD, next to the I/Q signals. There are two ways to reach it:

- **Through the FPGA.** Connect `MCU_TX` and `MCU_RX` to your FPGA board's own USB-UART in the top level. Your design can also send the commands itself.
- **Directly.** Connect a 3.3 V USB-UART adapter: its RX to `MCU_TX`, its TX to `MCU_RX`, and GND to GND.

Open a terminal at **115200 8N1, local echo off**. Then:

```
freq 433        tune RX and TX to 433 MHz
txpower 0       lowest TX power
stat            both PLLs should be locked
```

To keep the transmitter quiet, type `pa off` and `tx off`.

## Commands

Commands are not case-sensitive. The prompt shows the mode and frequency, for example `[RX 433.000 MHz] >`.

| Command | What it does |
|---------|--------------|
| `help` | List the commands |
| `stat` | Status: PLL lock, mode, frequencies, gains, chip ID |
| `info` | Dump registers 0x00–0x13 |
| `mon on/off` | Print the status every second |
| `freq <MHz>` | Tune RX and TX. `freq rx` and `freq tx` tune one of them |
| `rx on/off`, `tx on/off`, `pa on/off` | Switch each chain. `tx off` also drops the PA |
| `txpower <0-15>` | TX power with one number |
| `txgain <dac 0-3> <mix 0-15>` | TX gain, both stages |
| `rxgain <lna 1-6> <pga 0-15>` | RX gain |
| `standby`, `sleep` | Crystal only (`CLK_OUT` keeps running), or everything off |
| `rd <addr>`, `reg <addr> <val>` | Read or write a register |
| `reset` | Reset the radio and start it again |

**RX gain.** The LNA steps are uneven: `1` = 0 dB, `2` = −6, `3` = −12, `4` = −24, `5` = −36, `6` = −48 dB. If a signal is too strong, lower the PGA first. If it is still distorted, lower the LNA.

## If the radio does not start

| Message points to | Check |
|---|---|
| No SPI answer (`VER=0x00` or `0xFF`) | MOSI, MISO, SCK, CS, supply, RESET |
| XOSC not locked | Solder joints of the crystal and its 12 pF capacitors |
| PLL not locked | Frequency inside 400–510 MHz |
