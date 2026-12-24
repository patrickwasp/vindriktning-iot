# vindriktning-iot

A replacement circuit board for the IKEA VINDRIKTNING air quality sensor. It adds CO2,
temperature, humidity, ambient light, four colour LEDs and a switchable fan, and connects to
Home Assistant with [ESPHome](https://esphome.io).

## Set up a board

1. Plug it into any USB power supply. The LEDs sweep green, then pulse blue until Wi-Fi is set.
2. Give it your Wi-Fi, in whichever way suits you:
   - **Home Assistant app:** on your phone, with Bluetooth on, go to Settings → Devices & services →
     Add integration and pick the board.
   - **Home Assistant itself:** if it has Bluetooth, the board shows up under Settings → Devices & services.
   - **Any phone or computer:** join the Wi-Fi network `vindriktning-iot-…` and follow the page that opens.
3. Home Assistant then finds the board on your network. Choose Add, and it sets up an encryption key by itself.

New firmware shows up in Home Assistant as an update.

To move a board to another home, unplug it and plug it back in five times, leaving less than
10 seconds in between. That clears its Wi-Fi and encryption key.

## Change the firmware

ESPHome Device Builder offers to take control of a board on your network. It then builds from
[`firmware/vindriktning-iot.yaml`](firmware/vindriktning-iot.yaml), and you can change or add anything.
To stop anyone else on your network from installing firmware on it, add this to your copy:

```yaml
ota:
  - id: !extend ota_esphome
    encryption:
```

## Firmware for a blank board

A new board needs its first firmware over USB. Either use the
[install page](https://patrickwasp.github.io/vindriktning-iot/) in Chrome or Edge, or build it:

```bash
cd firmware
python3 -m venv .venv && .venv/bin/pip install esphome==2026.12.2
.venv/bin/esphome run vindriktning-iot.factory.yaml --device /dev/ttyACM0
```

## Release an update

On GitHub, open Actions → Firmware → Run workflow on `main`, and enter a version number and what
changed. Every board then offers it as an update within about six hours.

## Board revisions

| | Rev 1 (`pcb/vindriktrning-esp32-s3`) | Rev 2 (`pcb/vindriktning-iot-rev2`) |
| --- | --- | --- |
| PM2.5 sensor | Q2 is miswired. [Two ways to fix it](docs/pm25-bodge.png) | Q2 is wired correctly |
| Fan plug | Swap the two wires in the IKEA plug | IKEA plug fits as it is |
| Fan drive | Weak (R3 is 100k) | Full (R3 is 1k) |

Both use the same firmware. PM2.5 isn't in it yet. Rev 2 has not been made or tested yet.
Its JLCPCB order files are in `pcb/vindriktning-iot-rev2/jlcpcb`.
