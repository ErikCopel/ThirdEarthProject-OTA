# ThirdEarthProject firmware installation

This repository distributes USB flashing images and over-the-air (OTA) updates for the ESP32-S3 gateway and meter. Use the [ThirdEarthProject source repository](https://github.com/ErikCopel/ThirdEarthProject) to build the firmware or obtain the MSP430FR6047 project and programming image.

## Tools and installation

| Tool | When to use it | Official download or guide |
| --- | --- | --- |
| ESP-IDF 6.0.x | Build the ESP32-S3 meter and gateway from source. The project build workflow uses the ESP-IDF 6.0 release branch. | [Espressif ESP32-S3 setup guide](https://docs.espressif.com/projects/esp-idf/en/release-v6.0/esp32s3/get-started/#installation) |
| esptool 5 | Flash the prebuilt ESP32-S3 images over USB. | [Espressif esptool installation guide](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/installation.html) |
| TI UniFlash | Program and verify an existing MSP430FR6047 image using the board's debug interface. | [TI UniFlash download](https://www.ti.com/tool/UNIFLASH) |
| TI Code Composer Studio (CCS) | Build and debug the MSP430FR6047 firmware. | [TI CCS downloads](https://www.ti.com/tool/download/CCSTUDIO) |

### ESP-IDF for the gateway and meter

1. Download the ESP-IDF Installation Manager for your operating system from Espressif's setup guide. Run it and select ESP-IDF 6.0.x to install the framework, ESP32-S3 toolchain, and build tools.
2. Open a terminal with the ESP-IDF environment activated and run `idf.py --version` to check the installed version.
3. To build from source, open `Firmware/gateway` or `Firmware/esp32` in the source repository and run `idf.py set-target esp32s3` on the initial setup, then `idf.py build`. For the prebuilt images in this repository, install esptool directly using the [USB flashing steps](#prepare-for-usb-flashing).

### TI Code Composer Studio for the MSP430

1. Download and run the CCS installer for your operating system. Select **MSP430 device support** and the debug probe components. The project build uses **CCS 21.0.0** with the **TI MSP430 compiler 21.6.2.LTS**.
2. Install [MSP430Ware 3.80.14.01](https://www.ti.com/tool/MSP430-SDK) and register its installation directory in CCS product discovery so CCS can find the ultrasonic sensing libraries.
3. Import `Firmware/MSP430_SRC` from the source repository as an existing CCS project. Select the `SINGLE_TONE` build configuration and build it to produce `MSP430_SRC.out`. For compiler, library, and debug setup details, see the [MSP430 project guide](https://github.com/ErikCopel/ThirdEarthProject/tree/main/Firmware/MSP430_SRC#readme).

### TI UniFlash for the MSP430

1. Download and run the desktop installer for your operating system. Use a release that supports **MSP430FR6047**.
2. Connect the powered target using the EVM's onboard debug interface or a compatible MSP430 probe. Complete any driver setup prompted by TI and close any CCS debug session using the probe.
3. Open UniFlash and select the detected board, or create a session for **MSP430FR6047** with the **TI MSP430 USB1** connection.
4. In **Program**, select the MSP430 `.out` or Intel HEX `.hex` image from CCS or the [source repository releases](https://github.com/ErikCopel/ThirdEarthProject/releases). Use **Load Image**, then **Verify Image**. Reset the target after verification.

## GPIO wiring and communication

```text
MSP430FR6047                    ESP32-Meter                      Gateway
P8.2 / UCA3RXD  <-------------- GPIO15 / TX
P8.3 / UCA3TXD  --------------> GPIO16 / RX
GND             --------------- GND
                                SX1262  <~~~ 915 MHz LoRa ~~~>  SX1262
```

The UART uses **3.3 V logic, 115200 baud, 8N1**, with a shared signal ground. When the boards have separate power supplies, connect the UART signals and ground and keep the supply rails separate. The gateway communicates wirelessly with the meter. Fit suitable 915 MHz antennas to both radios before operating them.

| Board | GPIO | Local connection |
| --- | --- | --- |
| ESP32-Meter | GPIO12 | Normally open registration button to GND. |
| Gateway | GPIO12 | Normally open Wi-Fi provisioning button to GND. |
| Gateway | GPIO42 | Provisioning LED. Connect GPIO42 through a 330 Ω resistor to the LED anode and connect the cathode to GND. |

On both LilyGO T3-S3 boards, the SX1262 is wired onboard to GPIO5 (SCK), GPIO3 (MISO), GPIO6 (MOSI), GPIO7 (CS), GPIO8 (RESET), GPIO33 (DIO1), and GPIO34 (BUSY). Check the board revision and header labels before attaching external wires. See the [ESP32-Meter wiring guide](https://github.com/ErikCopel/ThirdEarthProject/tree/main/Firmware/esp32#readme) and the [gateway hardware guide](https://github.com/ErikCopel/ThirdEarthProject/tree/main/Firmware/gateway#readme).

## Partial and full firmware images

| Image type | Contents | Main use | Device settings |
| --- | --- | --- | --- |
| **Partial** | Application only | OTA updates on deployed devices | Preserves other partitions. Settings compatibility depends on the installed firmware version. |
| **Full** | Bootloader, partition table, application, and required initial data | Factory programming, first installation, and USB recovery | The factory procedure below erases all partitions. The device must be configured again. |

A **partial image** relies on the existing bootloader and partition table. Install it through the device's OTA update routine when supported. Flash address `0x0` is reserved for the full image in the USB procedures below.

A **full image** overwrites the flash regions it covers. The `erase-flash` step also clears the remaining flash regions, including any stored settings, credentials, and local registrations. **Configure and register the device again after full flashing.**

## Firmware files by device

| Device | Partial image for OTA | Full image for USB flashing |
| --- | --- | --- |
| Gateway | `gateway-firmware.bin` | `gateway-firmware-full.bin` |
| ESP32-Meter | `esp32-meter-firmware.bin` | `esp32-meter-firmware-full.bin` |

Use the image for your device. The USB commands below apply to project-compatible **ESP32-S3** boards. Check whether the device's installed firmware version supports OTA before attempting an OTA update.

## Prepare for USB flashing

Install esptool 5 in a virtual environment with Python 3.10 or later or use an ESP-IDF Python environment that already has esptool 5.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'esptool>=5,<6'
```

On Windows, activate the environment with `.venv\Scripts\activate.bat` in Command Prompt or `.venv\Scripts\Activate.ps1` in PowerShell.

Connect the device with a USB data cable and close any serial monitor. On macOS, list the serial ports.

```sh
ls /dev/cu.*
```

Replace `/dev/cu.usbmodemXXXX` in the commands with the actual port. Typical examples are `/dev/ttyACM0` or `/dev/ttyUSB0` on Linux and `COM5` on Windows. Run the commands in the directory containing the firmware images.

## Flash the full gateway image

**This procedure erases all gateway partitions and settings.**

```sh
python -m esptool --chip esp32s3 --port /dev/cu.usbmodemXXXX erase-flash
python -m esptool --chip esp32s3 --port /dev/cu.usbmodemXXXX write-flash 0x0 gateway-firmware-full.bin
```

## Flash the full ESP32-Meter image

**This procedure erases all meter partitions and settings.**

```sh
python -m esptool --chip esp32s3 --port /dev/cu.usbmodemXXXX erase-flash
python -m esptool --chip esp32s3 --port /dev/cu.usbmodemXXXX write-flash 0x0 esp32-meter-firmware-full.bin
```

## Restart and reconfigure

Wait for flashing and verification to finish. Press **RESET** if needed, then repeat any setup and registration required by the firmware, including gateway Wi-Fi provisioning where applicable.

If esptool cannot connect, hold **BOOT**, press and release **RESET**, then release **BOOT**. Check the serial port again and retry the command. If the device restarts after erasing, enter download mode again before writing the full image.
