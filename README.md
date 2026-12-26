# Insulinometer Interface

A desktop interface for a university measurement lab (University of Naples Federico II, 2024-2025). It connects to an ESP32 board over Bluetooth Low Energy or USB serial, starts an acquisition and plots the values as they arrive. The interface is in Italian.

![Data screen with three live plots, a table of values and the acquisition controls](docs/data-screen.png)

*The screenshot uses test values.*

## What works

- Scan for Bluetooth devices, connect, and start or stop an acquisition.
- Check the input: voltage from 10 to 500 mV, frequency from 1 Hz to 100 kHz, single or sweep mode.
- Update three plots and a table live, and mark points by clicking on a plot.
- Change the blink period of the board's LED over USB serial.

## What is still a prototype

- **The values are not impedance measurements.** The board sends its chip temperature, and the app adds a random variation of up to 10 units to test the plots.
- The magnitude, phase and Nyquist plots therefore show the same test series.
- Voltage and frequency are checked but not sent to the board.
- The *Save Data* button does not save yet.

## Run it

You need Python 3.10 or later with Tkinter.

```
pip install -r requirements.txt
python insulinometer.py
```

For Bluetooth, upload `firmware/TermometroWireless` to an ESP32 with the Arduino IDE. For USB serial, upload `firmware/blink`.

## Files

| Path | Content |
| :-- | :-- |
| `insulinometer.py` | The application |
| `firmware/TermometroWireless` | ESP32 Bluetooth server |
| `firmware/blink` | ESP32 serial blink test |
| `tools/ble_test_server.py` | Experimental Bluetooth test server for Linux |

## Authors

Built by [AidenOXis](https://github.com/AidenOXis) with [the other contributors](https://github.com/AidenOXis/Python-Interface/graphs/contributors). The later clean-up, bug fixes and this README were made with Claude (Anthropic).

## License

[Apache 2.0](LICENSE)
