# ⚙️ Raspberry Pi Configuration & Linux Tips

This page collects useful Raspberry Pi configuration settings and Linux tips for piBrick PocketCM5, including camera enablement, external Wi-Fi antenna selection, PCIe speed configuration, serial debugging, terminal font sizing, and the GNOME desktop environment.

## 📷 Enable the Camera

To enable a compatible OV5647 camera connected to CAM0, add the following line to `/boot/firmware/config.txt`:

```ini
dtoverlay=ov5647,cam0
```

Save the file and reboot for the configuration to take effect.

## 📡 Use the External Wi-Fi Antenna

To select the external antenna, add the following line to `config.txt`:

```ini
dtparam=ant2
```

Save the file and reboot.

## 🚀 Enable PCIe Gen 3

To configure the PCIe interface for Gen 3 operation, add the following line to `config.txt`:

```ini
dtparam=pciex1_gen=3
```

**Note:** PCIe Gen 3 operation may be less reliable than Gen 2, depending on the connected device and signal integrity. If you experience NVMe detection issues or instability, remove this setting or return to the default configuration.

## 🔌 USB Serial Debugging

Serial console access can be useful for debugging boot issues and inspecting system output.

### 1. Configure `config.txt`

Add the following lines to `config.txt`:

```ini
enable_uart=1
uart_2ndstage=1
dtparam=uart0_console=on
```

### 2. Configure `cmdline.txt` if Needed

If serial output is still unavailable, try adding the following parameter to the existing contents of `cmdline.txt`:

```text
console=ttyAMA0,115200
```

**Important:** Keep `cmdline.txt` as a single line. Add the parameter separated by a space, rather than replacing the existing contents. Avoid duplicate or conflicting `console=` parameters.

## 🔤 Change the Linux Terminal Font Size

To adjust the font size used by the Linux text console, run:

```bash
sudo dpkg-reconfigure console-setup
```

Follow the interactive prompts to select the character encoding, font, and font size. The new settings will apply to the Linux text console.

## 🖥️ GNOME Desktop for Raspberry Pi OS

If you want to try the GNOME desktop environment on Raspberry Pi OS, see the community project below:

**[GNOME for Raspberry Pi OS — TheMaroonHatHacker](https://github.com/TheMaroonHatHacker/gnomeforpi)**

Review the project's installation instructions and compatibility notes before proceeding.

## 🔌 Activate Internal USB VBUS

The internal USB connector's VBUS power can be enabled by setting **GPIO 21 as an output HIGH**.

There are two ways to activate it.

### Method 1: Enable VBUS Automatically at Boot

To enable internal USB VBUS automatically whenever piBrick starts, add the following line to `/boot/firmware/config.txt`:

```ini
gpio=21=op,dh
```

Save the file and reboot.

**Note:** GPIO 21 will be configured as an output HIGH during boot, keeping internal USB VBUS enabled by default. This setting remains active across reboots unless changed by another GPIO configuration or runtime software.

### Method 2: Control VBUS from the Terminal

You can also enable or disable internal USB VBUS at runtime without rebooting.

**Enable VBUS:**

```bash
sudo pinctrl set 21 op dh
```

**Disable VBUS:**

```bash
sudo pinctrl set 21 op dl
```

**Check GPIO 21 status:**

```bash
pinctrl get 21
```

The `op` option configures GPIO 21 as an output, while `dh` and `dl` set its output level HIGH and LOW, respectively.

**Note:** Runtime changes are temporary and will not persist after reboot unless you also configure GPIO 21 in `config.txt`.

For more information, see the [Raspberry Pi GPIO configuration documentation](https://www.raspberrypi.com/documentation/computers/config_txt.html#gpio).


## 🔗 Related Resources

- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [piBrick Linux Drivers](https://github.com/amarullz/pibrick-drivers)
- [piBrick GitHub Repository](https://github.com/amarullz/piBrick)
- [piBrick Discord Community](https://discord.gg/e9qUdJ4aVr)
