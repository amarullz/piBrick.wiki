
# 🧩 Components to Source Yourself

The piBrick PocketCM5 kit does not include every component needed to complete your device. Before assembling your piBrick, you need to obtain a compatible Raspberry Pi Compute Module 5 (CM5) and battery.

Storage is also an important consideration. Depending on your CM5 model and preferred setup, you can use a microSD card, onboard eMMC storage, or an M.2 NVMe SSD.

This guide explains what you need to prepare, how to choose compatible components, and where to find the relevant installation instructions.

# 📋 Required & Optional Components

| Component | Requirement | Notes |
|---|---|---|
| Raspberry Pi Compute Module 5 (CM5) | Required | Sold separately. Choose a compatible model. |
| 1S LiPo Battery | Required for portable operation | Sold separately. Must meet the specifications below. |
| microSD Card | Optional | Used for supported boot and storage configurations. |
| M.2 NVMe SSD | Optional | Provides additional high-speed storage through the piBrick MainBoard. |
| CM5 with eMMC | Alternative storage configuration | Onboard storage is included in selected CM5 variants. |

**Important:** Check the compatibility of each component with your piBrick model and hardware revision before purchasing.

---

# 🔋 Battery Specifications

The piBrick PocketCM5 requires a compatible single-cell (1S) LiPo battery for portable operation.

## Recommended Battery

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

## 🔌 Battery Connector & Cable Orientation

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


# 🧠 Choosing Your Raspberry Pi CM5

The Raspberry Pi Compute Module 5 (CM5) is the main computing module used by piBrick PocketCM5.

**Important: Choose a CM5 Wireless variant.** piBrick PocketCM5 is designed to use the CM5's onboard wireless connectivity, so make sure the module you purchase includes Wi-Fi and Bluetooth.

CM5 variants differ in RAM capacity, wireless connectivity, and onboard eMMC storage. Check the full part number before purchasing to ensure you select the correct configuration.

## 📡 CM5 Wireless vs. Non-Wireless

CM5 modules are available with or without onboard wireless connectivity.

- **Wireless (`CM51...`)** — Includes onboard Wi-Fi and Bluetooth. **Choose this version for piBrick.**
- **Non-wireless (`CM50...`)** — Does not include onboard Wi-Fi and Bluetooth. Avoid this version if you want to use the CM5's integrated wireless connectivity.

Do not select a module based on its RAM or eMMC capacity alone. Two modules with the same memory configuration may have different wireless capabilities.

### 🔎 How to Read the CM5 Part Number

The CM5 part number identifies its wireless capability, RAM capacity, and eMMC storage capacity.

For example, `CM5104032` means:

| Part number segment | Value | Meaning |
|---|---|---|
| `CM5` | `CM5` | Compute Module 5 |
| Wireless digit | `1` | Includes Wi-Fi and Bluetooth |
| RAM code | `04` | 4 GB RAM |
| eMMC code | `032` | 32 GB onboard eMMC storage |

Use this table to identify the configuration you want:

| Part number segment | Code | Meaning |
|---|---|---|
| Wireless | `0` | No onboard wireless |
| Wireless | `1` | **Wireless — choose this** |
| RAM | `02` | 2 GB |
| RAM | `04` | 4 GB |
| RAM | `08` | 8 GB |
| RAM | `16` | 16 GB |
| eMMC | `000` | 0 GB — Lite, no onboard eMMC |
| eMMC | `008` | 8 GB |
| eMMC | `016` | 16 GB |
| eMMC | `032` | 32 GB |
| eMMC | `064` | 64 GB |
| eMMC | `128` | 128 GB |

These codes describe the CM5 part-number format. Check the seller's actual product listing to confirm that the specific configuration is available.


### 💾 CM5 Lite vs. CM5 with eMMC

**We recommend the CM5 Lite (wireless version) for piBrick PocketCM5.**

The CM5 Lite provides greater flexibility when experimenting with different operating systems and storage configurations. Since it has no onboard eMMC storage, you can easily install, replace, or switch operating systems without having to manage a pre-installed eMMC system.

With the CM5 Lite, you can conveniently:

- **Switch operating systems:** Keep different OS installations on separate microSD cards and switch between them by changing the card.
- **Install an OS more easily:** Flash a compatible OS image to a microSD card using your preferred imaging tool.
- **Switch between microSD and NVMe:** Choose your preferred boot and storage setup without having to work around an existing eMMC installation.
- **Experiment safely:** Keep separate OS installations for testing, development, and everyday use.

| Feature | CM5 Lite (Recommended) | CM5 with eMMC |
|---|---|---|
| Wireless | Choose the wireless variant | Choose the wireless variant |
| RAM | Depends on selected variant | Depends on selected variant |
| Onboard eMMC | No | Yes |
| OS installation | Straightforward microSD-based installation | Requires a supported eMMC installation method when using onboard eMMC |
| Switch between OS installations | Convenient with separate microSD cards | Possible, but managing the onboard eMMC adds complexity |
| Switch between microSD and NVMe | Flexible; select the desired boot device | Depends on boot configuration and the installed OS |
| M.2 NVMe SSD | Supported through the piBrick MainBoard | Supported through the piBrick MainBoard |

