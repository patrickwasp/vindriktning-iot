# vindriktning-iot

A replacement circuit board for the IKEA VINDRIKTNING air quality sensor. It adds CO2,
temperature, humidity, ambient light and a switchable fan, shows the air quality on four colour
LEDs, and connects to Home Assistant with [ESPHome](https://esphome.io).

## Set up a board

1. Plug it into any USB power supply. The lights sweep white, then pulse blue until Wi-Fi is set.
2. Give it your Wi-Fi, in whichever way suits you:
   - **Home Assistant app:** on your phone, with Bluetooth on, go to Settings → Devices & services. The
     board is under Discovered on that page, not under Add integration.
   - **Home Assistant itself:** if it has Bluetooth, the board shows up in the same place on any device.
   - **Any phone or computer:** join the Wi-Fi network `vindriktning-iot-…` and follow the page that opens.
3. Home Assistant then finds the board on your network. Choose Add, and it sets up an encryption key by itself.

New firmware shows up in Home Assistant as an update.

To move a board to another home, unplug it and plug it back in five times, leaving less than
10 seconds in between. That clears its Wi-Fi and encryption key.

## What the lights mean

| Lights | Air | CO2 | PM2.5 | Humidity |
| --- | --- | --- | --- | --- |
| Green | Good | up to 1000 ppm | up to 15 µg/m³ | 20–60% |
| Yellow | Fair | up to 1500 ppm | up to 30 µg/m³ | below 20%, or up to 70% |
| Orange | Poor | up to 2000 ppm | up to 60 µg/m³ | above 70% |
| Red, pulsing | Bad | above 2000 ppm | above 60 µg/m³ | |

The worst reading sets the colour, so good humidity can't hide smoke. A dim white pulse means there
is no reading yet. Home Assistant also gets a score from 0 to 100 (100 is clean) and the main concern,
such as "Stuffy air (CO2)". Dim the lights or switch them off there with **Air quality light**.

On a board with a light sensor, the lights also follow the room: a faint glow in the dark, up to the
brightness you set in Home Assistant when it's bright. This starts by itself after a minute of light.

The board warms its own sensor by about 7 °C, which the firmware takes off. That was measured on one
board, so if a thermometer beside yours disagrees, change `temperature_offset`.

1000 ppm is [Health Canada's limit for CO2 in homes](https://www.canada.ca/en/health-canada/services/publications/healthy-living/residential-indoor-air-quality-guidelines-carbon-dioxide.html),
and 15 µg/m³ is the World Health Organization's 24-hour guideline for PM2.5. The PM2.5 lines at 30 and
60 are where British Columbia's smoke index turns to moderate and high risk.

**Green does not mean safe from carbon monoxide, radon or gas leaks.** The board can't detect them.
Keep your carbon monoxide alarm.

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

Both use the same firmware. PM2.5 starts to count once the board can hear the sensor, and is unknown
until then. Rev 2 has not been made or tested yet.
Its JLCPCB order files are in `pcb/vindriktning-iot-rev2/jlcpcb`.
