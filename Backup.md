# Context
Normally the application should manage their own backup.
  - Before android-6 you where on your own.
  - From android-6 the apps have a way to do this but you don't control too much the process:
    - if you uninstall an app the data is kept and can be reused one year later?
    - if you want to revert data to the 3 months ago content can you?
    - when the backing up is done? how many times per day?

So you will need your own solution on this.

# What worked for me
1. Backup with [[Titanium Backup]] after you [[rooted|rooting]] your device.
   - configure it to keep more than one version
   - configure it to do this [[daily|daily backup]]
   - configure backup location on a:
     - external card - anyone can access the card from computer.
     - internal card - somebody should know how to break a phone that is locked with pin: a little harder.
2. Backup transfer with [[FolderSync]] via cloud storage
   - configure FolderSync to backup the content of the titanium backup folder in the cloud: dropbox or google drive.
   - configure it to do this [[daily|daily backup]]
3. Configure a cloud client (dropbox, google drive) to sync all your stuff on your storage. I use [[synology]] and [[cloud sync]]

# Analysis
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
