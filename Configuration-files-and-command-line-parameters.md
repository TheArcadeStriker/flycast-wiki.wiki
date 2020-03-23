## Main configuration file (emu.cfg)
The main file where most if not all of flycast's settings is called emu.cfg, located in the root of flycast's folder.

### Audio category [audio]
The only options here are backend (audio backend used) and disabling audio or not. Note that in the backend option, the backends avaliable may vary from the OS being used, but generally it is fine to use auto.
| Option      | Values      | 
| ----------- |:-------------:|
| backend    | auto, null, depends of OS   |
| disable    | 0, 1   |

### Main config category [config]
| Option      | Values      | Description      | 
| ----------- |:-------------:|:-------------:|
| Debug.SerialConsoleEnabled   | no/yes   | Serial cable related. Not exposed in settings menu. For debug purposes. |
| Debug.SerialPTY    | no/yes   | Not exposed in settings menu. For debug purposes. Linux/Unix only. |
| Dreamcast.Broadcast   | 0-4   | Broadcast setting. 0=NTSC, 1=PAL, 2=PAL/M, 3=PAL/N, 4=Default |
| Dreamcast.Cable   | 1-3   | Cable setting. 1=VGA, 2=RGB Component, 3=TV Composite |
| Dreamcast.ContentPath   | path; | Content Paths to load games from. Additional file paths separated with ";" |
| Dreamcast.ForceWindowsCE   | no/yes   | Force full MMU emulation and other Windows CE features. |
| Dreamcast.HideLegacyNaomiRoms   | no/yes  | Hide Legacy NAOMI roms (.bin, .dat and .lst) from game list |
| Dreamcast.Language   | 0-6   | 0=Japanese, 1=English, 2=German, 3=French, 4=Spanish, 5=Italian, 6=Default. |
| Dreamcast.Region   | 0-3   | Region setting. 0=Japan, 1=USA, 2=Europe, 3=Default |

### Window/screen category [window]
The options avaliable here are useful to change the window size (width and height), as well as selecting if Flycast is maximized or fullscreen.
| Option      | Values      | 
| ----------- |:-------------:|
| fullscreen    | no/yes  |
| height    | number   |
| maximized    | no/yes  |
| width    | number  |

Flycast supports loading games through drag-and-dropping over the .exe file, using an batch file or through the command-line. For example, if you have an Marvel VS. Capcom 2 ROM at the root Flycast folder and you have an flycast.exe file, if you type `flycast.exe mvsc2.zip` on the command-line, flycast should open with Marvel VS Capcom 2 booting; as long as you have the NAOMI BIOS installed. Essentially, by putting the flycast's executable filename alongside the name of the ROM file, relative path OR the full path, flycast should load it. Note that if the filename or file path has spaces, you should enclose it in quotes. Here's some examples:
* `flycast mvsc2.zip` (flycast.exe + filename; on Windows you can just use the exe filename and will still run)
* `flycast.exe "games/dreamcast/Daytona USA (USA).chd"` (flycast.exe + path to game inside root folder; note that game path is enclosed in quotes)
* `flycast.exe "C:\Emulators\flycast\games\dreamcast\Dennou Senki - Virtual-On - Oratorio Tangram (Japan)\Dennou Senki - Virtual-On - Oratorio Tangram (Japan).gdi"` (flycast.exe + FULL path to game; absurdly long in this case but it also works; note that game path is enclosed in quotes)
* `"C:\Emulators\flycast\flycast.exe" "C:\mvsc2.zip"`(FULL path for flycast.exe + path to game, which in this example is in C:\ root; note that game path is enclosed in quotes)
* `C:\Emulators\flycast\flycast.exe C:\mvsc2.zip`(FULL path for flycast.exe + path to game, which in this example is in C:\ root; note that game path ISN'T enclosed in quotes because there are no spaces in either path, but it is valid to enclose in quotes as shown in the previous example)

