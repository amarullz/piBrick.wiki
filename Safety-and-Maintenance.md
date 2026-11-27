# 🛡️ Safety & Maintenance

This page provides general safety precautions and maintenance recommendations for piBrick PocketCM5 and related piBrick hardware. Follow these guidelines when assembling, using, cleaning, transporting, or modifying your device.

piBrick is an open hardware platform intended for makers and developers. Assembly and hardware modifications should be performed by people familiar with basic electronics handling and electrical safety.

## ⚠️ General Safety

- Read the relevant assembly and setup instructions before installing or modifying hardware.
- Use piBrick with compatible components and power supplies.
- Keep the device away from water, excessive humidity, and conductive liquids.
- Do not expose the device to fire, excessive heat, or direct sunlight for extended periods.
- Do not place the device where it can be crushed, dropped, or subjected to excessive pressure.
- Keep small parts, screws, and loose components away from children and pets.
- Stop using the device if you notice smoke, a burning smell, unusual heat, swelling, or visible damage. Disconnect external power if it is safe to do so.

## 🔋 Battery Safety

piBrick may be used with a rechargeable LiPo battery. Lithium batteries can cause fire or injury if damaged, short-circuited, incorrectly connected, or charged improperly.

- Use a battery that matches the electrical and mechanical requirements of your piBrick model.
- Check the battery connector and polarity carefully before connecting it. Never force a connector into place.
- Do not puncture, crush, bend, disassemble, or otherwise damage the battery.
- Keep the battery away from metal objects that could short its terminals.
- Do not use a battery that is swollen, leaking, unusually hot, or physically damaged.
- Do not leave a charging battery unattended for extended periods.
- Charge only through the charging method and power input supported by your hardware revision.
- Do not expose the battery to water, fire, or high temperatures.
- If a battery becomes swollen, hot, or damaged, stop using it. Do not attempt to recharge or reuse it.

Dispose of damaged or unwanted lithium batteries through an appropriate battery recycling or hazardous-waste collection service. Do not put lithium batteries in household waste.

## 🔌 Power & Electrical Safety

- Use a reputable power adapter and cable that are compatible with the selected piBrick power input.
- Inspect USB cables, connectors, and power adapters for damage before use.
- Do not connect exposed wires or conductive objects to powered connectors.
- Avoid shorting power rails, battery terminals, GPIO pins, or USB VBUS.
- Turn off the device and disconnect external power before connecting or disconnecting internal hardware.
- Do not assume that a connector is safe to touch simply because the operating system is shut down; disconnect the power source and battery where applicable before working on the hardware.
- Allow the device to cool before handling internal components after extended operation.

When working with GPIO or internal USB VBUS, verify the pin assignment and electrical level before connecting external circuitry. Incorrect wiring can damage the MainBoard, Compute Module, or attached peripherals.

## 🌡️ Heat & Ventilation

The Compute Module, power circuitry, and connected peripherals can become warm during operation.

- Keep ventilation openings clear.
- Do not operate the device on soft surfaces that may block ventilation.
- Avoid enclosing the device in materials that prevent heat from escaping.
- Do not cover the device while it is operating.
- If the device repeatedly shuts down, becomes unusually hot, or behaves erratically, stop using it and check the power supply, cooling, and connected peripherals.

Some components may remain hot briefly after shutdown. Let the device cool before handling or servicing it.

## 🧰 Assembly & Hardware Handling

Before assembling or modifying piBrick:

1. Shut down the operating system.
2. Disconnect the external power cable.
3. Disconnect the battery before working on circuits that may be powered by it.
4. Work on a clean, dry, non-conductive surface.
5. Use suitable tools and avoid applying excessive force to connectors, screws, and PCB components.

Additional precautions:

