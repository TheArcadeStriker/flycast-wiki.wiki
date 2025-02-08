# What Is It And Why Do I Care?

Well, Flycast has some built in VMU support. Make sure you enable Show VMU Screen in GFX settings of Flycast. This allows you to see the VMU screen right in Flycast, allowing you to use the really cool features most games implemented (Radars, Stats, Health, Minimap Etc) which are really cool, and then utilizing either Elysian VMU or Dream Explorer, you can actually "use" the VMU like it was in your hand to play the mini games from some Dreamcast games right on the your device. This is the best we have had.....until now. With this DreamcastControllerUSB setup you can, for the very first time, use a REAL DC controller, VMU and Rumble pack with Flycast!

## How Do I Use It

* **Step 1: HardwareSetup Guide** 
* * Wire up a Raspberry Pi Pico for Host Mode
* * Only 1 Player is supported for VMU LCD and Rumble at the moment: You can wire up for Player 1-4 (and have up to 4 Controllers connected, but only 1 with VMU LCD / Rumble), or build your setup for Player 1 only
* * Pay special attention to Isolation Circuitry and Dreamcast Controller Pinout
* * Once the hardware is setup, deploy the latest binary on the Pico (either host-1p.uf2, or host-4p.uf2, depending on your setup)
* * **Perform a first test:** Plugin the microcontroller with at least one controller connected. VMU LCD should show a stylized VMU, and the Rumble pack should vibrate. The LED on the Pico board may be used for quick status - when connected to USB, it should remain on when no button is pressed on any controller and turn off once a button is pressed.
* * * **If this doesn't work:** Something went wrong in the wiring; you should revisit Host Mode, Isolation Circuitry, and Dreamcast Controller Pinout, or your Controller, VMU, and/or Rumble pack may be faulty; verify on original hardware


* **Step 2: Software Setup**
* * Download the latest dev-build of Flycast
* * Startup Flycast
* * Plugin the microcontroller with at least one controller connected. VMU LCD should show a stylized VMU, and the Rumble pack should vibrate. If not, go back to Step 1

**You are done! Fire up a game, and enjoy VMU LCD and Rumble support. Make sure to check the Usage Notes
If this isn't working and you verified Step 1, go to Troubleshooting**













In the current dev builds, support for the DreamcastControllerUSB microcontroller has been added, which allows real VMUs and Jump Pack [Rumble] features to be used if a real Dreamcast controller is connected to Flycast through it.

For more information, please [read this guide from the author of the USB Adapter](https://github.com/OrangeFox86/DreamcastControllerUsbPico/wiki/DreamcastControllerUsb-plus-Flycast-equals-%E2%9D%A4%EF%B8%8F) if you are interested. Note that the steps to prepare one are out of the scope of this wiki, so _proceed at your own risk if you know what you're doing_.