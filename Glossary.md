# 📖 Glossary

This glossary explains common hardware, electronics, interface, and software terms used throughout the piBrick documentation. It is intended to help makers and developers understand the terminology when building, configuring, troubleshooting, or modifying piBrick.

## 🖥️ Raspberry Pi & Hardware

| Term | Description |
|---|---|
| **Raspberry Pi** | A family of small single-board computers and computing modules developed by Raspberry Pi. |
| **CM5 (Compute Module 5)** | A compact Raspberry Pi computing module used as the main processing unit in piBrick PocketCM5. |
| **Carrier Board** | A PCB that provides connectors, power circuitry, and peripheral interfaces for a Compute Module. The piBrick MainBoard is a carrier board for CM5. |
| **MainBoard** | The primary PCB of piBrick, providing the hardware interfaces and supporting circuitry for the device. |
| **PCB (Printed Circuit Board)** | A board containing conductive traces and electronic components that form an electronic circuit. |
| **BOM (Bill of Materials)** | A list of electronic components and parts required to manufacture or assemble a device. |
| **GPIO (General-Purpose Input/Output)** | Configurable digital pins that can be used to read input signals or control external hardware. |
| **RP2040** | A microcontroller developed by Raspberry Pi, used in piBrick for auxiliary hardware control. |
| **SoC (System on Chip)** | An integrated circuit that combines major computer components, such as a processor and other system functions, into one chip. |

## 🔌 Connectors & Interfaces

| Term | Description |
|---|---|
| **USB (Universal Serial Bus)** | A standard interface for connecting peripherals, transferring data, and supplying power. |
| **USB-C (USB Type-C)** | A reversible USB connector commonly used for data transfer and power delivery. |
| **USB 2.0** | A USB specification supporting data rates up to 480 Mbps. |
| **USB 3.0** | A USB specification supporting data rates up to 5 Gbps. |
| **VBUS** | The USB power supply line. It typically carries 5V when USB power is enabled. |
| **UART (Universal Asynchronous Receiver/Transmitter)** | A serial communication interface commonly used for debugging and communicating with embedded devices. |
| **I²C (Inter-Integrated Circuit)** | A two-wire communication bus using SDA and SCL signals to connect controllers and peripheral devices. |
| **SPI (Serial Peripheral Interface)** | A synchronous serial communication interface commonly used to connect controllers to peripheral devices. |
| **MIPI DSI (Display Serial Interface)** | A high-speed display interface used to connect display panels to embedded processors. |
| **HDMI (High-Definition Multimedia Interface)** | A digital interface for transmitting video and audio to compatible displays. |
| **FPC (Flexible Printed Circuit)** | A flexible circuit cable used to connect components such as displays, touchscreens, and other modules. |
| **HID (Human Interface Device)** | A USB device class used by peripherals such as keyboards, mice, and other input devices. |
| **VID / PID** | USB Vendor ID and Product ID values used to identify a USB device and its manufacturer or product. |

## 🔋 Power & Battery

| Term | Description |
|---|---|
| **LiPo (Lithium Polymer)** | A rechargeable lithium-based battery commonly used in portable electronic devices. |
| **mAh (Milliamp-hour)** | A unit of electric charge commonly used to describe battery capacity. |
| **VBUS** | The USB power supply line. On piBrick, GPIO-controlled VBUS can be used to enable or disable power to the internal USB connector. |
| **LDO (Low-Dropout Regulator)** | A linear voltage regulator designed to maintain a stable output voltage when the input voltage is only slightly higher than the output. |
| **DC-DC Converter** | A circuit that converts one DC voltage level to another. |
| **Boost Converter** | A DC-DC converter that increases the input voltage to a higher output voltage. |
| **Buck Converter** | A DC-DC converter that reduces the input voltage to a lower output voltage. |
| **Fuel Gauge** | A battery-monitoring circuit or IC that estimates battery state of charge and provides battery information. |
| **Charger IC** | An integrated circuit responsible for managing battery charging. |
| **Shunt Resistor** | A low-resistance resistor used to measure current by detecting the voltage drop across it. |
| **PD (USB Power Delivery)** | A USB power negotiation protocol that allows compatible devices and power supplies to negotiate voltage and current levels. |

## 🖥️ Display & Input

| Term | Description |
|---|---|
| **AMOLED (Active-Matrix Organic Light-Emitting Diode)** | A display technology in which individual pixels emit their own light. |
| **DSI Display** | A display panel that communicates through the MIPI Display Serial Interface. |
| **Touchscreen** | An input device that detects touch interactions on a display surface. |
| **Capacitive Touch** | A touch-sensing technology that detects changes in electrical capacitance when a finger approaches or touches the screen. |
| **Refresh Rate** | The number of times a display updates its image per second, measured in Hertz (Hz). |
| **Hz (Hertz)** | A unit of frequency. For displays, it commonly indicates the refresh rate. |
| **Backlight** | An illumination source used behind or alongside display technologies that require external lighting. |
| **QWERTY** | A common keyboard layout named after the first six letters on the top alphabetic row. |
| **QMK** | An open-source firmware framework for custom keyboards and other HID devices. |
| **Vial** | A keyboard configuration interface and firmware ecosystem built around QMK. |

