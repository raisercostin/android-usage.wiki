(!) This method doesn't work if application developer has explicitly disabled ability to backup his app by setting `android:allowBackup="false"` in the application manifest.

# Backup
## Adb Pull
You can execute via adb:
  ```
  adb shell
  # find the src folder
  ls -al /
  #ls -l / # in galaxy S
  # extract with pull
  adb pull <pathInDevice> <destination>
  ```

## Adb Backup
You can execute via adb:
  `adb backup -f FullBackup.ab -apk -all`

## Helium Backup
- https://github.com/koush/support-wiki/wiki/Android-ADB-Drivers
- https://github.com/koush/support-wiki/wiki/Helium-Desktop-Installer-and-Android-App
Looks like it falls back to Adb Backup but might store more data
- https://www.reddit.com/r/FFBraveExvius/comments/500398/alternatives_to_titanium_backup_for_nonroot_users/
- https://play.google.com/store/apps/details?id=com.koushikdutta.backup&hl=en

# Explore backup .ab or .abex file
You can explore the `.ab` file with

## android-backup-extractor
- https://github.com/nelenkov/android-backup-extractor

## Droid Explorer
Saves the adb as adbx with an extension.
- [Droid Explorer](https://github.com/camalot/droidexplorer) - old [Droid Explorer-0.9.0.4](http://de.codeplex.com/downloads/get/1487567)
- The last version [0.9.0.4] crashes when asked to restore adbx.

## One liner
  `( printf "\x1f\x8b\x08\x00\x00\x00\x00\x00" ; tail -c +25 FullBackup.ab ) |  tar xfvz -`
Unfortunately the tar archive is not always in proper state. Maybe the tail affects the content?

# Resources
- http://www.titaniumtrack.com/kb/titanium-backup-kb/titanium-backup-howtos.html#backup-without-root
- https://android.stackexchange.com/questions/28481/how-do-you-extract-an-apps-data-from-a-full-backup-made-through-adb-backup
- https://nelenkov.blogspot.ro/2012/06/unpacking-android-backups.html
- https://android.stackexchange.com/questions/82513/how-to-verify-an-adb-backup-file-is-complete-and-in-a-good-state