CM5 Lite does not mean a lower-performance processor. It simply means the module has no onboard eMMC storage.

**Important:** NVMe boot support and boot-device selection depend on the CM5 boot configuration and the operating system. Make sure your chosen OS supports the intended boot method.

## ✅ Recommended CM5 Selection

When purchasing a CM5 for piBrick PocketCM5:

1. **Choose the wireless version.** The part number must start with `CM51`.
2. **Choose your preferred RAM capacity:** 2 GB, 4 GB, 8 GB, or 16 GB.
3. **Choose the Lite storage configuration.** The eMMC code should be `000`.
4. **Verify the complete SKU** on the seller's listing before ordering.

For example, `CM5102000` is a wireless CM5 Lite with 2 GB RAM, while `CM5104000` is a wireless CM5 Lite with 4 GB RAM.

For the complete list of variants and ordering information, see the [official Raspberry Pi CM5 datasheet](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf).

---


# 💾 NVMe SSD Guide

The piBrick MainBoard supports M.2 NVMe SSDs in **2230 and 2242 form factors** for additional storage.

An NVMe SSD is useful for installing Linux, storing applications and development tools, and keeping larger files. However, an SSD is optional if you prefer to use another supported storage configuration.

## Before Buying an NVMe SSD

Check the following before purchasing:

- **Interface:** Choose a compatible M.2 NVMe PCIe SSD, not an M.2 SATA-only drive.
- **Physical size:** The piBrick MainBoard supports **M.2 2230 (30 mm long)** and **M.2 2242 (42 mm long)** SSDs.
- **Capacity:** Choose a capacity suitable for your operating system and intended workload.
- **Thermal clearance:** Ensure that the SSD and any heatsink fit inside the enclosure.
- **Boot configuration:** Confirm that your chosen operating system and firmware configuration support your intended boot arrangement.

## 🔧 Installing and Securing the NVMe SSD

