<div align="center">

<img src="docs/banner.png" alt="ZED-F9P RTK GPS module" width="100%"/>

**A 60 mm round, 2-layer RTK GPS + compass module for drones: u-blox ZED-F9P multi-band GNSS, HMC5883L magnetometer, SMA antenna input and a single 8-pin GH1.25 cable to the flight controller.**

![GNSS](https://img.shields.io/badge/GNSS-u--blox%20ZED--F9P-0ea5e9?style=for-the-badge)
![RTK](https://img.shields.io/badge/RTK-centimetre%20level-22c55e?style=for-the-badge)
![Compass](https://img.shields.io/badge/compass-HMC5883L-8b5cf6?style=for-the-badge)
![Layers](https://img.shields.io/badge/PCB-2%20layer-f97316?style=for-the-badge)
![EasyEDA](https://img.shields.io/badge/EasyEDA-Pro-1677FF?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

## 🔥 Why it hits different

- 🛰️ **Centimetre-level positioning:** the ZED-F9P is a multi-band (L1/L2) RTK receiver, the same chip used in survey-grade drone GPS units.
- 🧭 **Compass on board:** HMC5883L on I²C, the same bus ArduPilot and PX4 already scan for an external compass.
- 🔌 **One cable:** power, GPS UART, the RTK correction input and the compass all on one GH1.25 8-pin connector.
- 🟢 **Status at a glance:** LEDs for the time pulse (fix) and RTK status.

## Board

<table>
<tr>
<td width="45%"><img src="docs/pcb_layout.png" alt="PCB layout"/></td>
<td width="55%"><img src="docs/schematic.png" alt="Schematic"/></td>
</tr>
<tr>
<td><sub><b>Layout:</b> ZED-F9P (U1) at the top, SMA antenna connector (U2) in the centre, compass (U3), 3.3 V regulator (U4) and GH connector (CN1) at the bottom edge. Two GND mounting holes, 46.1 mm apart.</sub></td>
<td><sub><b>Schematic:</b> one sheet.</sub></td>
</tr>
</table>

## How it works

```text
 GH1.25 8-pin ─┬─ +5V ──► TLV75533 LDO ──► +3.3 V ──┬──► ZED-F9P (VCC, V_BCKP)
               │                                    └──► HMC5883L
               ├─ GPS_TX1 ◄──── UART1 TX ── ZED-F9P ──── RF_IN ◄── SMA ◄── GNSS antenna
               ├─ GPS_RX1 ────► UART1 RX     │   │
               ├─ GPS_RX2 ────► UART2 RX (RTCM corrections in)
               ├─ EXT     ────► EXTINT       │   └─ TIMEPULSE ──► LED (fix)
               ├─ SDA/SCL ◄───► HMC5883L     └───── RTK_STAT ───► LED (RTK)
               └─ GND
```

## Connector pinout (CN1, GH1.25 8-pin)

| Pin | Signal | Direction | Notes |
|---|---|---|---|
| 1 | +5V | in | Supply from the flight controller |
| 2 | GND | | |
| 3 | GPS_TX1 | out | ZED-F9P UART1 TX → flight controller RX |
| 4 | GPS_RX1 | in | Flight controller TX → ZED-F9P UART1 RX (config / RTCM) |
| 5 | EXT | in | ZED-F9P EXTINT (external interrupt / time mark) |
| 6 | GPS_RX2 | in | ZED-F9P UART2 RX, a second input for RTK corrections from a radio |
| 7 | SDA | I/O | Compass I²C data, 4.7 kΩ pull-up on board |
| 8 | SCL | in | Compass I²C clock, 4.7 kΩ pull-up on board |

Shield tabs 9 and 10 are tied to GND. Check the pin order against your flight controller's GPS port before making a cable: GH 8-pin ports are not all wired the same way.

## Parts

| Ref | Part | Role |
|---|---|---|
| U1 | **u-blox ZED-F9P-04B** | Multi-band RTK GNSS receiver |
| U2 | SMA edge connector (HL-SMA-KE-02) | Antenna input |
| U3 | **HMC5883L** | 3-axis magnetometer (I²C) |
| U4 | **TI TLV75533** | 5 V → 3.3 V, 500 mA LDO |
| LED1 | 19-237 multi-colour LED | Time-pulse and RTK status |
| CN1 | GH1.25 8-pin | Flight controller cable |

Full list with LCSC part numbers: [`BOM.csv`](BOM.csv).

## Files

| File | What |
|---|---|
| [`easyeda/zed-f9p-rtk-gps-module.epro2`](easyeda/) | EasyEDA Pro project (schematic + PCB). Open it with File → Open → EasyEDA Pro project |
| [`BOM.csv`](BOM.csv) | Bill of materials grouped by value, with LCSC numbers |
| [`docs/`](docs) | Schematic and layout images |

## Before you order

- **Antenna power:** the ZED-F9P's `VCC_RF` pin isn't connected, so there is no DC bias on the SMA. Most RTK antennas are **active** and need 3.3–5 V on the coax. Either use an antenna that takes power another way, or add a bias feed (`VCC_RF` → series resistor + RF choke → `RF_IN`, as shown in the u-blox ZED-F9P integration manual) before ordering.
- **Backup supply:** `V_BCKP` is tied to +3.3 V, so the receiver forgets its almanac at power-off and every start is a cold start. A small backup cell or supercap on `V_BCKP` gives much faster fixes.
- **RF trace:** on a 2-layer board, keep the SMA → `RF_IN` trace short (it is) and sized as a 50 Ω coplanar waveguide for your board thickness.
- **Compass placement:** keep the board away from power wires and motors. The magnetometer reads every nearby current.
- **Firmware setup:** for ArduPilot, set `GPS_TYPE = 17/18` for moving-baseline setups or `GPS_TYPE = 1` (auto) for single-unit RTK, and send corrections over MAVLink (`GPS_INJECT_TO`) or into UART2 from a telemetry radio.

## Applications

- Centimetre-level positioning for mapping and survey drones
- Precision landing and accurate waypoint missions
- RTK base or rover for ArduPilot moving-baseline yaw
- Agriculture and surveying robots

## FAQ

<details><summary><b>How accurate is RTK?</b></summary>

With corrections from a base or NTRIP caster, the ZED-F9P reaches about 1 cm + 1 ppm horizontally.

</details>

<details><summary><b>Does it plug into a Pixhawk?</b></summary>

Yes, the GH1.25 8-pin cable follows the common GPS + compass pinout (5 V, TX, RX, SDA, SCL, GND).

</details>

## Related searches

If you were looking for any of these, you are in the right place: **ZED-F9P RTK GPS PCB** · **DIY RTK GPS drone** · **u-blox F9P module** · **RTK GNSS Pixhawk** · **centimeter GPS drone** · **ZED-F9P EasyEDA**.


## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/uart-to-can-gps-adapter"><img src="https://raw.githubusercontent.com/Prateek-elec/uart-to-can-gps-adapter/main/docs/banner.png" alt="UART-to-CAN GPS adapter"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/uart-to-can-gps-adapter">UART-to-CAN GPS adapter</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/custom-flight-controller-pcb/main/docs/banner.png" alt="STM32F405 flight controller"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb">STM32F405 flight controller</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/ardupilot-log-doctor"><img src="https://raw.githubusercontent.com/Prateek-elec/ardupilot-log-doctor/main/docs/banner.png" alt="ArduPilot Log Doctor"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/ardupilot-log-doctor">ArduPilot Log Doctor</a></b></sub></td>
</tr>
</table>

## License

MIT, see [LICENSE](LICENSE).

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=ZED-F9P%20RTK%20GPS%20module%2C%20open%20source%20on%20GitHub&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fzed-f9p-rtk-gps-module)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fzed-f9p-rtk-gps-module)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>

---

<div align="center" id="support-this-project">

### ⭐ If this project helped you, give it a star

Stars help other engineers find it. Questions or ideas? Open an [issue](https://github.com/Prateek-elec/zed-f9p-rtk-gps-module/issues).

[![GitHub stars](https://img.shields.io/github/stars/Prateek-elec/zed-f9p-rtk-gps-module?style=social)](https://github.com/Prateek-elec/zed-f9p-rtk-gps-module/stargazers)
[![Share on X](https://img.shields.io/badge/Share-on%20X-000000?style=flat-square&logo=x)](https://twitter.com/intent/tweet?text=Check%20out%20zed-f9p-rtk-gps-module%20by%20%40Prateek-elec%20on%20GitHub%20&url=https%3A//github.com/Prateek-elec/zed-f9p-rtk-gps-module)
[![Share on LinkedIn](https://img.shields.io/badge/Share-on%20LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A//github.com/Prateek-elec/zed-f9p-rtk-gps-module)

**Need a PCB like this designed?** [I'm available for freelance work](mailto:prateeksarkar07@gmail.com?subject=Freelance%20PCB%20design) · [More projects](https://github.com/Prateek-elec)

</div>
