# SHC-OnStepX firmware — ready-to-flash binaries (v1.0)

Pre-built firmware for the hand controller (ESP32 DevKit, 4 MB flash). No build tools needed.

| File | Display | Write at |
|---|---|---|
| `SHC-OnStepX_v1.0_3.5in_ILI9488_full.bin` | **3.5″ MSP3520 (ILI9488)** — the display of the 3.5″ enclosure | `0x0` |
| `SHC-OnStepX_v1.0_3.5in_ILI9488_app.bin` | same, application only (update) | `0x10000` |
| `SHC-OnStepX_v1.0_2.8in_ILI9341_full.bin` | 2.8″ MSP2807 (ILI9341), older alternative | `0x0` |
| `SHC-OnStepX_v1.0_2.8in_ILI9341_app.bin` | same, application only (update) | `0x10000` |
| `SHA256SUMS.txt` | checksums of the files above | |

**First flash: use a `_full.bin` at address `0x0`** (bootloader + partition table + application in one image).
To update a unit that already runs this firmware, the `_app.bin` at `0x10000` is enough; the settings stored
on the hand controller are kept either way (nothing below erases the NVS area unless you choose "Erase flash").

## What these binaries contain

The default settings of [`Config.h`](https://github.com/christm45/shc-onstepx-remote) as shipped, with a neutral site:

- Wi-Fi: joins OnStepX's own access point — network `OnStep`, password `password`, address `192.168.0.1`,
  LX200 TCP port `9999` (OnStepX factory values, `SERIAL_IP_MODE WIFI_ACCESS_POINT`).
- Default site: Paris (48.8566 N, 2.3522 E, 35 m), UTC+1 with European summer time. Use the GPS or the
  settings screens to set your own site.
- ASCOM bridge on port 4030.

Router mode (hand controller and OnStepX both on your home network), another access point name or password,
or other compile-time options need a build from the source with your own `Config.h`.

## Flashing from a browser (Windows, macOS, Linux — Chrome or Edge)

1. Plug the ESP32 DevKit into the computer with a **data** USB cable. If no serial port appears, install the
   USB driver of its USB chip (CP210x or CH340, printed on the chip next to the USB socket).
2. Open **https://espressif.github.io/esptool-js/**, set the baud rate to 921600 and click **Connect**,
   then choose the DevKit's port.
3. Under *Flash Address* enter `0x0` and choose `SHC-OnStepX_v1.0_3.5in_ILI9488_full.bin`
   (or the 2.8″ file). Click **Program**.
4. When it says it is done, press the DevKit's **EN** (reset) button. The touch panel calibrates itself at the
   first start-up.

If *Connect* fails, hold the DevKit's **BOOT** button while clicking *Connect*, release it when the
connection is made.

## Flashing with esptool (command line)

```
pip install esptool
esptool.py --chip esp32 --baud 921600 write_flash 0x0 SHC-OnStepX_v1.0_3.5in_ILI9488_full.bin
```

Add `--port COM5` (Windows) or `--port /dev/ttyUSB0` (Linux) if esptool does not find the board by itself.
Update only: `esptool.py --chip esp32 --baud 921600 write_flash 0x10000 SHC-OnStepX_v1.0_3.5in_ILI9488_app.bin`.

On Windows, Espressif's *Flash Download Tool* works too: chip ESP32, one line with the `_full.bin` at `0x0`,
SPI speed 40 MHz, SPI mode DIO.

## Check the download

```
sha256sum -c SHA256SUMS.txt                       # Linux / macOS
certutil -hashfile SHC-OnStepX_v1.0_3.5in_ILI9488_full.bin SHA256   # Windows
```

## Build details

Arduino-ESP32 2.0.17 (PlatformIO `espressif32`), environments `hc_tft` (3.5″) and `hc_tft_28` (2.8″),
partition scheme *Huge APP* (3 MB application, no OTA). Flash parameters of the full image: DIO, 40 MHz, 4 MB.

License: GNU GPL v3.0 or later, as the rest of this repository (see [LICENSE](../../LICENSE)).