## 💾 Storage & Boot

| Term | Description |
|---|---|
| **NVMe (Non-Volatile Memory Express)** | A storage protocol designed for high-speed SSDs, commonly using PCIe. |
| **M.2** | A form factor and connector standard used by storage devices and other expansion modules. |
| **2230 / 2242** | M.2 module size designations. The numbers indicate the module width and length in millimeters: 22 × 30 mm and 22 × 42 mm, respectively. |
| **microSD** | A removable flash memory card format commonly used for operating system storage on Raspberry Pi devices. |
| **eMMC (Embedded MultiMediaCard)** | Embedded flash storage integrated into a computing module. |
| **PCIe (Peripheral Component Interconnect Express)** | A high-speed expansion interface used to connect devices such as NVMe SSDs. |
| **Gen 2 / Gen 3** | PCIe generation specifications that define the data transfer rate of the interface. |
| **Bootloader** | Software that initializes the system and loads the operating system during startup. |
| **rpiboot** | A Raspberry Pi utility used to access compatible Compute Modules over USB for booting or flashing their storage. |

## 🐧 Software & Linux

| Term | Description |
|---|---|
| **Raspberry Pi OS** | The official operating system for Raspberry Pi computers, based on Debian Linux. |
| **Linux Kernel** | The core of the Linux operating system, responsible for managing hardware, processes, memory, and system resources. |
| **Device Tree** | A data structure describing hardware components and their configuration to the operating system. |
| **DTS (Device Tree Source)** | A human-readable source format used to describe hardware in a Device Tree. |
| **DTB (Device Tree Blob)** | The compiled binary representation of a Device Tree Source file. |
| **Overlay** | A Device Tree addition that enables or modifies hardware configuration without replacing the entire base Device Tree. |
| **DTS Overlay** | A compiled Device Tree Overlay used to configure additional hardware or change existing hardware settings. |
| **Driver** | Software that allows the operating system to communicate with and control a hardware component. |
| **Kernel Module** | A piece of code that can be loaded into or unloaded from the Linux kernel to provide additional functionality, such as a hardware driver. |
| **`config.txt`** | A Raspberry Pi boot configuration file used to configure hardware and firmware settings. |
| **`cmdline.txt`** | A boot configuration file containing Linux kernel command-line parameters. |
| **Console** | A text-based interface used to interact with the operating system, often for system administration and debugging. |
| **Serial Console** | A console accessed through a serial communication interface, commonly used for troubleshooting boot and system issues. |
| **Terminal** | A text-based application used to execute commands and interact with a command-line shell. |
| **GNOME** | A desktop environment for Linux that provides a graphical user interface and applications. |

## 📡 Wireless & Networking

| Term | Description |
|---|---|
| **Wi-Fi** | A wireless networking technology used to connect devices to local networks and the internet. |
| **Antenna** | A component that transmits or receives radio-frequency signals. |
| **External Antenna** | An antenna positioned outside the device enclosure to provide wireless connectivity. |
| **Bluetooth** | A short-range wireless communication technology used to connect peripherals and other devices. |
| **Modem** | A communication device that connects a computer to a cellular or other data network. |
| **Cellular Network** | A wireless communication network provided by mobile network operators. |

## 📐 Electrical & Manufacturing Terms

| Term | Description |
|---|---|
| **Voltage (V)** | The electrical potential difference between two points in a circuit. |
| **Current (A)** | The rate of electrical charge flow through a circuit, measured in amperes. |
| **Resistance (Ω)** | A measure of opposition to electrical current, measured in ohms. |
| **Power (W)** | The rate at which electrical energy is transferred or consumed, measured in watts. |
| **Soldering** | The process of joining electronic components to a PCB using molten solder. |
| **SMD (Surface-Mount Device)** | An electronic component designed to be mounted directly onto the surface of a PCB. |
| **AOI (Automated Optical Inspection)** | An automated inspection process that uses cameras to detect PCB assembly defects. |
| **JST-PH** | A family of compact wire-to-board connectors commonly used for battery and power connections. |
| **Pitch** | The center-to-center distance between adjacent pins or connector contacts. |

## 🔗 Related Resources

- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [piBrick GitHub Repository](https://github.com/amarullz/piBrick)
- [piBrick Linux Drivers](https://github.com/amarullz/pibrick-drivers)
- [piBrick Discord Community](https://discord.gg/e9qUdJ4aVr)
