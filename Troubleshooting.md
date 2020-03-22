# Basic Troubleshooting
If something goes wrong when trying to run a game, you should follow these basic troubleshooting steps:
1. Enable `Advanced > Safe Mode` option
2. Set `Broadcast` and `Region` according to the game being played
3. Set `Cable` option to `TV Composite`
4. Use a real BIOS and uncheck `Advanced > HLE BIOS`

# Input/Controller Troubleshooting
## Flycast doesn't detect my gamepad/controller/joystick!
On Windows, Flycast only supports XInput controllers (and standard Keyboard and Mouse devices), which means that if you have an DInput controller (most of the time, an non-Xbox controller), you need to use an XInput emulator like [x360ce](https://www.x360ce.com) or [WoJ's XInput Emulator](https://www.softpedia.com/get/PORTABLE-SOFTWARE/Gaming-Related/World-of-Joysticks-XInput-Emulator.shtml); or use an tool like [antimicro](https://github.com/AntiMicro/antimicro/releases) to simulate using an keyboard through your controller.

Note that this ideally shouldn't be needed anymore in an future update that adresses this.

## The controls for most NAOMI/Atomiswave games are messed up!
Most of the games have different button configurations, and the standard Dreamcast mapping often mismatch (are awkward to use or have missing controls) with certain games. This can be solved by using the "Arcade Button names" option in the Controller Mapping screen, and then refer to the specified pages for the corresponding games:

### General mappings (shared with other games)
* [6-button fighters](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games) 
* * Capcom VS SNK 2 - Millionaire Fighting 2001 (cvs2)
* * Street Fighter Zero 3 Upper (sfz3ugd)
* [Racing games](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#racing-games)
* * Crazy Taxi (crzytaxi)
* * Faster than Speed (ftspeed)
* * Maximum Speed (maxspeed)
* [Light-Gun games](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#light-gun-games)
* [Keyboard games](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#keyboard-games)

### Specific mappings (exclusive to certain games/game series)
* [Alien Front (alienfnt)](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#alien-front)
* [Guilty Gear games (ggx, ggx15, ggxx, etc)](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#guilty-gear)
* [Gun Survivor 2 (gunsur2)](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#gun-survivor-2)
* [Melty Blood & Akatsuki Blitzkampf (mbaa, ausfache, etc)](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#melty-bloodakatsuki-blitzkampf)
* [Wave Runner GP (wrungp)](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Button-mapping-guide-for-NAOMI-&-Atomiswave-games#wave-runner-gp)

## Error Codes (Naomi)
There's an complete list of error codes for NAOMI avaliable [here](https://wiki.arcadeotaku.com/w/Sega_NAOMI_Error_Codes), and here are some few ones that may appear, which can be solved easily.

### ERROR 01:
This means the game's ZIP might be faulty or lacking of a CHD file in the case of GD-ROM games. Try updating your romset to the latest version to avoid this, also make sure the CHD file is on the folder named as the game's ZIP.

For example: Monkey Ball (monkeyba, GDS-0008), its corresponding CHD with the name 'gds-0008' must be in a folder named 'monkeyba'. Note that both the ZIP and the folder must be in the same path.

### ERROR 02:
This means the game wasn't designed for regions outside Japan. To fix this, just change the region to 'Japan' in the options.

### CAUTON 51: 
This means the game is using an incorrect cabinet type. This can be fixed in the Test Mode menu.