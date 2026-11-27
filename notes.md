# Pinout Mapping, Bus Design & Integration Notes — AeroSense Pro v2.1

## 1. ESP32-S3-WROOM-1 Bus & GPIO Allocation

- **I2C Bus (`400 kHz` Fast-Mode, `3.3V`):**
  - `GPIO 8`: `I2C_SDA`
  - `GPIO 9`: `I2C_SCL`
  - Connected devices: `SCD41` (`0x62`), `BME688` (`0x76`), `ATECC608B` (`0x60`), with `2.2 kOhm` pull-ups to `3.3V`.
- **SPS30 Gated 5V UART Interface (`115,200 bps`):**
  - `GPIO 17`: `UART_TX` (level-shifted `3.3V <-> 5V` via `BSS138` MOSFET stage)
  - `GPIO 18`: `UART_RX` (level-shifted `5V -> 3.3V`)
  - `GPIO 4`: `5V_EN_GATE` (controls high-side P-MOSFET gating `5.0V` boost rail to `SPS30`)
- **SPI Bus (`10 MHz`, `3.3V`) & RF Control:**
  - `GPIO 11`: `SPI_MOSI`
  - `GPIO 13`: `SPI_MISO`
  - `GPIO 12`: `SPI_SCK`
  - `GPIO 10`: `LORA_CS` (`SX1262`)
  - `GPIO 14`: `LORA_DIO1` (`SX1262` interrupt)
  - `GPIO 15`: `EPAPER_CS` (`1.54"` E-Paper display)
  - `GPIO 16`: `SD_CS` (`32 GB` industrial `microSD`)
- **I2S Digital Audio DMA (`3.3V`):**
  - `GPIO 21 / 47 / 48`: `I2S` clock, word-select, and serial data lines for `ICS-43434` MEMS microphone (`16 kHz` sampling, A-weighting filter for `dBA` SPL).
- **Battery Telemetry:**
  - `GPIO 5`: `VBAT_ADC` via `1 MOhm / 1 MOhm` voltage divider and `100 nF` filter capacitor.

---

## 2. Key Hardware & Firmware Risk Mitigations

1. **I2C Bus Lockup & Level Mismatch:** Bidirectional `BSS138` level shifters isolate `3.3V` logic from `5V` peripherals, paired with a `9-clock-pulse` bus recovery routine on wake/boot.
2. **RF Tx Supply Droop:** Dedicated `47 uF` low-ESR tantalum and `100 nF` ceramic decoupling capacitors at `RF_VCC`, plus ferrite bead filtering on sensor/analog rails, keep voltage droop below `28 mV` during `+22 dBm` bursts.
3. **Condensation & Particulate Fouling:** A `0.2 um` hydrophobic/oleophobic `ePTFE` breathable vent protects gas sensors from moisture, while a scheduled `10,000-RPM` fan clean cycle on the `SPS30` prevents optical chamber dust buildup.
4. **MOX Gas Sensor Drift:** Multi-step heater temperature profiles (`200 C` to `350 C`) on the `BME688` feed a quantized `int8` TensorFlow Lite Micro model (`42 KB` arena, `14.2 ms` inference time) to compensate for humidity/temperature cross-sensitivity and flag sensor drift.
