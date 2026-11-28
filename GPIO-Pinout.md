# 🔌 piBrick GPIO Pinout

The piBrick MainBoard provides a **20-pin GPIO expansion connector (H1)**. The connector exposes power, ground, and Raspberry Pi Compute Module GPIO signals with the alternate functions listed below.

## 🧩 H1 Connector Overview

The following diagram shows the physical H1 connector and the GPIO labels printed around it.

<img alt="GPIO On Back Case" src="https://github.com/user-attachments/assets/40e37e5f-bdcb-4029-a77d-d98f424c4e5c" />

<img alt="Speaker IO" src="https://github.com/user-attachments/assets/e92c93ee-5e61-4059-9a24-9f94c38b1970" />

## 📋 Pin Assignment

The table lists the physical pin number, GPIO number, and signal functions shown in the pinout reference.

| Physical Pin | Signal / GPIO | Alternate Functions / Notes | Physical Pin | Signal / GPIO | Alternate Functions / Notes |
|---:|---|---|---:|---|---|
| 1 | 3V | 3.3V power | 2 | 5V | 5V power |
| 3 | GND | Ground | 4 | GND | Ground |
| 5 | GPIO27 | SPI1_CS | 6 | GPIO18 | SPI1_CS, PWM0[2] |
| 7 | GPIO22 | I2C3_SDA | 8 | GPIO24 | — |
| 9 | GPIO10 | I2C1_SDA, SPI4_MOSI, SPI0_SIO[0] | 10 | GPIO25 | — |
| 11 | GPIO9 | UART3_RX, SPI4_MISO, SPI0_SIO[1], I2C0_SCL | 12 | GPIO8 | UART3_TX, I2C0_SDA |
| 13 | GPIO11 | I2C1_SCL, SPI4_SCLK, SPI0_SIO[0], SPI0_SCLK | 14 | GPIO7 | I2C3_SCL, SPI3_SCLK |
| 15 | GPIO5 | UART2_RX, I2C2_SCL, SPI3_SIO[1] | 16 | GPIO16 | SPI1_CSn[2] |
| 17 | GPIO6 | I2C3_SDA, SPI3_SIO[0] | 18 | GPIO20 | **Display Reset — should be left floating** |
| 19 | GND | Ground | 20 | GND | Ground |

## ⚠️ Important Notes

- **Pin 18 / GPIO20 is used for Display Reset.** The reference specifies that this pin should be left floating. Do not drive it or connect it to another signal.
- Check the physical pin number and connector orientation before connecting any external hardware.
- GPIO pins are signal connections, not general-purpose power outputs. Do not apply 5V to GPIO signal pins.
- Alternate functions are listed as shown in the supplied pinout reference. A pin's available function depends on the active device-tree configuration and software setup.
- GND pins are common ground connections. The 3V and 5V pins provide the power rails indicated in the diagram.

## 🔧 Connector Specifications

- **Reference:** H1
- **Pin count:** 20 (2 × 10)
- **Header type:** Female headers
- **Pitch:** 2.0 mm
- **Signals:** 3V, 5V, GND, and GPIO