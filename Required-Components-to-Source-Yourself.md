
# 🧩 Components to Source Yourself

The piBrick PocketCM5 kit does not include every component needed to complete your device. Before assembling your piBrick, you need to obtain a compatible Raspberry Pi Compute Module 5 (CM5) and battery.

Storage is also an important consideration. Depending on your CM5 model and preferred setup, you can use a microSD card, onboard eMMC storage, or an M.2 NVMe SSD.

This guide explains what you need to prepare, how to choose compatible components, and where to find the relevant installation instructions.

## 📋 Required & Optional Components

| Component | Requirement | Notes |
|---|---|---|
| Raspberry Pi Compute Module 5 (CM5) | Required | Sold separately. Choose a compatible model. |
| 1S LiPo Battery | Required for portable operation | Sold separately. Must meet the specifications below. |
| microSD Card | Optional | Used for supported boot and storage configurations. |
| M.2 NVMe SSD | Optional | Provides additional high-speed storage through the piBrick MainBoard. |
| CM5 with eMMC | Alternative storage configuration | Onboard storage is included in selected CM5 variants. |

**Important:** Check the compatibility of each component with your piBrick model and hardware revision before purchasing.

---

## 🔋 Battery Specifications

The piBrick PocketCM5 requires a compatible single-cell (1S) LiPo battery for portable operation.

### Recommended Battery

| Specification | Requirement |
|---|---|
| Battery type | LiPo, single-cell (1S) |
| Nominal voltage | 3.7 V |
| Recommended capacity | 5000 mAh |
| Battery model / size code | `105080` |
| Approximate dimensions | 80 × 50 × 10 mm |
| Connector | JST-PH, 2-pin |
| Connector pitch | 2.0 mm |
| Protection | Integrated battery protection circuit (PCM/BMS) |

The dimensions and connector must be checked carefully before ordering. Batteries with the same capacity may have different dimensions, connector types, or cable orientations.

### 🔌 Battery Connector & Cable Orientation

The battery connects to the battery connector on the piBrick MainBoard.

**Pay close attention to the cable orientation and polarity.** A connector that physically fits does not necessarily have the correct wiring.

| | | |
|---|---|---|
|<img src="https://github.com/user-attachments/assets/a609d552-368a-402b-9345-8d564906df8d" />|<img src="https://github.com/user-attachments/assets/20e93472-1f96-4169-ad6f-2f53e4aad4d2" />|<img src="https://github.com/user-attachments/assets/62e3e8a5-22e7-469e-bd67-82c962e1b49f" />|

Before connecting the battery:

1. Confirm that it is a compatible 1S LiPo battery with integrated PCM/BMS protection.
2. Check the connector type and 2.0 mm pitch.
3. Compare the battery cable orientation with the verified reference photo for your board revision.
4. Verify positive (+) and negative (−) polarity. Do not rely on wire colors alone.
5. Never force the connector into place or reverse its polarity.

> ⚠️ **Battery safety:** Never use a damaged or swollen battery. Avoid short-circuiting the terminals, and disconnect the battery if excessive heat, smoke, or an unusual odor occurs. Follow the battery manufacturer's safety instructions.

---

## 🧠 Choosing Your Raspberry Pi CM5

The Raspberry Pi Compute Module 5 is the main computing module used by piBrick PocketCM5.

CM5 variants differ in RAM capacity, wireless connectivity, and onboard eMMC storage. Choose a module based on your intended use and preferred storage configuration.

### CM5 Lite vs. CM5 with eMMC

The key difference is whether the module includes onboard eMMC storage.

| Feature | CM5 Lite | CM5 with eMMC |
|---|---|---|
| RAM | Depends on selected variant | Depends on selected variant |
| Onboard eMMC | No | Yes |
| microSD storage | Available for supported configurations | Available where supported |
| M.2 NVMe SSD | Supported through the piBrick MainBoard | Supported through the piBrick MainBoard |
| Initial OS installation | Typically uses microSD or another supported method | Can use onboard eMMC or another supported boot option |
| Additional storage | microSD or NVMe SSD | microSD or NVMe SSD |

Both variants can provide the computing performance associated with their respective RAM configurations. **CM5 Lite does not mean a lower-performance processor**; it means the module does not have onboard eMMC storage.

### Which CM5 Should You Choose?

**Choose CM5 Lite if:**
- You want to use a microSD card or NVMe SSD for your storage setup.
- You prefer not to pay for onboard eMMC storage.
- Your intended operating system and boot configuration support your chosen storage device.

**Choose CM5 with eMMC if:**
- You want onboard storage for your operating system and files.
- You prefer to boot from eMMC instead of relying on a microSD card.
- You are comfortable following the additional eMMC preparation and installation procedure.

### RAM and Wireless Connectivity

CM5 modules are available with different RAM capacities and wireless configurations.

