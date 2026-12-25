# TEF6686 RT-880X Radio

The RAYTEURE RT-880X is a high-sensitivity radio receiver based on the NXP TEF6686 chip.

## Source Code

[View the RT-880X source code on GitHub](https://github.com/SDRRADIO001/TEF6686_ESP32)

This project was forked from `PE5PVB/TEF66868.ESP32`.

> **Compatibility warning:** The RT-880X uses different hardware. Do not flash firmware from the upstream project onto the RT-880X.

## How to Flash the RT-880X Firmware

### 1. Enter flashing mode

1. Set the radio's power switch to **ON**. If the radio is on, press the **POWER** button on the right side to turn it off. Leave the power switch in the **ON** position.
2. Connect the radio to your computer with a USB data cable.
3. Press and hold the **ESP32 BOOT** button on the right side of the radio. While holding it, press **POWER** to turn the radio on. You can then release **ESP32 BOOT**.
4. In Windows, right-click the **Start** button and select **Device Manager**. Expand **Ports (COM & LPT)** and note the new COM port, such as **COM4**. If no new port appears, check the USB connection and repeat the steps to enter flashing mode.

### 2. Open the flashing script

In the extracted firmware folder, find `production_flash_full.bat` or `flash.bat`, whichever is included in your firmware package, and double-click it.

### 3. Enter the COM port and start flashing

When the script asks for the COM port, enter the number shown in Device Manager. For example, if the port is **COM4**, type `4` and press **Enter** to start flashing. Wait for flashing to finish before disconnecting the USB cable.

<img width="2000" height="2000" alt="01_产品主图" src="https://github.com/user-attachments/assets/391c37bb-505e-4f51-a295-b5aca51eeb4e" />
