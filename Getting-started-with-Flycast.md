This page will have most if not all the information you need to getting started with using flycast.

# Requisites and important files
Flycast has builds avaliable for Ubuntu, Mac OSX, Android and Windows x64. So about hardware/software requeriments, you'd need any of these operating systems (sorry 32-bit Windows users), and an GPU that supports OpenGL 3.1 (this needs verification). You will also need the Dreamcast and NAOMI/Atomiswave BIOS for their respective games, and the games themselves. Homebrew is also compatible.

### Dreamcast main files
Flycast needs the Dreamcast BIOS file to be present, named "dc_boot.bin" and located inside a folder named "data" inside Flycast's folder. The following is an table of Dreamcast files, all of which (excepting dc_boot.bin) are generated and used by the emulator (so, for example, it is recommended that you only have an dc_boot.bin file inside if you are starting, unless you are importing your stuff from another setup):

| File       | Function       |
| ------------- |---------------|
| dc_boot.bin       | Main BIOS       |
| dc_nvmem.bin       | Console internal memory data; like clock, language      |
| dc_flash.bin       | Console ID data (not sure if still used)      |
| VMU_save_XY.bin    | VMU save files; X for controller port and Y for slot (for example, A1, C1, D2)       |

For the dc_boot.bin file, any bios file from any region is compatible; but it also works with an devkit BIOS (which has an alternate boot sequence) and with the Custom 1.031.00 bios (jc-bootROM-retail-v1.031.bin or jc-bootROM-devkit-v1.031.bin); the only requirement being that the bios file is named "dc_boot.bin".

### NAOMI/Atomiswave BIOS files
To run SEGA NAOMI and Sammy Atomiswave games, you also need the corresponding BIOS files, also being placed inside the aforementioned data folder. Note that these _should_ be from the latest MAME romset in order to work; refer to [this document](https://github.com/TheArcadeStriker/flycast-wiki/blob/master/BiosIndex.txt) to check the required files for each BIOS archive.

| File       | Function       |
| ------------- |---------------|
| naomi.zip | For almost all NAOMI games   |
| hod2bios.zip | For The House of the Dead 2   |
| awbios.zip | For all Atomiswave games   |

# Main Interface

