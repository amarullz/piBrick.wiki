# 💽 Installing an Operating System on CM5 eMMC

If your piBrick PocketCM5 uses a Raspberry Pi CM5 with onboard eMMC storage, you can install or replace its operating system directly on the eMMC.

Unlike the recommended CM5 Lite configuration, eMMC storage is built into the module. You cannot remove it like a microSD card, so installing or changing the OS requires connecting piBrick to a host device and exposing the eMMC as USB mass storage.

The recommended method is **piBrick Web RPIBoot**. It runs in a web browser and can put the CM5 into USB mass-storage mode without installing `rpiboot` on your host. It works on Linux, Windows, macOS, and supported Android devices.

You can also use the traditional Raspberry Pi `rpiboot` utility if you prefer a locally installed tool or cannot use WebUSB.

## 📋 Before You Begin

Prepare the following:

- A piBrick PocketCM5 with a CM5 variant that includes onboard eMMC.
- A USB data cable compatible with the piBrick boot connection.
- A compatible operating system image.
- A host device: Linux, Windows, or macOS computer, or an Android phone/tablet with USB OTG/host support.
- A Chromium-based browser, such as Google Chrome or Microsoft Edge, for the recommended Web RPIBoot method.

**Warning:** Flashing an OS can erase the existing contents of your eMMC. Back up any important files before proceeding.

## 🔌 1. Enter piBrick Boot Mode

piBrick provides a hardware button sequence to enter CM5 USB boot mode.

1. Make sure piBrick is powered off.
2. Connect the **top USB-C port** on piBrick to your host device using a USB data cable. This is the port used for eMMC access.
3. **Press and hold the User side button at the top-right corner of piBrick.**
4. While continuing to hold the button, power on piBrick.
5. Keep the button held during the boot-mode entry sequence, then release it.

piBrick should now be ready for the host device to communicate with the CM5 bootloader.

## 🌐 2. Recommended: Use Web RPIBoot

**Web RPIBoot** lets you run the CM5 bootloader process directly from a browser. You do not need to install `rpiboot` on your computer.

**Open: [https://rpiboot.pibrick.net/](https://rpiboot.pibrick.net/)**

### Requirements

- Google Chrome or Microsoft Edge (Chromium-based browsers).
- The website must be opened over HTTPS.
- On Android, the phone or tablet must support USB OTG/USB host mode. Use a suitable USB data cable or OTG adapter.

> **Note:** WebUSB is currently supported by Chromium-based browsers. Firefox does not currently support WebUSB. The browser will ask you to select the USB device whenever the tool needs to reconnect. The current boot process requires two device selections, so follow the prompts on screen.

### Steps

1. Connect piBrick to your computer or Android device using the **top USB-C port**.
2. Enter piBrick boot mode using the button sequence in the previous section.
3. Open [Web RPIBoot](https://rpiboot.pibrick.net/) in Chrome or Edge.
4. Click **Connect** and select the CM5 USB device when the browser prompts you.
5. Follow the on-screen instructions. If another device-selection prompt appears, select the device again.
6. Wait for Web RPIBoot to finish sending the boot files.

After the process completes, the CM5 eMMC should appear to the host operating system as a USB mass-storage device.

### Useful tip: Recover or edit `config.txt` using an Android phone

Web RPIBoot is also useful when you need to fix a boot configuration but do not have a laptop or PC nearby.

For example, if an incorrect setting in `config.txt` prevents your CM5 from booting:

1. Connect piBrick to an Android phone or tablet using USB OTG.
2. Run Web RPIBoot in Chrome or Edge as described above.
3. Once the boot process completes, open your Android file manager.
4. Browse the mounted CM5 eMMC and open the `bootfs` partition.
5. Edit or replace `config.txt`, then safely eject the storage device before disconnecting it.

This can also be used to access other files on the boot partition. Android file managers differ, so the eMMC may not be mounted automatically on every device. Your Android device must support USB host mode and provide a way to access USB mass-storage devices.

**Important:** Web RPIBoot only handles the CM5 USB boot process. It does not flash an OS image. For OS installation, continue to the flashing section below and use an imaging tool supported by your host device.

## 🧰 3. Alternative: Install and Run Raspberry Pi rpiboot

If you cannot use WebUSB, you can use Raspberry Pi's traditional `rpiboot` utility. This method requires installing the utility on a supported computer.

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

## 💾 4. Flash the Operating System

After Web RPIBoot or `rpiboot` exposes the eMMC as a USB mass-storage device, you can write an operating system image to it.

The easiest method on a supported desktop computer is to use **Raspberry Pi Imager**:

1. Download and open [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Use Ctrl+Alt+S to open the debug menu. Scroll down to **Advanced Options** and ensure **Enable Rpiboot/Fastboot Support** is enabled when using the traditional `rpiboot` workflow.
3. Select the operating system you want to install, or choose a compatible custom image.
4. Select the storage device corresponding to the CM5 eMMC.
5. Carefully verify that you selected the correct device.
6. Start writing the image and wait until the process finishes successfully.

**⚠️ Important:** Make sure you select the CM5 eMMC, not your computer's internal drive, another external disk, or a microSD card. Writing the image erases the selected storage device.

For advanced users, Raspberry Pi also documents writing raw OS images directly to the exposed storage device. See the official [eMMC flashing instructions](https://www.raspberrypi.com/documentation/computers/compute-module.html).

## 🚀 5. Boot from eMMC

After the image has been written:

1. Wait for the imaging process to complete.
2. Safely disconnect or eject the eMMC storage device from the host operating system, if applicable.
3. Disconnect the USB data cable from piBrick.
4. Power-cycle piBrick normally without holding the User side button.
5. Allow the CM5 to boot from its onboard eMMC.

If the device does not boot, verify that the OS image is compatible with CM5 and check the boot configuration.

## ⚙️ 6. Install the piBrick Linux Drivers

After Linux boots successfully, install the piBrick drivers to enable the supported hardware features.

Follow the [Quick Start Guide](Quick-Start-Guide#-4-prepare-the-operating-system).

## 🛠️ Troubleshooting

- **The eMMC does not appear with Web RPIBoot:** Make sure you are using Chrome or Edge, a USB data cable, and the correct piBrick USB-C port. Repeat the boot-mode entry sequence and follow every device-selection prompt.
- **Web RPIBoot does not detect the device on Android:** Check that your phone supports USB OTG/host mode and that the cable or adapter supports data.
- **The browser does not show a USB device prompt:** Make sure the website is opened over HTTPS and use a Chromium-based browser. Firefox does not currently support WebUSB.
- **The eMMC does not appear with `rpiboot`:** Check the USB connection and boot-mode entry sequence. Restart `rpiboot` if necessary.
- **The computer does not detect piBrick:** Try another USB port or connect directly to the computer instead of using a USB hub.
- **The flashing process fails:** Verify the selected storage device, check the OS image, and consult the official `rpiboot` troubleshooting guide.
- **The OS does not boot after flashing:** Confirm that the image supports CM5 and that the device is no longer entering boot mode.

Additional resources:

- [Web RPIBoot](https://rpiboot.pibrick.net/)
- [Web RPIBoot source code](https://github.com/amarullz/pibrick-web-rpiboot)
- [Official CM5 eMMC Flashing Guide](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [usbboot Troubleshooting Guide](https://github.com/raspberrypi/usbboot/blob/master/docs/troubleshooting.md)