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


# Resources
- official
  - FAQ and Guides (flashing roms, building kernel) - https://www.htcdev.com/bootloader
    - https://www.htcdev.com/bootloader/unlock-instructions/page-2/
    - https://www.htcdev.com/bootloader/unlock-instructions/page-4/
  - Take me to the Developer Center - https://www.htcdev.com/devcenter
  - Additional Resources - https://www.htcdev.com/resources
