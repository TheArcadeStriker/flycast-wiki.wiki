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