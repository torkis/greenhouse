# Greenhouse controller for Home Assistant

An ESP32-S3 based controller for a small polycarbonate greenhouse, running ESPHome: two triac-switched heating zones for raising seedlings in early spring, a fan for summer ventilation and a grow light, with a watchdog main relay that switches every 230 V output off if the firmware stops.

📖 Project page: **https://torkis.me/projects/greenhouse/** ([magyarul](https://torkis.me/hu/projects/greenhouse/))

![PCB layout](docs/images/pcb-layout.png)

> [!WARNING]
> This board switches **230 V mains**. Build and install it only if you are qualified to work with mains voltage, in a closed plastic enclosure, behind a circuit breaker and an RCD.

## Overview

- **2 heating zones**: 230 V heating cable (about 60 W, max. 200 W per zone), BT136 triacs driven by MOC3041 zero-cross optotriacs, PID control on the soil temperature.
- **Fan**: a 200 W single-phase fan through an Omron G2RL relay, with a snubber.
- **3 external relay outputs** (12/24 V low-side): the grow light (a Mean Well HLG-240 LED driver) is switched by an external 30 A relay, on a schedule.
- **Watchdog main relay**: RL1 breaks L and N of every 230 V output. It is held by a charge pump fed by a 10 kHz signal, so it drops out if the firmware hangs.
- **Sensors**: 2 × DS18B20 soil probes, air temperature and humidity from a Xiaomi BLE thermometer.
- The window is opened by a passive wax actuator, so there is no output for it.

## Repository layout

| Path | Content |
|---|---|
| `docs/greenhouse-schematic.pdf` | Schematic + PCB print |
| `docs/bom.csv` | Bill of materials with notes |
| `docs/images/` | Schematic and PCB layout previews |
| `production/greenhouse-gerber.zip` | Gerber and drill files |
| `esphome/` | ESPHome configuration |

