# 01 · QPSK UART transmitter

Type text into a serial port. The FPGA packs it into frames, modulates it as QPSK and sends it at 433 MHz through the Dand-IQ board. A second SDR and GNU Radio turn it back into text.

| | |
|---|---|
| FPGA | Zynq-7020 (`xc7z020clg400-1`) on a MYIR Z-Turn V2, PL only |
| Modulation | Differential QPSK, 100 ksym/s, RRC α = 0.35 |
| Bandwidth | about 135 kHz |
| Input | UART, 57600 8N1 |
| Receiver | bladeRF and GNU Radio 3.10 |
| Tools | Vivado 2023.2, Python 3 |

## Block design

<img src="docs/block-design.svg" alt="Block design: UART, FIFO, framer, CRC32, serializer, QPSK mapper, RRC filters, sigma-delta modulators" width="100%">

Blue blocks are hand-written VHDL. Sand-coloured blocks are Xilinx IP. The figure shows the connections of [`design_1.bd`](fpga/bd/design_1/design_1.bd), which is the source of the top level.

## How it works

**1. Bytes arrive.** `uart_rx_wrapper` receives text and stores it in a 128-byte FIFO.

**2. They become frames.** `framer` builds a frame from whatever is in the FIFO and fills the rest with pseudo-random bytes. `crc32_wrapper` adds four CRC bytes.

```
┌──────┬──────┬───────┬──────────────────┬──────────────────────┐
│ 0x65 │ 0x65 │ INDEX │ payload, 32 byte │ CRC32, little-endian │
└──────┴──────┴───────┴──────────────────┴──────────────────────┘
 39 bytes, about 641 frames per second. INDEX = how many payload bytes are real data.
```

**3. Frames become symbols.** `serializer` cuts each byte into four 2-bit symbols. `qpsk_mapper` rotates the constellation by 0°, ±90° or 180° for each one, so the receiver does not need to know the absolute phase.

**4. Symbols become a waveform.** Two RRC filters, one each for I and Q, shape the symbols and raise the rate from 100 to 400 kS/s.

**5. The waveform becomes one bit.** Two first-order ΣΔ modulators turn each channel into a 36 Mbit/s stream. The SX1255 filters that stream back into an analog signal.

### Three design choices

- **One clock.** Everything runs on the SX1255's own 36 MHz `CLK_OUT`, so the FPGA and the radio cannot drift apart. 36 MHz ÷ 57600 is exactly 625, so the UART has no baud error either.
- **The end sets the pace.** The last stage asks the one before it for data (the orange arrows). No block needs to know its own rate.
- **It never stops sending.** With no text to send, it sends padding. That keeps the receiver locked. The padding is random because a run of zeros would not move the constellation, and the receiver would lose its timing.

### Clock rates

| Signal | Rate | From |
|--------|------|------|
| System clock | 36 MHz | SX1255 `CLK_OUT` |
| ΣΔ input samples | 400 kS/s | 36 MHz ÷ 90 |
| Symbols | 100 ksym/s | 400 kS/s ÷ 4 |
| Bytes | 25 kB/s | 100 ksym/s ÷ 4 |

## Run it

### 1. Wire it up

| Dand-IQ | Z-Turn V2 FPGA pin | Signal |
|---------|--------------------|--------|
| `CLK_OUT` | T9 | `ext_clk` |
| `IIN` | Y7 | `I_out` |
| `QIN` | Y9 | `Q_out` |
| `3V3`, `GND` | 3.3 V, GND | supply |
| – | T11 | `rx_pin_0`, the text to send. From the TX pin of a 3.3 V USB-UART adapter |
| `MCU_TX`, `MCU_RX` | not used here | Radio console. Connect a second USB-UART adapter |

The PMOD also brings the radio console to the FPGA, but this design does not use it yet.

Connect the TX SMA to the receiver with a cable and 30–40 dB of attenuation.

### 2. Build the bitstream

From the top of the repository:

```bash
vivado -mode batch -source examples/01-qpsk-uart-tx/fpga/scripts/create_project.tcl
```

This creates `examples/01-qpsk-uart-tx/build/Dand_IQ.xpr`. Open it and generate the bitstream, or run this in the Tcl console:

```tcl
launch_runs impl_1 -to_step write_bitstream -jobs 8
```

### 3. Start the radio

In the [radio console](../../firmware/README.md#first-power-up), at 115200 baud:

```
freq 433
txpower 0
stat
```

Start with low power and raise it until the constellation is clean.

### 4. Receive

From `examples/01-qpsk-uart-tx`:

```bash
pip install pyserial
gnuradio-companion gnuradio/dandiq_rx.grc    # press Run
python host/hil_gui.py                       # set the COM port, press TESTİ BAŞLAT
```

`hil_gui.py` sends numbered packets to the FPGA, receives them back through the radio link and counts the losses. To read your own text in a terminal instead, run `python host/decoder.py --crc`.

<img src="docs/gnuradio-rx.jpg" alt="GNU Radio receiver with a locked QPSK constellation" width="100%">

## Results

| Measurement | Result |
|-------------|--------|
| Bit errors | 0 in 4.8 million bits (BER < 2.1 × 10⁻⁷) |
| Symbol errors | 0 in 2.4 million symbols |
| Packet loss | 0 of 908 467 packets ¹ |
| Occupied bandwidth | about 135 kHz, as expected from 100 ksym/s × 1.35 |
| Tone over the air | 40 dB SNR |

All measured at 433 MHz. The bit-error and packet tests ran over a cable with a strong signal, so they say nothing about range.

¹ Measured with the earlier 35-byte frame, before CRC32 was added.

<img src="docs/hil-testbench.jpg" alt="Test bench: 908467 packets sent, 908467 received" width="100%">

## Known issues

- **The CRC window starts one byte early.** `crc32_wrapper` counts the framer's reset value as the first byte of the first frame, and every frame after it stays shifted by one. On air, the 32nd payload byte comes after the CRC instead of before it. Text still decodes correctly at 57600 baud, because the UART never fills all 32 bytes. `ber.py --crc` rejects every frame.
- **No backpressure.** The chain is paced by `event_generator`, not by AXI4-Stream `tready`.
- **No testbenches yet.**

## Files

| Path | Contents |
|------|----------|
| [`fpga/rtl/uart`](fpga/rtl/uart/) | UART receiver |
| [`fpga/rtl/framing`](fpga/rtl/framing/) | Framer, CRC32, serializer, padding generator |
| [`fpga/rtl/modem`](fpga/rtl/modem/) | QPSK mapper, ΣΔ modulator and their AXI-Stream wrappers |
| [`fpga/rtl/common`](fpga/rtl/common/) | Tick generator, resets |
| [`fpga/ip`](fpga/ip/) | RRC filter coefficients |
| [`gnuradio`](gnuradio/) | Receiver flowgraph, based on [learnSDR](https://gallicchio.github.io/learnSDR/) lesson 20 |
| [`host`](host/) | Test GUI, command-line decoder, CRC checker |