1. Make sure your piBrick is completely powered off and disconnected from its battery before assembly.
2. Open the enclosure using the [Case Opening Guide](https://www.youtube.com/watch?v=LbCXG7IgLO4).
3. Locate the M.2 SSD connector on the piBrick MainBoard.
4. Insert the SSD into the connector at a slight angle.
5. Gently lower the SSD until its mounting notch aligns with the corresponding mounting point on the MainBoard.
6. Secure the SSD using the **M2.0 × 3 mm screw supplied in the piBrick package**.
7. Check that the SSD is seated properly and secured without excessive force before closing the enclosure.
8. Reassemble the device.
9. Boot Linux and verify that the SSD is detected.

**Important:** Use the supplied M2.0 × 3 mm screw for the SSD mounting point. Do not overtighten it, as excessive force can damage the SSD or the MainBoard.

### 💡 Storage and Operating System Tips

- **CM5 Lite + microSD:** A convenient setup for trying different operating systems using separate microSD cards.
- **CM5 Lite + NVMe SSD:** A good option for a dedicated Linux installation with additional storage.
- **microSD + NVMe SSD:** You can use both storage devices together, depending on your operating system and boot configuration.

For maximum flexibility when experimenting with different operating systems, we recommend the **wireless CM5 Lite** variant.

---


# 💽 Installing an Operating System on CM5 eMMC

If your piBrick PocketCM5 uses a Raspberry Pi CM5 with onboard eMMC storage, you can install or replace its operating system directly on the eMMC using Raspberry Pi's `rpiboot` tool.

Unlike the recommended CM5 Lite configuration, eMMC storage is built into the module. You cannot remove it like a microSD card, so installing or changing the OS requires connecting piBrick to a host computer and exposing the eMMC as a USB mass-storage device.

## 📋 Before You Begin

Prepare the following:

- A piBrick PocketCM5 with a CM5 variant that includes onboard eMMC.
- A computer running Linux, Windows or Mac.
- A USB data cable compatible with the piBrick boot connection.
- A compatible operating system image.
- The Raspberry Pi `rpiboot` tool.

**Warning:** Flashing an OS can erase the existing contents of your eMMC. Back up any important files before proceeding.


## 🔌 1. Enter piBrick Boot Mode

piBrick provides a hardware button sequence to enter CM5 USB boot mode.

1. Make sure piBrick is powered off.
2. Connect the **top USB-C port** on piBrick to your host computer using a USB data cable. This port is required for the eMMC flashing process.
3. **Press and hold the User side button at the top-right corner of piBrick.**
4. While continuing to hold the button, power on piBrick.
5. Keep the button held during the boot-mode entry sequence, then release it.

piBrick should now be ready for the host computer to communicate with the CM5 through `rpiboot`.

## 💻 2. Install and Run rpiboot

`rpiboot` is Raspberry Pi's USB boot utility. It loads the necessary boot software so the CM5's onboard eMMC can be accessed from a host computer.

Official resources:

- [Raspberry Pi Compute Module documentation](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [Raspberry Pi usbboot Repository](https://github.com/raspberrypi/usbboot)

Choose the instructions for your host operating system.

### Linux

On Debian or Ubuntu-based systems, install `rpiboot`:

```bash
sudo apt update
sudo apt install rpiboot
```

Run the tool:

```bash
sudo rpiboot
```

If the device is not detected, check the USB connection and repeat the boot-mode entry sequence. Depending on your host and software version, you may need to start `rpiboot` before entering boot mode.

### Windows

1. Open the [Raspberry Pi usbboot releases page](https://github.com/raspberrypi/usbboot/releases).
2. Download and install the appropriate Windows `rpiboot` package.
3. Follow the installer instructions, including any required driver installation or restart.
4. Launch the available **rpiboot - Mass Storage Gadget** utility.
5. Connect piBrick using its **top USB-C port** and enter boot mode using the button sequence described above.
6. Wait for the CM5 eMMC to appear as a USB mass-storage device.

The exact application name or interface may differ between releases.

### macOS

1. Follow the [official Raspberry Pi usbboot instructions](https://github.com/raspberrypi/usbboot) to install or build `rpiboot` for macOS.
2. Open Terminal and run the `rpiboot` command using the method described in the repository's macOS instructions.
3. Connect piBrick using its **top USB-C port** and enter boot mode using the button sequence described above.
4. Wait for `rpiboot` to complete and for the CM5 eMMC to appear as a storage device.

Installation requirements and commands can vary by macOS version. Refer to the official repository for the latest instructions.

## 💾 3. Flash the Operating System

After `rpiboot` exposes the eMMC as a USB mass-storage device, you can write an operating system image to it.

The easiest method is to use **Raspberry Pi Imager**:

1. Download and open [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Select the operating system you want to install, or choose a compatible custom image.
3. Select the storage device corresponding to the CM5 eMMC.
4. Carefully verify that you selected the correct device.
5. Start writing the image and wait until the process finishes successfully.

**⚠️ Important:** Make sure you select the CM5 eMMC, not your computer's internal drive, another external disk, or a microSD card. Writing the image erases the selected storage device.

For advanced users, Raspberry Pi also documents writing raw OS images directly to the exposed storage device. See the official [eMMC flashing instructions](https://www.raspberrypi.com/documentation/computers/compute-module.html).

## 🚀 4. Boot from eMMC

After the image has been written:

1. Wait for the imaging process to complete.
2. Safely disconnect or eject the eMMC storage device from the host operating system, if applicable.
3. Disconnect the USB data cable from piBrick.
4. Power-cycle piBrick normally without holding the User side button.
5. Allow the CM5 to boot from its onboard eMMC.

If the device does not boot, verify that the OS image is compatible with CM5 and check the boot configuration.

## ⚙️ 5. Install the piBrick Linux Drivers

After Linux boots successfully, install the piBrick drivers to enable the supported hardware features.

Follow the [Quick Start Guide](Quick-Start-Guide#-5-install-the-pibrick-linux-drivers).

## 🛠️ Troubleshooting

- **The eMMC does not appear:** Check that you are using a USB data cable and the correct piBrick USB connection. Repeat the boot-mode entry sequence and restart `rpiboot` if necessary.
- **The computer does not detect piBrick:** Try another USB port or connect directly to the computer instead of using a USB hub.
- **The flashing process fails:** Verify the selected storage device, check the OS image, and consult the official `rpiboot` troubleshooting guide.
- **The OS does not boot after flashing:** Confirm that the image supports CM5 and that the device is no longer entering boot mode.

Additional resources:

- [Official CM5 eMMC Flashing Guide](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [usbboot Troubleshooting Guide](https://github.com/raspberrypi/usbboot/blob/master/docs/troubleshooting.md)

---

# 🔗 Related Guides

- 🚀 [Quick Start Guide](Quick-Start-Guide) — Assemble your piBrick, boot Linux, and install the drivers.
- 🔧 [Assembly Guide](Quick-Start-Guide#-3-assemble-your-pibrick) — Follow the hardware assembly procedure.
- ⚙️ [Software Setup](Software-Setup) — Configure the operating system and software.
- 🌡️ [Heatsinks & Cooling](Heatsinks-and-Cooling) — Find compatible cooling solutions.
- 📷 [Camera & Optional Peripherals](Camera-and-Peripherals) — Explore optional hardware additions.
- 🩺 [Troubleshooting](Troubleshooting) — Diagnose common hardware and software issues.

---

*This page covers components that must be sourced separately and storage choices for piBrick PocketCM5. Verify component specifications and compatibility against your hardware revision before purchasing or assembling your device.*
