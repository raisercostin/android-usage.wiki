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
