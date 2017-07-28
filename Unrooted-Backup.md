You can execute via adb:
  `adb backup -f FullBackup.ab -apk -all`

You can explore the `.ab` file with
- [Droid Explorer](https://github.com/camalot/droidexplorer) - old [Droid Explorer-0.9.0.4](http://de.codeplex.com/downloads/get/1487567)
- One liner  
  `( printf "\x1f\x8b\x08\x00\x00\x00\x00\x00" ; tail -c +25 FullBackup.ab ) |  tar xfvz -`

# Resources
- http://www.titaniumtrack.com/kb/titanium-backup-kb/titanium-backup-howtos.html#backup-without-root
- https://android.stackexchange.com/questions/28481/how-do-you-extract-an-apps-data-from-a-full-backup-made-through-adb-backup