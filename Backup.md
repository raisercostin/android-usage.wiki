Backing up means to backup several things:
- Installed Applications
  - System
  - User
- Application Data
  - private
    - rooted - accessible only on rooted devices
    - backupable
      - can be backed up to google cloud by the system
      - can be backed up via [[adb]]
  - internal `/storage/emulated/0/Android/data/<app package>` - in the internal storage
    `/storage/emulated/0`
    `/storage/emulated/legacy`
    `/storage/sdcard0`
  - external `/storage/extSdCard/Android/data/<app package>`- in the external storage
- Shared Data
  - internal `/storage/emulated/0/*`
    - DCIM - images/videos
    - other data
  - external `/storage/extSdCard/*`
    - DCIM - images/videos
    - other data


## Backup Current Device
- [[root|rooting]]
- Install [[Titanium Backup]] (needs root).
- Configure it with:
  - backup external SD Data as well (some apps save their data there) - Preferences > Backup app external data > Enabled (Always).
- Backup to SDCard(internal,external)/Dropbox/GoogleDrive all your phone with Titanium Backup Tool (see http://www.titaniumtrack.com/kb/titanium-backup-kb/titanium-backup-user-guide.html)
  - applications (apks: user and system apps)
  - app data
    - internal (usually not available if the devices is not rooted)
    - external
      - internal sd card (emulated)
      - external sd card (might be encrypted)
