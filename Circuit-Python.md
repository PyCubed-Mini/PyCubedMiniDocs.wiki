# Using Vscode
## Seting Up VSCode
1. Install the [Circuit Python Extension](https://marketplace.visualstudio.com/items?itemName=joedevivo.vscode-circuitpython) for VSCode
## Trouble shooting
*  Opening the Serial Monitor Won't Work (Ubuntu)

running `sudo chmod a+rw /dev/ttyACM0` (or whatever other serial port instead of `/dev/ttyACM0` fixed the issue temporarily)

# Updating the PyCubedMini Board

Based on the instructions [here](https://github.com/PyCubed-Mini/avionics-motherboard/blob/zac-updates/firmware/README.md)

1. Connect the PyCubed-Mini board to your computer via USB.
1. Quickly double click the "RESET" button on the board (only small black button on the board).
When the board boots into BOOTLOADER mode, the LED should be bright and white.
The board should also mount as `PYCUBEDBOOT`.
1. Then drag and drop the [update_bootloader.uf2](https://github.com/PyCubed-Mini/avionics-motherboard/blob/zac-updates/firmware/pycubedminiv02/update_bootloader.uf2) into the the `PYCUBEDBOOT` drive (do this). However, renaming it to `CURRENT.uf2` and replacing the current `CURRENT.uf2` file in the drive also worked. 
The board should automatically reboot and update.
1. Wait for the board to unmount, then remount in bootloader mode again. 
1. Copy over [firmware.uf2](https://github.com/PyCubed-Mini/avionics-motherboard/blob/zac-updates/firmware/pycubedminiv02/firmware.uf2)
1. The board should automatically reboot, and remount as `CIRCUITPY`
1. If the libraries/code require updating also update the `lib` directory and the relevant python files.

# Mainboard v03 Update Changes
Versions 1 and 2 of the PyCubed-Mini bootloader and firmware was configured for the ATSAMD51J20A microcontroller. Due to the ongoing global chip shortage, we have been forced to harvest ATSAMD51 chips from Adafruit's Feather M4 boards. These boards ship with the ATSAMD51J19A version of the MCU, which features 512KB of memory (as opposed to 1024 on the 20A version) and 192KB of SRAM (as opposed to 256KB on the 20A version). This requires for the following edits to the circuitpython config files:

## Bootloader


# Instructions from past documentation

Detailed instructions and troubleshooting [here](https://pycubed.org/Updating-PyCubed-cbc8b47a677549ed98fc5b23b5a04fac). This page will be replaced with the future PyCubedMini instruction set.

Access the most recent versions of `update_bootloader.uf2` and `firmware.uf2` from [here](https://github.com/PyCubed-Mini/avionics-motherboard/tree/zac-updates/firmware/pycubedminiv02).

Access the most recent version of flight-software on the max-fsw branch of avionics-motherboard/firmware. Copy entire `lib` directory from that repo and replace the `lib` directory on your board. Note: We currently do not have access to this branch. However, copying the "firmware/pycubedminiv01/default/lib" directory [here](https://github.com/PyCubed-Mini/avionics-motherboard/tree/zac-updates/firmware/pycubedminiv01/default/lib) also works.
