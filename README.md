### I work on AI that designs chips and learns from the designs it has already checked.

These results are public, and you can check each of them with one command:

| Result | Where | Check it |
|---|---|---|
| Circuits for 73 functions of the IWLS 2025 contest, with fewer AND gates than any published ones I could find | [iwls-smaller-circuits](https://github.com/jaberfooladi/iwls-smaller-circuits) | `python3 check.py` |
| Thirteen bug reports to open chip design projects, each with a test that shows the error and a proposed change | [rtl-bug-tests](https://github.com/jaberfooladi/rtl-bug-tests) | `./run.sh` |
| An open chip design for Tiny Tapeout: four small engines speak UART, SPI, I2C, CAN, USB and other protocols from firmware, and pin edges can be tied to deadlines that the chip meets or reports as missed | [metronome](https://github.com/jaberfooladi/metronome) | `python3 test/run_model.py` |
| A small language model that went from 34 % to 92 % correct circuits on new versions of its training tasks | [eda-rlvr](https://github.com/jaberfooladi/eda-rlvr) | `python3 check.py` |

I did not enter the IWLS contest, the search may start from a published circuit, and AND gates are not chip area.

Did you get a bug report from me? If I got something wrong, or the design is meant to behave that way, please tell me there and I will correct it.
