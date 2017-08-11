Operations
- [[Bootloader unlock]]
- [[Root|rooting]]
  - https://forum.xda-developers.com/one-m9/general/guide-root-install-twrp-htc-one-m9-t3061133
  - https://www.youtube.com/watch?v=0R6iZ3GtVnQ
- [[TWRP]]
  - https://forum.xda-developers.com/one-m9/orig-development/recovery-twrp-touch-recovery-t3066720
- [[Bootloader Unlock]]
  - https://www.htcdev.com/bootloader/unlock-instructions

# Details

1. [[Bootloader Unlock]] as explain at https://www.htcdev.com/bootloader
    ```
    d:\work\devices\adb-portable>fastboot flash unlocktoken Unlock_code.bin
    sending 'unlocktoken' (0 KB)...
    OKAY [  1.007s]
    writing 'unlocktoken'...
    (bootloader) flash unlocktoken
    (bootloader) [KillSwitch] : /dev/block/bootdevice/by-name/frp
    (bootloader) [KillSwitch] Last Byte is 0X01, enable unlock
    (bootloader) unlock token check successfully
    OKAY [  0.022s]
    finished. total time: 1.029s
    ```
2. [[Recovery Software]] partition via twrp. As explained at
   - https://forum.xda-developers.com/one-m9/general/guide-root-install-twrp-htc-one-m9-t3061133
   - https://www.youtube.com/watch?v=0R6iZ3GtVnQ
   - https://eu.dl.twrp.me/hima/twrp-3.1.1-0-hima.img.html
    ```
    d:\work\devices\adb-portable>fastboot flash recovery twrp-3.1.1-0-hima.img
    sending 'recovery' (20020 KB)...
    OKAY [  2.133s]
    writing 'recovery'...
    (bootloader) HOSD CL#836547
    (bootloader) start@1
    (bootloader) recovery@100%
    (bootloader) Update partition OK
    (bootloader) end@Done
    OKAY [  2.915s]
    finished. total time: 5.048s
    ```
3. Download flashable zip of super su from https://download.chainfire.eu/1115/SuperSU/SR2-SuperSU-v2.82-SR2-20170808115921.zip
4. Push the zip to device into the internal sdcard
   ```d:\work\devices\adb-portable> adb push SR2-SuperSU-v2.82-SR2-20170808115921.zip /sdcard```

# Resources
- official
  - FAQ and Guides (flashing roms, building kernel) - https://www.htcdev.com/bootloader
    - https://www.htcdev.com/bootloader/unlock-instructions/page-2/
    - https://www.htcdev.com/bootloader/unlock-instructions/page-4/
  - Take me to the Developer Center - https://www.htcdev.com/devcenter
  - Additional Resources - https://www.htcdev.com/resources