When purchasing, check the exact module part number and confirm:

- RAM capacity meets your requirements.
- Wireless connectivity matches your needs.
- The module includes eMMC if you intend to use onboard storage.
- The module is compatible with your piBrick MainBoard revision.

For complete module specifications, refer to the official [Raspberry Pi Compute Module 5 documentation](https://www.raspberrypi.com/documentation/computers/compute-module.html).

---

## 💾 NVMe SSD Guide

The piBrick MainBoard supports an M.2 NVMe SSD for additional storage.

An NVMe SSD can be useful for a Linux installation, applications, development tools, and larger files. However, an SSD is not required if you plan to use another supported storage configuration.

### Before Buying an NVMe SSD

Check the following before purchasing:

- **Interface:** Choose a compatible M.2 NVMe PCIe SSD, not an M.2 SATA-only drive.
- **Physical size:** Verify the supported SSD dimensions and mounting position for your MainBoard revision.
- **Capacity:** Choose a capacity suitable for your operating system and intended workload.
- **Thermal clearance:** Ensure that the SSD and any heatsink fit inside the enclosure.
- **Boot configuration:** Confirm that your chosen operating system and firmware configuration support your intended boot arrangement.

<!-- TODO: Add the supported M.2 form factor, maximum SSD length, and verified compatibility notes for each MainBoard revision. -->

### Installing an NVMe SSD

1. Shut down the device and disconnect all power, including the battery.
2. Open the enclosure using the [Case Opening Guide](https://www.youtube.com/watch?v=LbCXG7IgLO4).
3. Locate the M.2 SSD connector on the piBrick MainBoard.
4. Insert the compatible SSD carefully and secure it with the correct mounting screw.
5. Check that the SSD is seated correctly and does not interfere with the enclosure or other components.
6. Reassemble the device.
7. Boot Linux and verify that the SSD is detected.

If you intend to install Linux on the SSD, follow the installation instructions for your chosen operating system and confirm that your CM5 boot configuration supports it.

---

## 💽 Installing an Operating System on CM5 eMMC

CM5 modules with onboard eMMC storage can use that storage for the operating system and files.

Unlike a CM5 Lite configuration that relies on removable storage, installing an operating system onto eMMC requires a supported eMMC programming or imaging procedure.

### Before You Begin

Prepare the following:

- A piBrick PocketCM5 with a compatible CM5 that includes eMMC.
- A compatible computer for preparing the operating system.
- The required USB connection and flashing method supported by your hardware.
- A compatible operating system image.
- The official Raspberry Pi tools and instructions required for your selected flashing method.

### Installation Overview

1. **Identify your CM5 variant.** Confirm that your module includes eMMC storage.
2. **Back up important data.** Imaging eMMC can erase existing contents.
3. **Prepare the flashing environment.** Install the required tools and prepare the USB connection according to the supported hardware procedure.
4. **Enter the supported programming mode.** Follow the instructions for the applicable CM5 carrier board and connection.
5. **Write the operating system image.** Select the correct target device and verify it carefully before starting.
6. **Complete the installation.** Wait for the imaging process to finish and check for errors.
7. **Boot from eMMC.** Configure the boot order or boot mode as required by your hardware and firmware.
8. **Install the piBrick drivers.** Once Linux boots successfully, follow the [Quick Start Guide](Quick-Start-Guide#-5-install-the-pibrick-linux-drivers).

> ⚠️ **Hardware-specific instructions required:** The exact USB connection, programming mode, and boot configuration depend on the supported CM5 carrier-board implementation. Confirm the procedure for your piBrick MainBoard revision before attempting to flash eMMC.

For general CM5 information, start with the official [Raspberry Pi Compute Module 5 documentation](https://www.raspberrypi.com/documentation/computers/compute-module.html).

<!-- TODO: Add verified piBrick-specific eMMC flashing instructions, including the required connection, programming mode, commands, and boot configuration. -->

---

## 🔗 Related Guides

- 🚀 [Quick Start Guide](Quick-Start-Guide) — Assemble your piBrick, boot Linux, and install the drivers.
- 🔧 [Assembly Guide](Quick-Start-Guide#-3-assemble-your-pibrick) — Follow the hardware assembly procedure.
- ⚙️ [Software Setup](Software-Setup) — Configure the operating system and software.
- 🌡️ [Heatsinks & Cooling](Heatsinks-and-Cooling) — Find compatible cooling solutions.
- 📷 [Camera & Optional Peripherals](Camera-and-Peripherals) — Explore optional hardware additions.
- 🩺 [Troubleshooting](Troubleshooting) — Diagnose common hardware and software issues.

---

*This page covers components that must be sourced separately and storage choices for piBrick PocketCM5. Verify component specifications and compatibility against your hardware revision before purchasing or assembling your device.*
