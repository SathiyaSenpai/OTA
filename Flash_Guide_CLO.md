📥 *How to Flash Lunaris CLO Revived on OnePlus Nord 4 (avalon) & OnePlus Ace 3V (audi)*

⚠️ Read everything before you start. Flashing the wrong files can brick your phone. No support if you skip steps.

**Requirements**
• Unlocked bootloader
• Latest `platform-tools` (adb and fastboot) from Google
• Required base firmware for your device:
  • Nord 4 (`avalon`): `CPH2661_16.0.5.1302(EX01)` see [Firmware Releases](https://github.com/SathiyaSenpai/opn4-fw-repo/releases)
  • Ace 3V (`audi`): `PJF110_16.0.5.1001(CN01)` see [Firmware Releases](https://github.com/SathiyaSenpai/opn4-fw-repo/releases)
• ROM zip + all 4 images from the release folder: `boot.img`, `vendor_boot.img`, `recovery.img` and `dtbo.img` (plus `vbmeta.img` if coming from stock)
• GApps zip only if you flash the Vanilla build and want Google apps

**Important Note if Coming From an AOSP Custom ROM**
If you are moving from any AOSP custom ROM (LineageOS, Lunaris AOSP, crDroid, VoltageOS, etc.), you **must** flash the required base firmware above **and** all 4 images below first. Do not skip either step or your phone can get stuck at the OnePlus logo when booting into recovery.

***Step 1:** Unlock Bootloader* (skip if already unlocked)
1. Enable OEM unlocking in Developer Options
2. `adb reboot bootloader`
3. `fastboot flashing unlock` and confirm on screen
4. Your phone will factory reset. Enable USB debugging again after setup **(Wipes everything. Back up your data first)**

***Step 2:** Flash Base Firmware* (skip if already on the latest matching stock firmware)
1. If you are already on the latest stock firmware listed above, skip this step
2. Grab the matching firmware package for your device (`avalon` or `audi`) from the links above
3. Flash it in bootloader/fastboot according to the firmware package instructions before moving to Step 3
4. **NOTE:** Use the firmware package only with custom ROMs. Using it on stock OxygenOS or ColorOS can brick your device.

***Step 3:** Flash Images + Boot Recovery*
1. `adb reboot bootloader`
2. Flash each image:
>`fastboot flash boot boot.img`

>`fastboot flash vendor_boot vendor_boot.img`

>`fastboot flash recovery recovery.img`

>`fastboot flash dtbo dtbo.img`
3. Only if coming from stock, also flash `vbmeta`:
>`fastboot flash vbmeta vbmeta.img`
4. Use Volume keys + Power key to boot into *Recovery*

***Step 4:** Flash the ROM*
1. First time install only: *Factory Reset > Format Data*
2. Go back to the main recovery menu and pick *Apply Update > Apply from ADB*
3. On PC: `adb sideload your_rom_file.zip`

> For Example:
> `adb sideload Lunaris-CLO-capella-unofficial-avalon-GMS-202612222108.zip`

4. Flashing GApps on Vanilla? When recovery asks to reboot, reboot back to recovery and pick *Apply from ADB* again, then run `adb sideload your_gapps_file.zip`
5. Reboot to system. First boot can take a few minutes, be patient

*Updating Later*
• OTA: *Settings > System > Updates*
• Manual: repeat Step 4 without formatting data

**Notes**
• Always use the matching `boot.img`, `vendor_boot.img`, `recovery.img` and `dtbo.img` (and `vbmeta.img` if coming from stock) from the same release folder
• Always keep a backup of your data before a clean flash
• Use only the signed images from the release link, never mix images from AOSP builds with Lunaris CLO Revived
• Do not reboot straight to system without formatting data on a clean install
