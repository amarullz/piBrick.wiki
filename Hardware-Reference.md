# 📐 Hardware Reference

This page describes the hardware architecture and major interfaces of the **piBrick PocketCM5 MainBoard**, based on the piBrick schematic Ver 1.1 - REV6 (8 pages; schematic dated November 2026).

The reference is intended to help users understand the board's main components, connectors, power domains, and expansion interfaces. It is not a replacement for the full schematic or the component datasheets.

> **Revision note:** Connector availability, component population, and pin assignments may vary between MainBoard revisions. Always check the silkscreen and the schematic matching your board revision before connecting external hardware.

## 📚 Schematic

- Latest Schematic PDF: 💾 [piBrick-Mainboard-1.1-REV6.pdf](https://github.com/user-attachments/files/35551349/piBrick-Mainboard-1.1-REV6.pdf)
- [piBrick GitHub repository](https://github.com/amarullz/piBrick)
- [piBrick Drivers](https://github.com/amarullz/pibrick-drivers)

The schematic is organized into these functional sheets:

| Sheet | Function |
|---:|---|
| 1 | Raspberry Pi CM5 interface and low-/high-speed connectors |
| 2 | USB 3.0, USB 2.0, USB-C switching, USB hub and internal USB |
| 3 | AMOLED display, touchscreen level shifting and HDMI |
| 4 | Keyboard connector, RP2040 HID controller and controls |
| 5 | NVMe PCIe and microSD storage |
| 6 | Battery, charging, fuel gauge and power conversion |
| 7 | Camera, accelerometer, USB-to-UART debug and expansion connector |
| 8 | USB audio, microphone, speaker amplifier and audio jack |

## 🧠 Main Compute Module

The board is designed for the **Raspberry Pi Compute Module 5 (CM5)**. The CM5 connects through two high-density board-to-board connectors:

- **Low-speed / GPIO connector:** GPIO, I²C, SD-card signals, fan control, UART and other low-speed signals.
- **High-speed connector:** PCIe, USB 3.0, MIPI camera/display lanes and HDMI signals.

The schematic also shows dedicated connections for the camera, AMOLED display, USB, HDMI and PCIe interfaces. These are routed through the MainBoard to their corresponding connectors and support circuits.

### CM5-related signals

| Signal / function | Purpose |
|---|---|
| `FAN_PWM` | PWM control for the cooling fan |
| `FAN_TACHO` | Fan tachometer feedback |
| `GPIO23_USER_BTN` | User button input |
| `DEBUG_UART0_TX` / `DEBUG_UART0_RX` | Serial console signals |
| `EXT_I2C_SCL` / `EXT_I2C_SDA` | External I²C bus |
| `MIPI0_*` | Camera/display MIPI lanes, depending on routing |
| `PCIE_*` | PCIe interface for NVMe storage |

The CM5 pinout sheet in the schematic is the authoritative reference for the carrier-board signal mapping. Do not infer physical connector pin numbers from signal names alone.

## ♆ USB Connectivity

The MainBoard includes USB 3.0 and USB 2.0 ports, USB-C switching circuitry, ESD protection and a USB 2.0 hub.

### External USB ports

| Connector | Interface | Main function |
|---|---|---|
| Top USB-C | USB 3.0 | USB 3.0 connection through a USB mux; independent VBUS/power switching |
| Bottom USB-C | USB 2.0 | USB 2.0 data, charging input and USB-C power-delivery circuitry |
| Top USB-A | USB 3.0 | USB 3.0 host connection with switched VBUS |
| Side USB-A | USB 2.0 | USB 2.0 hub downstream port |

The schematic labels the top USB-C as USB 3.0 and the bottom USB-C as USB 2.0. The bottom USB-C is also connected to the charging and USB-C power-management circuitry.

### USB 2.0 hub

A USB 2.0 hub provides additional downstream connectivity. The schematic shows hub connections for the side USB-A port and internal USB expansion.

### Internal USB expansion — USBEXT

The `USBEXT` connector is a JST4 internal USB 2.0 connection. It carries:

| Signal | Function |
|---|---|
| GND | Ground |
| D+ | USB data positive |
| D− | USB data negative |
| VBUS | Switched USB 5V power |

**Important:** Internal USB VBUS is controlled separately by GPIO21. It is disabled by default and must be enabled when power is required.

See [Internal USB Connector (USBEXT)](Pinouts#-internal-usb-connector-usbext) for connector orientation, pin order and VBUS control commands.

### USB power switching

The schematic includes dedicated load switches for USB port power. The top USB-C, top USB-A, HDMI 5V and other switched outputs have separate power-control paths. Do not assume that all USB connectors are powered from the same switch or are enabled under the same conditions.

## 🖥️ Display and Video

### AMOLED display

The MainBoard provides a 45-pin, 0.3 mm-pitch FPC connector for the AMOLED panel.

The display circuitry includes:

- MIPI DSI signal routing from the CM5.
- An `RT4722CGQW` AMOLED power-management IC.
- Dedicated display power rails, including `DISP_AVDD`, `DISP_ELVDD` and `DISP_ELVSS`.
- Display reset and enable control.
- Touchscreen signal level shifting.

The schematic identifies the panel interface as a 3.91-inch-class AMOLED connection and references the **Visionox VTDR6110** panel. Confirm the exact panel and FPC compatibility for the display fitted to your device.

### HDMI

Two HDMI outputs are provided:

- Full-size HDMI.
- Micro-HDMI.

Both interfaces include signal protection circuitry. The schematic also shows switched 5V power for the HDMI connectors. HDMI connector 5V is a power output for the attached display and should not be treated as a general-purpose supply.

## 💾 Storage

### M.2 NVMe

The board provides an M.2 M-key NVMe connector connected to the CM5 PCIe interface.

- Supported module lengths: **2230 and 2242**.
- Interface: PCIe.
- The schematic includes a dedicated PCIe power regulator.
- Mounting positions are provided for both supported module lengths.

Use the correct M.2 screw and mounting position for the installed SSD. The supported physical sizes do not guarantee compatibility with every NVMe model; power consumption and drive compatibility can vary.

### microSD

A push-push microSD connector is connected to the CM5 SD-card interface. The schematic includes a dedicated SD-card power switch and ESD protection.

## 🔋 Power System

The MainBoard uses a single-cell LiPo battery power system with dedicated charging, fuel-gauge and boost-converter circuits.

### Battery input

| Item | Schematic specification |
|---|---|
| Connector | JST-PH, 2-pin, 2.0 mm pitch |
| Battery type | Single-cell LiPo |
| Nominal voltage | 3.7 V |
| Voltage range | 3.7–4.2 V |
| Reference capacity | 5000 mAh |
| Reference dimensions | 80 × 50 × 10 mm |

The battery is not included with the piBrick kit. Use a suitable protected LiPo battery and verify connector polarity before connecting it.

### Charging and power path

The schematic uses the **TI BQ25895RTWR** as the battery charger and power-path management IC.

At a high level, the power system contains:

1. USB-C charging input.
2. BQ25895 charger and system power-path circuitry.
3. Single-cell LiPo battery connection.
4. 5V boost converter supplying the main 5V rail.

The exact operating behavior depends on input voltage, battery condition, system load and thermal limits. The charger IC's presence does not mean the board can supply unlimited current from USB or the battery.

### 5V boost converter

The `TPS61022RWUR` boost converter generates the board's 5V system rail.

- Nominal output: 5V.
- Schematic design target: up to 3A.
- Enable signal: `PWRBOOST_EN`.

Actual available current depends on battery voltage, input current capability, thermal conditions and total system load.

### Battery fuel gauge

The schematic uses the **STC3115AIQT** fuel-gauge IC.

- Communicates over the external I²C bus.
- Measures battery-related parameters for state-of-charge reporting.
- Uses a **5 mΩ current-sense resistor** in the battery measurement path.
- The `ALM` signal is shown on the IC, but the board design uses software polling rather than relying on an alarm interrupt.

The 5 mΩ shunt is a fixed part of this hardware design, not a user-adjustable battery setting.

### Power rails and test points

The schematic labels several internal rails and test points, including:

- `VBAT`
- `VCHARGE_IN`
- `CHRG_VSYS`
- `+5V_SYS`
- `+3V_SYS`
- `+3V_SYSP`
- `+3V_RP`
- `SYSON_EN`

These are board-level measurement points and internal power domains. They are not all intended as external accessory power outputs. Use the schematic and board silkscreen to identify the corresponding test pads.

## ⌨️ Keyboard and RP2040 Controller

The physical keyboard and auxiliary controls are managed by a dedicated **Raspberry Pi RP2040** microcontroller.

The schematic shows:

- A 40-pin BBQ20 keyboard FPC connector.
- Keyboard row and column matrix signals.
- Trackpad interface and level shifting.
- Rotary encoder.
- User buttons.
- Keyboard backlight control.
- RP2040 USB HID connection and USB routing/multiplexing.
- RP2040 reset, boot and flash circuitry.

The RP2040 operates independently of the CM5 for keyboard HID functions. This allows keyboard control and related HID functions to be handled by the auxiliary microcontroller.

The keyboard power circuitry includes 1.1V, 1.8V, 2.8V and 3.3V-related rails as shown in the schematic. These are internal regulated domains; do not apply external voltage to them.

### Keyboard firmware

The keyboard firmware repository is:

https://github.com/amarullz/pibrick_pocketcm5_keyboard

Use the firmware and configuration instructions in that repository when changing keyboard mappings or behavior.

## 📷 Camera

The MainBoard provides a 22-pin, 0.5 mm-pitch camera FPC connector using the Raspberry Pi camera interface.

The schematic shows:

- MIPI CSI data and clock lanes.
- Camera control signals.
- I²C camera control bus.
- 3.3V camera supply.

The connector is identified as a flipped/top-contact type in the schematic. Check the cable contact orientation and the camera module pinout before connecting it.

The camera interface is intended for compatible Raspberry Pi camera modules. Software overlay and driver requirements depend on the camera sensor.

## 🧭 Sensors and Expansion

### Accelerometer

The schematic includes an **ST/SC7A20HTR** accelerometer connected over I²C.

- I²C address shown in the schematic: `0x1C`.
- Interrupt outputs are available from the sensor.
- Power is supplied from the board's 3.3V domain.

### External I²C

The `EXT_I2C_SCL` and `EXT_I2C_SDA` signals are routed to the expansion connector and shared with onboard I²C devices as shown in the schematic.

The schematic's expansion connector is a 45-pin, 0.35 mm-pitch bottom-contact FPC interface. It carries selected CM5 GPIO, I²C and Ethernet-related signals.

**Caution:** This is a board-specific FPC expansion interface, not a generic Qwiic or Grove connector. Do not connect an accessory based only on wire color or connector appearance. Verify the pinout and electrical levels first.

## 🖥️ Serial Debug

A USB-to-UART debug interface is provided using a **CH340E** USB-to-serial bridge.

This interface exposes the CM5 UART console through the built-in serial connection. The schematic routes the UART signals as `DEBUG_UART0_TX` and `DEBUG_UART0_RX`.

For connection instructions and software configuration, see the wiki's USB Serial Debugging guide.

## 🔊 Audio

The audio subsystem includes:

- **HS-100B** USB audio codec.
- **PAM8404KGR** stereo speaker amplifier.
- Stereo speaker outputs.
- Microphone input.
- 3.5 mm audio jack.

The 3.5 mm jack includes switching that disables the internal speaker and BBQ20 microphone path when a plug is inserted, as indicated in the schematic.

The schematic contains a warning to keep the audio ground arrangement as designed. Do not modify or combine the audio ground connections without understanding the circuit.

## 🧪 Important Design Notes

- **ESD protection:** USB, HDMI, SD-card and other external signal interfaces include protection components in the schematic.
- **Power domains:** Multiple regulated rails are used for the CM5, RP2040, display, audio and peripherals. They are not interchangeable.
- **Connector orientation:** FPC connectors may use different contact orientations. Confirm top/bottom contact and cable direction before insertion.
- **Revision differences:** This page summarizes one schematic revision. Check the schematic and PCB silkscreen for the exact revision of your board.
- **Do not hot-plug internal cables:** Disconnect battery and external power before connecting or removing internal FPC/JST cables unless the relevant hardware documentation explicitly permits it.

## 📖 Related Documentation

- [Configurations](Configurations)
- [Pinouts](Pinouts)
- [Troubleshooting](Troubleshooting)
- [Glossary](Glossary)
- [3D Models & Enclosure](3D-Models-and-Enclosures)

---

*Hardware reference prepared from the piBrick PocketCM5 MainBoard schematic, based on the piBrick schematic Ver 1.1 - REV6 (8 pages; schematic dated November 2026). Refer to the original schematic and component datasheets for detailed electrical design, pin-level work and repair.*