- Use ESD-safe handling practices when working with the Compute Module, MainBoard, memory, and other sensitive electronics.
- Hold PCBs by their edges where practical. Avoid touching exposed contacts and component pins.
- Align connectors carefully before inserting FPC cables or other delicate connections.
- Do not pull on cables to disconnect them; release the connector latch where applicable.
- Use the correct screw size and avoid overtightening.
- Check that no loose screws, metal fragments, or tools remain inside the enclosure before powering on.
- Inspect connectors and solder joints for visible damage before reassembly.

Do not install or remove the Compute Module, display, storage, or other internal components while the device is powered.

## 🧹 Cleaning & Routine Maintenance

Keep piBrick clean and inspect it periodically.

### Exterior Cleaning

- Shut down the device and disconnect external power before cleaning.
- Use a soft, dry, lint-free cloth to remove dust and fingerprints.
- For stubborn marks, lightly dampen the cloth with water and wipe the exterior only. Do not spray liquid directly onto the device.
- Keep moisture away from openings, connectors, switches, and the display edges.
- Do not use abrasive materials, solvents, or strong cleaning chemicals on the enclosure or display.

### Connector & Port Inspection

Periodically check:

- USB-C, USB-A, HDMI, and audio connectors for debris or physical damage.
- The display and FPC connections for signs of loosening or damage.
- The battery cable and connector for wear, discoloration, or damaged insulation.
- Screws, spacers, and enclosure parts for looseness.
- The MainBoard for visible corrosion, contamination, or damaged components.

Do not insert metal tools into connectors to remove debris. Use an appropriate non-conductive cleaning tool or seek assistance if debris cannot be removed safely.

### Software Maintenance

- Keep backups of important files before changing system configuration or updating the operating system.
- Use trusted operating system images, packages, drivers, and firmware.
- Review configuration changes before editing boot files such as `config.txt` and `cmdline.txt`.
- Keep copies of working configurations so they can be restored if a change prevents the system from booting.
- Follow the update instructions for the specific software or driver project.

## 🚚 Storage & Transportation

- Shut down piBrick before storing or transporting it.
- Disconnect external power and protect exposed connectors from debris and damage.
- Prevent objects from pressing against the display, keyboard, switches, or enclosure.
- Store the device in a cool, dry place away from direct sunlight and heat sources.
- For long-term storage, follow the battery manufacturer's recommendations for battery charge level and storage conditions.
- Do not store or transport a damaged or swollen battery inside the device.

## 🔧 Repairs & Modifications

piBrick is an open hardware project, and users may choose to modify or repair their devices.

- Review the relevant schematics, PCB files, and documentation before making hardware changes.
- Verify component specifications, pinouts, voltage levels, and connector polarity.
- Use components that are electrically and mechanically compatible with the design.
- Check for shorts and solder bridges before applying power after a repair.
- Make one change at a time and test it carefully.
- Document modifications so they can be reviewed or reversed later.

Unverified modifications can damage the device or create electrical, thermal, or battery hazards. If you are unsure about a repair, seek help from someone experienced with electronics.

## ♻️ Disposal & Recycling

Do not dispose of electronic components or lithium batteries with ordinary household waste.

- Follow local regulations for electronic waste (e-waste).
- Send batteries to an appropriate battery collection or recycling facility.
- Separate batteries from the device when required by the recycling facility.
- Reuse or recycle electronic components and accessories where possible.

## 🆘 Need Help?

If you encounter a safety issue, stop using the device and disconnect power when it is safe to do so. For technical questions, troubleshooting, or repair discussions, visit the piBrick community resources:

- [piBrick Website](https://pibrick.net/)
- [piBrick GitHub Repository](https://github.com/amarullz/piBrick)
- [piBrick Linux Drivers](https://github.com/amarullz/pibrick-drivers)
- [piBrick Discord Community](https://discord.gg/e9qUdJ4aVr)

---

**Disclaimer:** This page provides general precautions and is not a substitute for the instructions supplied by component manufacturers or qualified repair professionals. Always follow the specifications and safety instructions for the exact hardware revision, battery, and power supply you are using.
