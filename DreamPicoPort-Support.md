# What Is It And Why Do I Care?

[DreamPicoPort](https://github.com/OrangeFox86/DreamPicoPort) offers VMU and Rumble support using [Flycast](https://github.com/flyinghead/flycast) on Windows, MacOS and Linux. You can even use your VMU as a memory card in Flycast!

![IMG_3281](https://github.com/user-attachments/assets/67826626-f89e-4b31-8cfa-329b92515d48)

## Showcases
[Barebone Setup for 1 Player](https://youtu.be/Nj4dRMZ_jB0)

[Original Dreamcast controller board for up to 4 Players](https://youtu.be/cNRGM1di1Js)

[Solder-Free Implementation](https://github.com/OrangeFox86/DreamPicoPort/discussions/209)

## General Disclaimer

Proceed at your own risk! None of the authors are liable for any damage that may occur due to the use of any provided schematics, firmware, or any other recommendations made within this project (see [LICENSE](https://github.com/OrangeFox86/DreamPicoPort/blob/main/LICENSE.md)). There is risk of damage to any attached hardware (ex: USB port, Dreamcast peripheral, or Dreamcast) if circuitry is improperly handled.

## HowTo 

### Step 1: Hardware Setup
- Wire up a [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) or [Raspberry Pi Pico 2](https://www.raspberrypi.com/products/raspberry-pi-pico-2/) for [Host Mode](https://github.com/OrangeFox86/DreamPicoPort/wiki/Installation-Guide#for-host-mode)
- You can wire up for any amount of Controllers - DreamPicoPort and Flycast support up to 4
- Pay special attention to [Socket Reference](https://github.com/OrangeFox86/DreamPicoPort/wiki/Installation-Guide#socket-reference) and [Configuration](https://github.com/OrangeFox86/DreamPicoPort/wiki/Installation-Guide#simple-configuration)
- Once the hardware is setup, deploy the [appropriate binary](https://github.com/OrangeFox86/DreamPicoPort/wiki/Installation-Guide#selecting-the-appropriate-binary)
- Perform a first test: Plugin the microcontroller with at least one controller connected. VMU LCD should show a QR-Code as well as the Player Identifier (A, B, C, or D)
- If this doesn't work:
    - Something went wrong in the wiring; you should revisit [Host Mode](https://github.com/OrangeFox86/DreamPicoPort/wiki/Installation-Guide#for-host-mode), [Socket Reference](https://github.com/OrangeFox86/DreamPicoPort/wiki/Installation-Guide#socket-reference) and [Configuration](https://github.com/OrangeFox86/DreamPicoPort/wiki/Installation-Guide#simple-configuration)
    - Your Controller, VMU, and/or Rumble pack may be faulty; verify on original hardware
- Adjust any desired settings through the [settings page](https://orangefox86.github.io/DreamPicoPort/webusb/)

### Step 2: Software Setup
- Download the latest [build of Flycast](https://flyinghead.github.io/flycast-builds/). Make sure your version is at least 2.6
- Startup Flycast
- Plugin the microcontroller with at least one controller connected. VMU LCD should show a QR-Code as well as the Player Identifier (A, B, C, or D). If not, go back to Step 1
- If you want to use your VMU as a memory card in Flycast, make sure to enable the `Use Physical VMU Memory` checkbox in `Settings -> Controls`
- You are done! Fire up a game, and enjoy VMU and Rumble support
- If this isn't working and you verified Step 1, go to Troubleshooting
- In game, press `Start + Right Trigger + Left Trigger` at the same time to open the Flycast menu


### Troubleshooting
- Issue 1: VMU and / or Rumble are not working
    - Make sure to check Step 1 again, and verify hardware functionality
    - Ensure DreamPicoPort is connected and desired controllers are plugged in **before** launching flycast (hot swap of hardware is currently not supported)
    - Make sure only 1 instance of flycast is running
    - In flycast settings, ensure the `Dreamcast Devices` under the `Controls` tab match the controllers plugged into the DreamPicoPort
    - Ensure you are using the [latest release of DreamPicoPort](https://github.com/OrangeFox86/DreamPicoPort/releases) (version 1.2.1 or later is required)
    - Ensure you are using Flycast version 2.6 or later
    - On Linux, ensure that you have a udev rule setup for the device by executing:
        ```
        echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="1209", ATTRS{idProduct}=="2f07", MODE="0666"' | sudo tee /etc/udev/rules.d/99-dreampicoport.rules
        sudo udevadm control --reload-rules
        sudo udevadm trigger
        ```
        - You may need to also remove and reinsert the device after running these commands
        - You may also try rebooting Linux if issues persist
- Issue 2: Stick/Buttons/Triggers are not working
    - In Flycast, open `Settings -> Controls`. Click `Map` next to `DreamPicoPort`
    - Click the `Reset...` button, and then click `yes` to confirm; this will reset all controls to their defaults
    - Click `Done` to save the settings
- Issue 3: Rumble doesn't work or rumble activation causes controller/DreamPicoPort to reset
    - Try a different USB cable, ideally a short one to reduce resistances
    - Connect DreamPicoPort to an independently powered USB hub
    - Clean contacts of the Dreamcast controller connector, expansion slots, and connection of jump pack
        - Ideally, contact cleaner should be used, but rubbing alcohol may work as well
        - Ensure all connections are completely dry before reapplying power
    - Use VBUS instead or VSYS on the Raspberry Pi Pico to power the controllers - you may also simply connect VBUS and VSYS together