Ready-to-order files are attached to every [release](https://github.com/torkis/greenhouse/releases/latest).

## Installation

- The controller sits in a dry, unheated garden shed about 2 m from the greenhouse, in a small modular DIN-rail enclosure. Only the switched outputs go to the greenhouse (H07RN-F 5G or 7G 1.5 mm² cable).
- The enclosure is fed by a single B6 circuit breaker (C6 if the inrush current of the light trips it). The RCD (30 mA) and the Type 2 surge arrester are in the house distribution board.
- PE does not come to the board: it is distributed on DIN terminal blocks in the enclosure. SW_N is also taken out with one wire to a DIN terminal block and distributed there (fan, 2 heating zones, light).
- Each heating zone has a **KSD301 NC 45 °C bimetal thermostat** in series in the greenhouse, which cuts the heating independently of the firmware.

## Power supply

- P1: 12-24 V DC from an external Mean Well DIN rail supply (12 V HDR-15-12 in my build). D1 SMAJ24A TVS, C1 220 µF buffer.
- The relay coils (RL1, RL2) and the external relays run from VIN, so their coil voltage must match it (12 V in my build).
- U1 MP1584EN module set to 3.3 V (VCC). The trimmer of the module is replaced by fixed resistors: 8.2 k bottom, 47 k ∥ 56 k (≈ 25.5 k) top, ≈ 3.29 V. **Check the output voltage without load before fitting the module!**

## Watchdog main relay (RL1)

- RL1 G2RL-24 (2 poles) breaks both L and N. Every 230 V output (heating, fan, light) gets its supply through it (SW_L, SW_N).
- Charge pump drive: IO12 10 kHz LEDC signal → R4 100 Ω → C5 1 µF → D2 BAT54S → C6 22 µF → R5 1 k → Q1 BC817-40. If the PWM stops (or the pin is stuck high or low), C6 discharges and RL1 drops out.
- R15 V275LA10P varistor across L-N, before RL1.
- Switching order in the firmware: RL1 first, about 150 ms later the output; when switching off the other way round. So the inrush current is carried by the output relay, not the main relay.

## Outputs

- **Fan (RL2)**: G2RL-24 with its two poles in series (SW_L → L2) for a larger contact gap with the inductive load. Snubber C9 100 nF X1 + R16 100 Ω across the output.
- **Heating (TR1, TR2)**: Q6/Q8 BC817-40 drive the MOC3041M LEDs (R22/R27 82 Ω, about 20-25 mA). Power side: SW_L → R23/R28 360 Ω → MOC → gate, R24/R29 360 Ω gate-MT1 (1206). Q7/Q9 BT136S-800E (DPAK) with MT2 on a shared copper area of about 4 cm² for cooling. At 200 W a zone draws about 0.87 A, about 1 W dissipation per triac.
- **External relays (OUT3-OUT5)**: Q3-Q5 BC817-40 low-side switches with S1M flyback diodes on the board, for e.g. Rayex L90 relays (12 V coil, 30 A 240 V). The light's relay takes its COM from SW_L and the light's N from SW_N, so the watchdog switches the light off as well. The inrush current of the HLG-240 (75 A / 570 µs) is carried by this relay.

## DS18B20 soil probes

- Normal 3-wire supply (no parasite mode), one probe per GPIO, so no addresses are needed.
- VDD through 100 Ω with 100 nF (short-circuit protection), DQ with a 4.7 k pull-up, 100 Ω towards the GPIO and a PESD3V3 ESD diode at the connector.
- Route the probe cables away from the 230 V wires.

## Connectors

| Connector | Pins (as printed on the board) |
|---|---|
| P1 | +12-24V, GND |
| P2 230V | N, L |
| P3 | TR1 (heating 1), TR2 (heating 2), L2 (fan), SW_L, SW_N |
| P4 OUT3-5 | V+ (VIN), OUT3, OUT4, OUT5 |
| P5 OW1 / P6 OW2 | +, data, − (DS18B20) |
| J3 UART | +, R, T, − |
| J1 RST / J2 BOOT | reset / bootloader |

## GPIO map (ESP32-S3-WROOM-1-N4)

| Function | GPIO |
|---|---|
| SW1 watchdog (RL1) | IO12 |
| SW2 fan (RL2) | IO11 |
| SW3-SW5 external relays (OUT3-OUT5) | IO21, IO14, IO13 |
| SW6 heating 1 (TR1) | IO10 |
| SW7 heating 2 (TR2) | IO9 |
| OW1 / OW2 (DS18B20) | IO39 / IO38 |
| LED (LD1) | IO8 |
| UART RXD / TXD (J3) | RXD0 / TXD0 |

## Firmware

ESPHome with the esp-idf framework. Copy `esphome/secrets.example.yaml` to `secrets.yaml`, set the MAC address of your BLE thermometer (`ble_thermo_mac`) and flash it through J3 (hold BOOT while resetting).

- **Outputs enabled** main switch: off switches every output and RL1 off; the requests are kept.
- **Heating**: one PID climate per zone on its soil probe, with a 60 s slow PWM on the triac, and an autotune button. A zone is blocked if its probe gives no data (or the 85 °C power-on value) or reads above 35 °C.
- **Fan**: Off / On / Automatic mode, with switch-on temperature and hysteresis; in automatic mode at least 3 minutes on or off. If the BLE thermometer data is older than 15 minutes, the fan runs.
- **Light**: switch plus an optional daily schedule (switch-on and switch-off time).
- The air thermometer is a Xiaomi LYWSD03MMC with the [pvvx firmware](https://github.com/pvvx/ATC_MiThermometer).

### Flashing

The first upload goes over a serial cable, after that ESPHome updates over Wi-Fi (OTA). I use a CP2102 USB-UART module (3.3 V logic):

- Power the board from its own supply and leave the adapter's 3.3 V / 5 V pin unconnected: the CP2102's 3.3 V output gives only about 100 mA, too little for the ESP32-S3, and it would work against the board's own 3.3 V.
- Connect only three wires to J3 UART: adapter TX → RXD, adapter RX → TXD, GND → GND (J3: 1 VCC, 2 RXD, 3 TXD, 4 GND).
- Download mode: short the J2 BOOT pins, then short J1 RST briefly (or switch the power on with BOOT shorted).
- Upload with `esphome run greenhouse.yaml --device /dev/ttyUSB0`, then remove the BOOT short and reset the board (J1 RST).

## Manufacturing notes

- At least 6 mm between the 230 V and the low-voltage parts, at least 2.5 mm between the 230 V nets. The main current path (L, N, SW_L, SW_N) is 100 mil wide, the outputs 60 mil.
- The bottom-right mounting hole is about 6 mm from the 230 V track: use a plastic enclosure and plastic standoffs.
- After assembly, coat the 230 V side and the isolation gaps (triacs, MOC3041s) with conformal coating. 6-6.5 mm is enough creepage for reinforced insulation at 230 V in a dry place (pollution degree 2: 5 mm), but the shed is unheated and condensation is possible, which would need 8 mm (pollution degree 3). The coating protects the surface (IEC 60664-3).
- The bottom copper is cut out under the module antenna.
- The two pin rows of the MOC3041s are 6.5 mm apart, so no slot is needed under them.

## License

- Hardware (`docs/`, `production/`): [CERN-OHL-P-2.0](LICENSES/CERN-OHL-P-2.0.txt)
- Firmware (`esphome/`): [MIT](LICENSES/MIT.txt)
