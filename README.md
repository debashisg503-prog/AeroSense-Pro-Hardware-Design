# AeroSense Pro: Autonomous Edge-AI Multi-Modal Environmental & Air Quality Sensing Node

**YuvaIntern — Week 3 Task: Hardware Prototyping Design Review (v2.1)**

AeroSense Pro is a solar-harvesting, pole-mountable Edge-AI environmental and air quality telemetry node engineered for hyper-local smart-city grids, industrial fence-line monitoring, and campus micro-climate analytics. It bridges the gap between expensive regulatory reference stations and drift-prone low-cost monitors by pairing multi-modal digital sensors with on-device **TensorFlow Lite Micro (TinyML)** drift/anomaly inference, **MPPT solar energy harvesting**, **ATECC608B hardware cryptography**, and **LoRaWAN** long-range wireless telemetry.

---

## Key Engineering Highlights

- **Edge Compute & AI:** Espressif **ESP32-S3-WROOM-1** (Dual-Core Xtensa LX7 @ 240 MHz, 16 MB Flash, 8 MB PSRAM) executing a quantized `int8` TinyML classifier (`42 KB` arena, `14.2 ms` latency, `96.0%` classification accuracy).
- **Multi-Modal Sensing Front-End:**
  - **Sensirion SPS30:** Laser-scattering particulate matter (`PM1.0`, `PM2.5`, `PM4`, `PM10`) over level-shifted `5V <-> 3.3V` UART.
  - **Sensirion SCD41:** Photoacoustic NDIR true `CO2` (`400–5,000 ppm`) over `I2C`.
  - **Bosch BME688:** AI-enabled MOX gas scanner (`VOC`, `VSC`, `CO`, `H2`) + barometric pressure, temperature, and relative humidity over `I2C`.
  - **TDK InvenSense ICS-43434:** 24-bit `I2S` DMA digital MEMS microphone for `dBA` sound pressure level monitoring.
- **Power & Autonomy:** `6V / 3W` monocrystalline solar panel + **TI BQ25570** MPPT energy harvester + `3.7V 3200mAh LiFePO4` battery (`316.0 mWh/day` duty-cycled power budget; **37.4 days** zero-sun autonomy).
- **Security & Telemetry:** **Microchip ATECC608B** (`ECC-P256` hardware key storage) + **Semtech SX1262** sub-GHz LoRaWAN (`IN865` / `EU868` / `US915`, `+22 dBm`) + `1.54"` E-Paper status display + `32 GB` industrial `microSD` ring buffer.
- **Scalability & Economics:** Pilot unit BOM of `$96.20` (`$118.20` pilot assembled; `$193.50` 10-unit prototype), scaling down to **`$53.30` total unit cost** at `10,000` units.

---

## Repository Contents & Visuals

| File | Description |
| :--- | :--- |
| `AeroSense_Pro_Hardware_Prototyping_Design_Review.docx` | Complete Week 3 Hardware Prototyping Design Review report with tables, engineering analysis, and embedded figures. |
| `AeroSense_Pro_Report_Description.pdf` | Executive report description and technical overview document for submission. |
| `bom_and_specs.md` | Master Bill of Materials (BOM), electrical/RF/mechanical specifications, and power budget table. |
| `pinout_and_power_notes.md` | ESP32-S3 GPIO allocation, bus topology, integration risk mitigations, and firmware notes. |
| `fig1_architecture.png` | System hardware architecture block diagram. |
| `fig2_pcb_enclosure.png` | 4-layer PCB floorplan (`85 mm x 65 mm`) and IP65 Stevenson screen enclosure cross-section. |
| `fig3_power_budget.png` | Daily subsystem power budget and 14-day energy harvesting / autonomy simulation. |
| `fig4_telemetry_console.png` | 24-hour node telemetry trend, TinyML confusion matrix, and serial/LoRaWAN diagnostic log. |
| `fig5_scalability_economics.png` | Unit manufacturing cost scaling and phased spatial network coverage roadmap. |
| `fig6_schematic_pinout.png` | Hardware interconnect schematic and MCU bus pinout mapping. |

### Visual Preview

![System Architecture](fig1_architecture.png)
![PCB and Enclosure](fig2_pcb_enclosure.png)
![Power Budget and Autonomy](fig3_power_budget.png)
![Telemetry and Console](fig4_telemetry_console.png)
![Scalability and Economics](fig5_scalability_economics.png)
![Schematic Pinout](fig6_schematic_pinout.png)
