# 🛠️ Troubleshooting

This page collects troubleshooting notes for common piBrick PocketCM5 and piBrick Slide hardware and software issues. It includes practical checks and lessons from development and testing.

The exact cause of a problem can depend on the hardware revision, Compute Module, operating system, kernel, connected peripherals, and power supply. When a cause has not been confirmed, the relevant section identifies it as something to investigate rather than a proven fix.

## 🔌 Power & Unexpected Shutdowns

### CM5 shuts down or restarts during operation

Unexpected shutdowns or restarts can sometimes be caused by an outdated piBrick driver installation. Before investigating the power circuitry, check that the battery fuel-gauge driver is loaded and bound to its I²C device.

1. Check I²C bus 1:

```bash
sudo i2cdetect -y 1
```

2. Find the MAX fuel-gauge address in the scan. When the kernel driver is bound to the device, the address should normally appear as **`UU`** rather than a hexadecimal address.
3. If the expected fuel-gauge address does not show `UU`, reinstall the piBrick drivers using the instructions in the [piBrick Linux Drivers repository](https://github.com/amarullz/pibrick-drivers), then reboot and check again.

If the issue continues after reinstalling the drivers, investigate the battery and power path.

The piBrick power path discussed during development is:

```text
LiPo Battery → BQ25895RTWR (charger / power path) → TPS61022 (boost converter) → CM5 5V
```

The TPS61022 VIN is supplied from the BQ25895 SYS output, not PMID.

If further diagnosis is needed, measure the voltage at the following points while reproducing the shutdown:

- BQ25895 `SYS`
- TPS61022 `VIN`
- TPS61022 boosted output
- CM5 5V input

Also check the battery voltage under load, battery connector, power-path components, inductor solder joints, and PCB power traces.

**Note:** The `UU` indication means that the I²C address is currently in use by a kernel driver. It is a useful check that the device is claimed by a driver; it does not by itself prove that the fuel gauge or the entire power system is functioning correctly.

## 📷 Camera

### Camera is not detected or does not work

A compatible OV5647 camera connected to CAM0 needs to be enabled in the Raspberry Pi boot configuration.

1. Open `/boot/firmware/config.txt`:

```bash
sudo nano /boot/firmware/config.txt
```

2. Add the following line:

```ini
dtoverlay=ov5647,cam0
```

3. Save the file and reboot piBrick.

After rebooting, check whether the camera is detected. If it still does not work, check the camera cable orientation and connection, and confirm that the camera is compatible with the enabled overlay.

## 🖥️ Display & Touchscreen

### Display remains blank after boot

A blank display can be caused by a display connection issue, an incorrect panel driver, or a mismatch between the device-tree configuration and the installed panel.

**Troubleshooting:**

1. Shut down piBrick and disconnect external power before inspecting internal connections.
2. Check that the display FPC cable is correctly aligned and fully inserted.
3. Inspect the FPC connector and cable for damage.
4. Confirm that the installed panel matches the enabled device-tree overlay or panel driver.
5. Check kernel logs for display, DRM, DSI, or panel initialization errors:

```bash
dmesg | grep -Ei 'drm|dsi|panel|display'
```

6. If you recently changed a panel driver, device-tree overlay, or panel initialization sequence, revert to the last known working configuration and test again.

piBrick development has involved different AMOLED panels and panel initialization sequences. Do not assume that a driver or initialization sequence for one panel is compatible with another panel.

### Display has incorrect colors or image output

Incorrect colors, unexpected image output, or display artifacts may be related to panel initialization, pixel format, color settings, or the panel driver.

**Troubleshooting:**

- Confirm that the correct panel driver and initialization sequence are being used.
- Check the configured display resolution and refresh rate.
- Review recent changes to panel commands, color configuration, and gamma settings.
- Compare the behavior with the last known working driver or configuration.

When reporting the issue, include the panel model, driver name, kernel version, resolution, refresh rate, and a photo of the display.

### 3.92-inch touchscreen does not respond

If the touchscreen on the 3.92-inch display is detected but does not respond, try reloading its kernel module:

```bash
sudo rmmod hyn_ts
sudo modprobe htn_ts
```

**Note:** The commands above are reproduced as provided in the piBrick troubleshooting notes. The module names differ (`hyn_ts` and `htn_ts`); check the installed module name with `lsmod` or the driver source if `modprobe` reports that the module cannot be found.

### Touchscreen does not respond correctly

1. Check the touchscreen FPC connection with the device powered off.
2. Check whether the touchscreen driver is loaded:

```bash
dmesg | grep -Ei 'touch|hyn|i2c'
```

3. Check whether the input device is detected:

```bash
cat /proc/bus/input/devices
```

4. Include the touchscreen controller or panel model and relevant kernel log output when reporting the problem.

The piBrick driver work includes the `hyn_ts` touchscreen source. Make sure the driver and configuration match the touchscreen hardware revision.

### Check I²C devices

The `i2cdetect` utility can help determine whether I²C devices are responding on the expected bus.

**Check I²C bus 1** — useful for checking the charger, battery fuel gauge, and accelerometer:

```bash
sudo i2cdetect -y 1
```

**Check I²C bus 0** — useful for checking the touchscreen controller:

```bash
sudo i2cdetect -y 0
```

A detected device normally appears as a hexadecimal address in the scan. `--` means no device responded at that address. Check the schematic and the hardware revision to confirm the expected bus and address.

**Caution:** An I²C scan sends transactions to devices on the bus. Avoid running it while another driver or application is actively communicating with a device if that device does not tolerate probing.

## 🔌 USB & Serial Console

### Serial console shows missing characters or corrupted output

A serial terminal may display missing characters, unexpected spaces, or corrupted text if the serial connection or terminal configuration is incorrect.

**Check the connection:**

- Use the bottom USB-C port for the built-in USB-to-serial connection.
- Set the side switch to the UP position.
- Use a baud rate of `115200`.
- The serial interface can be detected even when piBrick is powered off.
- The top USB-C port is used for CM5 eMMC flashing, not the built-in serial console.

**Check the Raspberry Pi OS configuration.**

In `/boot/firmware/config.txt`, enable the serial console:

```ini
enable_uart=1
uart_2ndstage=1
dtparam=uart0_console=on
```

If necessary, add `console=ttyAMA0,115200` to the existing `/boot/firmware/cmdline.txt` contents. Keep the file on a single line and avoid duplicate or conflicting `console=` parameters.

**Terminal checks:**

- Confirm that the terminal baud rate is `115200`.
- Check that the correct serial device is selected.
- Close other applications that may already be using the serial port.
- Try another USB cable or USB port if the adapter is not detected.
- If output is corrupted only in a browser terminal, compare it with a desktop serial terminal. This helps distinguish a serial connection problem from a browser terminal rendering or ANSI/VT100 parsing problem.

### Browser-based serial terminal does not connect

The piBrick Serial Shell uses browser serial access. Web Serial support depends on the browser and platform.

**Troubleshooting:**

1. Use a supported desktop version of Chrome or Edge.
2. Open the serial terminal over HTTPS.
3. Connect the device through the bottom USB-C port.
4. Set the side switch to UP.
5. Select the correct serial device and use `115200` baud.
6. If the browser does not show the device, check whether the operating system detects the USB-to-serial adapter.

The CH340 USB-to-serial adapter uses:

- VID: `0x1A86`
- PID: `0x7523`

Web Serial availability and behavior can differ on mobile browsers. If a mobile browser cannot access the serial device, test with a supported desktop browser before assuming the piBrick hardware is faulty.

**Related tool:** [piBrick Serial Shell](https://serial.pibrick.net/)

## ⌨️ Keyboard & Vial

### Vial cannot communicate with the piBrick keyboard

The piBrick keyboard exposes multiple USB HID interfaces. The Vial Raw HID interface is separate from the normal keyboard interface.

For the tested keyboard configuration:

| Interface | Device |
|---|---|
| Keyboard | `/dev/hidraw1` |
| Vial Raw HID | `/dev/hidraw2` |
| Mouse / consumer controls | `/dev/hidraw3` |

The USB identifiers are:

- VID: `0xF10C`
- PID: `0x0001`

The Vial Raw HID interface uses usage page `0xFF60` and usage `0x0061`.

**Troubleshooting:**

1. Check that the keyboard is detected:

```bash
lsusb
```

2. Check the available HID devices:

```bash
ls -l /dev/hidraw*
```

3. Make sure your Raw HID tool or script uses the Vial interface, not the keyboard or mouse interface.
4. For the tested configuration, use `/dev/hidraw2` and interface `01` rather than `/dev/hidraw3` or interface `02`.

If a custom tool receives no response, verify the selected HID interface and usage page before changing the keyboard firmware.

### `vial.rocks` cannot access the keyboard

The browser-based Vial interface may need permission to access the Linux HID raw device nodes.

As a quick diagnostic or temporary workaround, run:

```bash
sudo chmod 0777 /dev/hidraw*
```

Then reload `vial.rocks` and reconnect the keyboard.

**Security note:** This grants read, write, and execute permissions to every local user for all matching HID raw device nodes. It is a broad temporary workaround, not a recommended permanent permission configuration. Device nodes and permissions may also be recreated after reconnecting or rebooting. For a persistent setup, use an appropriate udev rule that grants access only to the intended Vial HID interface and user group.

### Keyboard firmware build fails

If building the keyboard firmware or related tools fails because development libraries are missing, install the required packages:

```bash
sudo apt install libudev-dev libusb-1.0-0-dev
```

For a clean CMake rebuild:

```bash
rm -rf build
mkdir build
cd build
cmake ..
make -j"$(nproc)"
```

Run the build commands from the relevant project directory.

## 💾 Boot, eMMC & NVMe

### CM5 eMMC is not detected for flashing

To put a compatible Compute Module into USB boot mode for eMMC access:

1. Connect the top USB-C port to the host computer.
2. Press and hold the User-side button.
3. While holding the button, power on piBrick.
4. Use `rpiboot` on the host computer to access the CM5 eMMC.

The top USB-C port is used for eMMC flashing. Do not confuse it with the bottom USB-C serial console port.

### NVMe SSD is not detected or is unstable

piBrick MainBoard supports M.2 NVMe SSD sizes **2230 and 2242**.

**Troubleshooting:**

1. Confirm that the SSD is an NVMe device and is one of the supported sizes.
2. Check that the SSD is fully inserted into the M.2 connector.
3. Confirm that the mounting screw secures the SSD without excessive force.
4. Check whether the PCIe device is detected:

```bash
lspci
```

5. Check kernel messages for PCIe or NVMe errors:

```bash
dmesg | grep -Ei 'pcie|nvme'
```

If you enabled PCIe Gen 3 and experience detection problems or instability, remove this setting and return to the default configuration:

```ini
dtparam=pciex1_gen=3
```

PCIe Gen 3 may be less reliable than Gen 2 depending on the connected device and signal integrity.

## 🔗 Internal I²C & USB Connections

### Do not rely on internal cable colors

When connecting cables to the internal I²C or USB headers, **always follow the pin labels and silkscreen markings on the piBrick MainBoard**. Do not rely on wire or cable colors to identify signal order, polarity, power, or ground. Cable colors are not guaranteed to follow a standard pinout.

Before connecting an internal cable:

- Read the pin names printed on the MainBoard.
- Match each signal to the corresponding pin on the cable or peripheral.
- Check the connector orientation and pin 1 position.
- Verify the connection before powering on the device.

Incorrect wiring can damage the MainBoard or the connected peripheral.

### Internal I²C connector compatibility

The internal I²C connector pinout changed between MainBoard revisions:

- **MainBoard revisions below REV-6:** The I²C connector pinout is swapped and is **not Qwiic-compatible**. Do not connect a standard Qwiic cable or peripheral directly.
- **MainBoard REV-6 and later:** The internal I²C connector is Qwiic-compatible.

Always check the MainBoard revision and silkscreen before connecting an I²C accessory. Do not assume that the connector is Qwiic-compatible based only on its physical shape.

## 🧩 Physical Connectors & Assembly

### FPC connector or switch becomes detached

A previous piBrick production run experienced detached FPC connector and switch solder joints.

If a connector or switch becomes loose:

1. Stop using the affected hardware and disconnect the battery and external power.
2. Do not repeatedly insert or remove cables from a loose connector.
3. Inspect the solder joints and surrounding PCB pads for damage.
4. Do not attempt to power the board if pads or traces appear lifted or damaged.
5. Have the connector inspected and repaired by someone experienced with PCB rework.

For manufacturing or assembly inspection, pay particular attention to connector and switch solder joints. AOI inspection and manual inspection can help identify soldering defects, but neither should be treated as a substitute for checking mechanical strength and correct assembly.

## 🧩 Driver Installation & Build

### Reinstalling the piBrick drivers

If a hardware feature stops working or behaves unexpectedly, reinstalling the piBrick drivers may resolve the problem, particularly after an operating system, kernel, or driver update.

Before reinstalling:

- Use the driver installation instructions from the [piBrick Linux Drivers repository](https://github.com/amarullz/pibrick-drivers).
- Make sure the device has a working network connection if the installer needs to download packages.
- Review the installer output and save any error messages.
- Reboot if the installation instructions request it.

Reinstalling drivers is a general troubleshooting step, not a guaranteed fix. If the issue remains, include the installation output and relevant kernel logs when asking for help.

### Driver build fails because Linux headers cannot be installed

A common driver installation or build failure occurs when the required Linux kernel headers cannot be installed through `apt`.

First, check the running kernel version:

```bash
uname -r
```

Then check whether matching headers are available:

```bash
apt-cache policy raspberrypi-kernel-headers
```

On Raspberry Pi OS, the appropriate header package depends on the OS release and kernel packaging. Follow the installation instructions in the piBrick driver repository for your specific system; do not assume that headers for a different kernel version will work.

If the header package cannot be installed, record the exact `apt` error and check that the configured Raspberry Pi OS repositories match the installed OS release. A driver build generally requires headers that match the running kernel.

**Where to find the compile log:**

- If the driver is built through **DKMS**, check the build log under:

  ```text
  /var/lib/dkms/<module-name>/<module-version>/build/make.log
  ```

  Replace the placeholders with the actual module name and version shown in the DKMS output.

- If the installer builds the driver directly without DKMS, the compiler output is usually printed in the terminal where the installer is running. Run the installer again and save its output if you need to share the full build log:

  ```bash
  sudo ./install.sh 2>&1 | tee pibrick-driver-install.log
  ```

  Run this from the directory containing the repository's `install.sh`, and use the repository's documented invocation if it differs.

When requesting help, include the complete error output, the compile log if available, and the output of `uname -r`.

## 📝 What to Include When Reporting a Problem

To make troubleshooting easier, include the following information when asking for help:

- piBrick model and MainBoard revision, if known.
- Compute Module model and RAM/storage configuration.
- Operating system and kernel version.
- Relevant hardware connected to the device.
- Power source and battery configuration.
- Exact steps that reproduce the problem.
- Expected behavior and actual behavior.
- Relevant command output and logs.
- Clear photos or a short video, when the issue is physical or visual.
- Any recent hardware, driver, firmware, or configuration changes.

Useful diagnostic commands include:

```bash
uname -a
cat /etc/os-release
lsusb
lsblk
lspci
dmesg
```

- When sharing logs, remove passwords, access tokens, serial numbers, and other private information.
- You can always ask support about your problem on **help** channel at [piBrick Discord Community](https://discord.pibrick.net/)

## 🔗 Related Resources

- [piBrick Website](https://pibrick.net/)
- [piBrick GitHub Repository](https://github.com/amarullz/piBrick)
- [piBrick Linux Drivers](https://github.com/amarullz/pibrick-drivers)
- [piBrick Serial Shell](https://serial.pibrick.net/)
- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [piBrick Discord Community](https://discord.pibrick.net/)
