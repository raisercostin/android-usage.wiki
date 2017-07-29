# Symptom
- The card is not visible in windows as a mounted device.
- The card is only visible in original HTC. But it disconnects from time to time when files are transferred from it:
  > Android System
  > **SanDisk SD card unexpectedly removed**
  > Unmoun SanDisk SD card before removing to avoid data loss.
- The Storage section of android-7 shows:
  ```
  Removable Storage:
  SanDisk SD card - 17.40 GB used of 59.45 GB
  
  Avaliable: 42.05 GB
  Apps 0B
  Other 17.40GB
  Format
  Format as internal
  Make more space
  Encrypt SD card content [ ]
  ```

# Explanation
If you run 
```
adb shell
mount -v|grep media_rw
```

```
/mnt/media_rw/3662-3433 type texfat
```
This means the filesystem is texfat:
- [texfat on wiki](https://en.wikipedia.org/wiki/Transaction-Safe_FAT_File_System)
- [texfat description](http://comps260f1314.blogspot.ro/)
- http://forensicswiki.org/index.php?title=FAT&redirect=no 
Couldn't find a `texfat` reader in windows 10.

# Solution
Sol1. Move with totalcmd
- I moved the files with totalcmd to internal storage to transfer later.
- I will reformat the card
Sol2. Backup SD with adb via USB
- https://androidforums.com/threads/how-to-make-a-full-sd-card-backup-via-usb.567529/

# References
- ![](https://i.stack.imgur.com/PIBwo.png)
- https://android.stackexchange.com/questions/166563/format-sd-card-exfat-fat-32-when-the-sd-card-is-android-6-0-internal-storage-f
- https://android.stackexchange.com/questions/137389/canonical-explanation-of-android-encryption-and-vulnerabilities/177753#177753
- http://www.4cardrecovery.com/howto/android-phone-external-sd-card-icon-is-missing-in-windows.html
