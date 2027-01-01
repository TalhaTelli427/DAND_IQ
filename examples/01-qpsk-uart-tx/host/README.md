# Host tools

They read the symbols that the GNU Radio receiver sends to UDP `127.0.0.1:2345`.

| Tool | Use it to |
|------|-----------|
| `hil_gui.py` | Test the whole link: sends numbered packets, receives them back, counts losses |
| `decoder.py` | Read the received text in a terminal, or run the same test without a GUI |
| `ber.py` | Check the CRC of every frame and drop the bad ones. Prints frame count, sync errors and throughput |

```bash
pip install pyserial

python hil_gui.py
python decoder.py --crc                     # listen only
python decoder.py --crc --tx-port COM3      # also send test packets
python ber.py --crc --istatistik            # print frame statistics every 2 s
```

**`--crc` tells the tools that frames carry a CRC32** (39 bytes instead of 35). The FPGA design in this example always adds one, so keep it on. In the GUI it is the `CRC32` checkbox.

The frame settings (`0x65 0x65` sync, 3-byte header, 32-byte payload) are repeated at the top of each script. Change them together.
