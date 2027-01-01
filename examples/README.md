# Examples

Every example is a complete, self-contained project for the Dand-IQ PMOD. Start with 01.

| # | Example | Direction | FPGA board | Status |
|---|---------|-----------|------------|--------|
| 01 | [QPSK UART transmitter](01-qpsk-uart-tx/) | TX | Z-Turn V2 (Zynq-7020) | Working |

## Layout of an example

```
NN-short-name/
├── README.md     what it does, block design, how to run it, results
├── fpga/         rtl/  bd/  ip/  constraints/  scripts/create_project.tcl
├── gnuradio/     receiver or transmitter flowgraph, if it needs one
├── host/         PC-side scripts
└── docs/         block-design.svg and photos
```

Generated files stay out of git. `create_project.tcl` rebuilds the Vivado project into the example's own `build/` folder.

## Adding one

1. Copy the layout above into the next number, for example `02-…`.
2. Draw the block design and put it near the top of the README.
3. Add a row to the table here and to the one in the [main README](../README.md#examples).
