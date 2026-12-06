# Field_Instrument_Reference

Centralized vendor datasheets, register manuals, board schematics, pin maps, and third-party technical articles for the **Field Instrument Ecosystem**. Keeping vendor PDFs and reference papers in one curated repository eliminates multi-repo duplication and prevents link-rot while keeping [`Field_Instrument_Core`](https://github.com/rguilmet/field-instrument-core) and instrument firmware repositories lightweight.

---

## Ecosystem Repositories
* **Shared Firmware Core & Authored Hardware Specs:** [`Field_Instrument_Core`](https://github.com/rguilmet/field-instrument-core) (`e220-reference.md`, `fic_companion_protocol.md`, shared BSP/drivers/math)
* **RTK GNSS Survey Rover (`3.5B`):** [`RTK_Rover`](https://github.com/rguilmet/RTK-Rover)
* **Spatial Magnetic Gradiometer (`3.49 v3`):** [`Magnetic_Field_Scanner`](https://github.com/rguilmet/Magnetic-Field-Scanner) *(adjust link if local/private)*
* **Differential Pressure & Light Meter (`2.8B`):** [`Differential_Pressure_Meter`](https://github.com/rguilmet/differential-pressure-meter)

---

## Datasheets (`datasheets/`)

| Component / Carrier | Files | Scope & Key Contents |
| :--- | :---: | :--- |
| **[`ESP32-S3`](datasheets/ESP32-S3)** | `2` | Espressif ESP32-S3 Datasheet & Technical Reference Manual (`TRM`) |
| **[`Waveshare-ESP32-S3-Touch-LCD-3.5B`](datasheets/Waveshare-ESP32-S3-Touch-LCD-3.5B)** | `6` | Waveshare 3.5B carrier docs, Arduino/ESP-IDF guides & FAQ |
| **[`Waveshare-ESP32-S3-Touch-LCD-3.49-v2`](datasheets/Waveshare-ESP32-S3-Touch-LCD-3.49-v2)** | `5` | Waveshare 3.49 schematic, specifications & GPIO pin mappings |
| **[`Waveshare-ESP32-S3-Touch-LCD-2.8B`](datasheets/Waveshare-ESP32-S3-Touch-LCD-2.8B)** | `1` | Waveshare 2.8B official carrier board schematic (`ST7701S` RGB, `GT911`, `TCA9554`, `ETA6098`) |
| **[`AXS15231B`](datasheets/AXS15231B)** | `1` | QSPI display & capacitive touch controller datasheet (`V0.5`) |
| **[`ST7701S`](datasheets/ST7701S)** | `1` | ST7701S LCD controller specification (`V1.4`) |
| **[`GT911`](datasheets/GT911)** | `1` | Goodix GT911 5-point capacitive touch controller datasheet (`EN`, onboard 2.8B) |
| **[`AXP2101`](datasheets/AXP2101)** | `1` | X-Powers PMIC / LiPo charger datasheet (`V1.0`) |
| **[`PCF85063`](datasheets/PCF85063)** | `2` | NXP PCF85063 / PCF85063A RTC datasheets *(covers pin/register-compatible `PCT85063`)* |
| **[`TCA9554`](datasheets/TCA9554)** | `1` | TI 8-bit I2C I/O expander datasheet |
| **[`ES8311`](datasheets/ES8311)** & **[`ES7210`](datasheets/ES7210)** | `3` | Everest Semi I2S audio codec & ADC datasheets + user guide |
| **[`W25Q128JVSI`](datasheets/W25Q128JVSI)** | `1` | Winbond 16 MB QSPI NOR Flash datasheet |
| **[`QMI8658C`](datasheets/QMI8658C)** | `2` | QST 6-axis IMU datasheet (`rev 0.9` & release PDF) |
| **[`BMI323`](datasheets/BMI323)**, **[`BMM350`](datasheets/BMM350)**, **[`BMP580`](datasheets/BMP580)** | `3` | Bosch 10-DOF sensor suite (`DFRobot SEN0696` / `BMP581` family) |
| **[`MMC5983MA`](datasheets/MMC5983MA)** | `3` | MEMSIC 3-axis magnetometer datasheet, SparkFun schematic & hookup guide |
| **[`GY-BN008X`](datasheets/GY-BN008X)** | `2` | CEVA/Bosch BNO080/BNO085 9-DOF datasheet & breakout guide |
| **[`RM3100`](datasheets/RM3100)** | `5` | PNI RM3100 magneto-inductive sensor datasheet, user manual & breakout guides |
| **[`Unicore`](datasheets/Unicore)** | `3` | Unicore UM982 User Manual & N4 Reference Commands Manuals (`R1.6`, `R1.13`) |
| **[`EByte E220`](datasheets/EByte%20E220)** | `3` | Ebyte E220-900T30S / T22D / general user manuals *(see Core `e220-reference.md` for silicon errata)* |
| **[`SDP810`](datasheets/SDP810)** | `7` | Sensirion SDP8xx digital differential pressure datasheet, cap datasheet, handling & DP app notes |
| **[`VEML7700`](datasheets/VEML7700)** | `2` | Vishay VEML7700 16-bit ambient light sensor datasheet & application design guide |
| **[`AS7341`](datasheets/AS7341)** | `4` | ams OSRAM AS7341 11-channel spectral sensor datasheet, app note, opto-mechanics & quick-start guide |

---

## Technical Articles & Application Notes (`articles/`)

| Topic | Files | Key Contents |
| :--- | :---: | :--- |
| **[`I2C`](articles/I2C)** | `8` | NXP `UM10204` I2C spec + TI app notes on pull-ups, repeaters, capacitance & dynamic addressing |
| **[`LoRa_E220`](articles/LoRa_E220)** | `1` | Wolles Elektronikkiste practical guide to Ebyte E220/E22/E32 LoRa UART modules |
| **[`GNSS_Research`](articles/GNSS_Research)** | `1` | GNSS research preprint (`2609.28933v1.pdf`) |
| **[`RM3100`](articles/RM3100)** | `5` | Peer-reviewed RM3100 characterization, SEE radiation testing & magnetometer design papers |
| **[`Magnetic_Locators`](articles/Magnetic_Locators)** | `1` | Schonstedt `GA-72Cd` magnetic locator operator manual reference |
| **[`Differential_Pressure`](articles/Differential_Pressure)** | `1` | Sensirion technical article on gas flow bypass differential pressure sensing |
| **[`Optical_Spectral`](articles/Optical_Spectral)** | `1` | ams OSRAM spectral sensor calibration methods application note (`AN001038`) |

---

## Third-Party Copyright & Licensing Notice

Original repository organization, index tables, and Markdown documentation authored by the maintainer are licensed under the [MIT License](LICENSE).

All third-party manufacturer datasheets, application notes, carrier-board schematics, user manuals, and technical/academic articles stored under `datasheets/` and `articles/` **remain the copyright and property of their respective manufacturers, authors, and publishers**. They are archived here solely for non-commercial open-source hardware replication, troubleshooting, and engineering reference (link-rot preservation). Rights holders may request removal of any document at any time via a GitHub issue.
