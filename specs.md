# Master Bill of Materials (BOM) & System Specifications — AeroSense Pro v2.1

## 1. Master Bill of Materials (Pilot Unit Basis)

| Subsystem | Selected Component | Key Electrical / Performance Specs | Interface | Qty | Pilot Unit Cost |
| :--- | :--- | :--- | :--- | :---: | :---: |
| Main MCU & Edge AI | Espressif ESP32-S3-WROOM-1-N16R8 | Dual-core Xtensa LX7 @ 240 MHz, Vector AI instructions, 16MB Flash, 8MB PSRAM, 7 uA deep sleep | SPI / I2C / UART / I2S | 1 | $4.85 |
| LoRaWAN RF Transceiver | Semtech SX1262 | +22 dBm Tx power, -148 dBm sensitivity, 4.2 mA active Rx, IN865 / EU868 / US915 compliant | SPI + DIO1/BUSY | 1 | $6.40 |
| Particulate Matter Sensor | Sensirion SPS30 | Laser scattering MCERTS-certified; PM1.0, PM2.5, PM4, PM10 (0-1000 ug/m3), +/-10% accuracy | UART (115.2 kbps) | 1 | $28.50 |
| True CO2 Sensor | Sensirion SCD41 | Photoacoustic NDIR; 400-5,000 ppm range, +/-(40 ppm + 5%), integrated T/RH compensation | I2C (0x62) | 1 | $18.20 |
| VOC & Gas Scanner | Bosch Sensortec BME688 | 4-in-1 MOX Gas (VOC, VSC, CO, H2) + Pressure (+/-0.6 hPa), Temp (+/-0.5 C), RH (+/-3%) | I2C (0x76) | 1 | $7.90 |
| Acoustic SPL Sensor | TDK InvenSense ICS-43434 | Bottom-port MEMS microphone, 24-bit I2S digital output, 65 dBA SNR, 120 dB AOP | I2S (DMA) | 1 | $2.15 |
| Solar MPPT PMIC | TI BQ25570RGRT | Ultra-low power MPPT boost charger (330 nA quiescent), integrated programmable buck (3.3V) | Analog / GPIO | 1 | $4.60 |
| Energy Storage & Solar | 3.7V 3200mAh LiFePO4 + 6V/3W Panel | 11.84 Wh LiFePO4 cylindrical cell with NTC thermistor + tempered monocrystalline solar panel | JST-PH 2.0 | 1 | $11.40 |
| Hardware Security | Microchip ATECC608B-SSHDA | ECDSA P-256 sign/verify, SHA-256, AES-128 hardware accelerator, secure key vault | I2C (0x60) | 1 | $0.95 |
| Local UI & Failover | 1.54" E-Paper + 32GB Industrial microSD | 200x200 px zero-power bistable display + industrial microSD for ring-buffer logging | SPI | 1 | $11.25 |

- **Electronic & Sensor BOM Subtotal (Pilot):** `$96.20`
- **Assembled Pilot Unit Total (including PCBA, IP65 ASA enclosure & calibration):** `$118.20`
- **Mass Production Target (10,000 units):** `$46.50` BOM + `$6.80` assembly/enclosure/calibration = **`$53.30` per unit**

---

## 2. Daily Power Budget (5-Minute Telemetry & 10% SPS30 Duty Cycle)

| Subsystem / Operational State | Supply Rail | Active Current | Duty Cycle / Schedule | Daily Energy (mWh) | Share |
| :--- | :--- | :---: | :--- | :---: | :---: |
| Sensirion SPS30 Laser PM Sensor | 5.0V (Gated Boost) | 55.0 mA | 10.0% (30s active every 300s) | 98.4 mWh | 31.1% |
| ESP32-S3 Active Compute + TinyML | 3.3V Regulated | 68.0 mA | 1.38% (4.1s active every 300s) | 74.2 mWh | 23.5% |
| Sensirion SCD41 Photoacoustic CO2 | 3.3V Regulated | 15.0 mA (peak) | Single-shot measurement every 300s | 61.5 mWh | 19.5% |
| BME688 Gas Scanner + ICS-43434 Mic | 3.3V Regulated | 3.8 mA (avg) | Parallel heater sweep + 1s SPL window | 38.0 mWh | 12.0% |
| Semtech SX1262 LoRaWAN Tx (+22dBm) | 3.3V Regulated | 118.0 mA | 0.31% (205ms Tx + Rx1/Rx2 windows) | 29.5 mWh | 9.3% |
| System Deep Sleep Quiescent Baseline | 3.3V Regulated | 0.18 mA | 97.2% (ULP RTC timer + PMIC quiescent) | 14.4 mWh | 4.6% |
| **Total Daily Energy Consumption** | — | **13.17 mW avg** | **24-Hour Continuous Cycle** | **316.0 mWh** | **100.0%** |

With `11.84 Wh` (`11,840 mWh`) nominal capacity in the `3.7V 3200mAh LiFePO4` battery:

`Zero-Sun Autonomy = 11,840 mWh / 316.0 mWh/day = 37.46 days`
