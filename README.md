# TEF6686 RT-880X Radio

The RAYTEURE RT-880X is a high-sensitivity radio receiver based on the NXP TEF6686 chip.

## Source Code

[View the RT-880X source code on GitHub](https://github.com/SDRRADIO001/TEF6686_ESP32)

This project was forked from `PE5PVB/TEF66868.ESP32`.

> **Compatibility warning:** The RT-880X uses different hardware. Do not flash firmware from the upstream project onto the RT-880X.

## How to Flash the RT-880X Firmware

1. **Connect the radio.** Use a USB-C data cable to connect the RT-880X to your computer. Open Windows **Device Manager** and note the new COM port number. If no new port appears, install the **CH430N driver** and check again.
2. **Enter flashing mode.** With the radio off, press and hold the **BOOT** button on the right side of the radio, then briefly press **POWER**.
3. **Run the flashing script.** Download and extract the RT-880X firmware package. Run `flash.bat` and enter the COM port number you noted in step 1.
4. **Restart the radio.** Wait for flashing to finish, then restart the RT-880X.
<img width="2000" height="2000" alt="01_产品主图" src="https://github.com/user-attachments/assets/391c37bb-505e-4f51-a295-b5aca51eeb4e" />
