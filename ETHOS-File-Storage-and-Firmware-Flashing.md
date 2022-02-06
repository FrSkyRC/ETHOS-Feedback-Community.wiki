#### ETHOS File Storage

The X20 uses an internal virtual USB flash memory drive and the SD card for file storage. The following is how the files are currently arranged on the X20 systems.

Flash Drive path
- Flash Drive (drive letter)/bitmaps/system (the bitmaps that are used for the screen displays and icons are stored here)

SD Card paths
- SD Card (drive letter)/audio/ (user sound files)
- SD Card (drive letter)/audio/en/system (system sound files)
- SD Card (drive letter)/bitmaps/user/ (user model images. Image size for the main X20 screen is 300x280 and 180x166 for the X10)
- SD Card (drive letter)/bitmaps/gps (maps for GPS location display)
- SD Card (drive letter)/Firmware/ (Store firmware for flashing DT-ISRM, receivers and other devices)
- SD Card (drive letter)/Logs/ (Data logging stored here)
- SD Card (drive letter)/models/ (Model files stored here.Starting with Alpha 17 there are Sub Folders for each user created model folder.) 
- SD Card (drive letter)/screenshots/ (Screenshots stored here)
- SD Card (drive letter)/scripts/ (Lua scripts stored here)
- SD Card (drive letter)/radio.bin (the radio file that stores system settings)
- SD Card (drive letter)/ (ETHOS firmware bin placed here to flash system. File is deleted by system after flash complete)

The Horus systems use only the SD card and the bitmaps are stored on the SD.

#### Flashing X20, X20S, X10 and X12S ETHOS Firmware Update

**Before flashing a new firmware update always make a backup of the model files and the radio.bin to your PC**

*The X20, X20S, X10S Express, X10 ISRM and X12S ISRM each have their own file sets with the exception of the Horus systems that share the same audio and bitmap files.*

(ETHOS 0.0.16 and above uses a new bootloader. Flash the bootloader.bin to the X20 or X10 using OpenTX Companion power OFF. Disconnect X20 or X10 from PC.)

- While holding Enter down press power on.
- System displays "Bootloader".
- Connect system to Windows PC using data USB C cable.
- System displays "USB Plugged" and two File Explorer drive windows open on PC
- Copy the ETHOS firmware.bin file to the SD card root. Name must be firmware.bin.
- Copy the new auto files to the SD and overwrite existing files (see path info above)
- Copy the new bitmap files to the USB drive and and overwrite existing files (see path info above)
- Eject both drives.
- Disconnect USB cable.
- System displays flash progress bar.
- When flash complete power system OFF and then ON.

For X10 bitmaps are on SD card.

Once the mew bootloader is installed future firmware updates can be done by simply putting the firmware.bin on the root of the SD card, installing the card and powering on the system with the Enter held down. The system detects the firmware and flashes the system.

#### Flashing TD-ISRM

- Copy TD-ISRM firmware to SD card Firmware folder.
- Power on system and navigate to firmware file using File Manager.
- Long press on firmware file for popup.
- Click on "Flash Internal Module.
- Flashing process starts with progress bar.
- Wait for OK button and click.

