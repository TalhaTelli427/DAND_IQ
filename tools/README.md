# Board tools

Check the receiver of a Dand-IQ board with a logic analyzer. No FPGA needed.

In Mode A the SX1255 puts its raw 1-bit ΣΔ stream on the PMOD pins. Capture `CLK_OUT`, `I_OUT` and `Q_OUT`, export the capture as CSV, and these scripts show the spectrum.

| Tool | What it does |
|------|--------------|
| `analyze.py` | Decodes one capture with an FFT. Finds the clock channel, sample rate and channel order by itself |
| `watch.py` | Watches the folder and runs `analyze.py` on every new CSV |

```bash
pip install numpy pandas matplotlib

cd tools
python analyze.py              # newest CSV in this folder
python analyze.py capture.csv  # a specific file
python watch.py
```

Tools that belong to one example are in that example's `host/` folder.
