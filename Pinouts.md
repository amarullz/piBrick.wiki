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
| 17 | GPIO6 | I2C3_SDA, SPI3_SIO[0] | 18 | GND | Ground |
| 19 | GND | Ground | 20 | GND | Ground |

## ⚠️ Important Notes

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


***


# ♆ Internal USB Connector (USBEXT)

The piBrick MainBoard provides an internal USB 2.0 connection through the **USBEXT JST4 connector**. It exposes USB data signals and a controllable VBUS power connection.

## 📍 Connector Pinout

<img width="640" height="888" alt="image" src="https://github.com/user-attachments/assets/a99beaf5-fc84-4925-ba2f-abda4ef1669f" />

**Connector orientation:** Hold the connector with its flat side facing down. The pin order is read from left to right:

| Pin | Signal | Description |
|---:|---|---|
| 1 | GND | Ground |
| 2 | D+ | USB Data Positive |
| 3 | D− | USB Data Negative |
| 4 | VBUS | USB 5V Power |

*JST4 connector, flat side facing down, viewed from the connector side.*

## ⚡ VBUS Power Control

**VBUS is disabled by default.** The connector will not supply USB power unless **GPIO21 is configured as an output HIGH**.

Enable VBUS manually:

```bash
sudo pinctrl set 21 op dh
```

Disable VBUS:

```bash
sudo pinctrl set 21 op dl
```

Check the current GPIO21 configuration:

```bash
pinctrl get 21
```

### 🔄 Enable VBUS Automatically at Boot

To keep internal USB VBUS enabled after every boot, add this line to `/boot/firmware/config.txt`:

```ini
gpio=21=op,dh
```

Save the file and reboot.

## ⚠️ Important Notes

- **Do not follow JST cable wire colors.** Wire colors may vary between cables and manufacturers.
- Always follow the connector pin order and signal labels documented above.
- GPIO21 controls the VBUS power enable. Setting it HIGH enables USB 5V power; setting it LOW disables it.
- Make sure the connector orientation is correct before connecting any cable or peripheral.
