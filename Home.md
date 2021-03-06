# Yi Outdoor Security Camera

This is a repo used to build custom Yi Outdoor Security Camera. Based on [this repo](https://github.com/shadow-1/yi-hack-v3) where more detailed steps can be found

***

### Viewing :tv:

* [Desktop App](https://www2.yitechnology.com/yi-home-pc-app)
* [Mobile App](https://play.google.com/store/apps/details?id=com.ants360.yicamera.international&hl=en_GB&gl=US)

Example screenshots:
Driveway Camera Day                                               |  Frontdoor Camera Day
:----------------------------------------------------------------:|:------------------------------------------------------------------:
[ ![DrivewayCam](images/DrivewayCam.jpg) ](images/DrivewayCam.jpg)| [ ![Frontdoor](images/FrontdoorCam.jpg) ](images/FrontdoorCam.jpg)

Driveway Camera Night                                             |  Frontdoor Camera Night
:----------------------------------------------------------------:|:------------------------------------------------------------------:
[ ![DrivewayCamNight](images/DrivewayCamNight.jpg) ](images/DrivewayCamNight.jpg)| [ ![FrontdoorNight](images/FrontdoorCamNight.jpg) ](images/FrontdoorCamNight.jpg)


***
### File System
- The hack runs from a startup.sh script located in: `/home/yi-hack-v3`
- `/ect/init.d/rcS` runs a bunch of scripts on startup. As long as the script in `/ect/init.d` starts with S<0-99>. The `S` means run on startup, and the number priority, 0 being highest.
***

### Recordings :movie_camera:

Recordings are stored on the Camera at dir: `/tmp/sd/record/<DATE_FORMAT>`

Example DATE_FORMAT: 2020Y10M01D13H

***

### Uploading Footage To Google Drive :arrow_up:

Each Camera has ftp enabled to allow files to be transferred between the Camera and another device. This is controlled via the [MagicMirror](https://github.com/micklay93/MagicMirror/wiki#security-camera-video_camera) repo, where there is a script scheduled via crontab to get recent files from the camera.
These files are then uploaded to a Cloud Storage provider such as Google Drive via [rclone](https://rclone.org/drive/).

##### Crontab Schedule & Script Running on MagicMirror Pi to Get Footage From Cameras:
`0 * * * * /home/pi/Camera/downloadDailyFootage.sh`

`downloadDailyFootage.sh`

```
currentDate=$(date  '+%YY%mM%dD')

cd /home/pi/Camera
wget -m --user root --password <SSH_PASSWORD> ftp://<PRIVATE_CAMERA_IP>//tmp/sd/record/$currentDate*
sleep 10
rclone copy /home/pi/Camera/<PRIVATE_CAMERA_IP>/tmp/sd/record/ GoogleDrive:CCTV/FrontdoorCamera

sleep 5

wget -m --user root --password <SSH_PASSWORD> ftp://<PRIVATE_CAMERA_IP>//tmp/sd/record/$currentDate*
sleep 10
rclone copy /home/pi/Camera/<PRIVATE_CAMERA_IP>/tmp/sd/record/ GoogleDrive:CCTV/DrivewayCamera
```

***

### Deleting Footage On Camera Device :toilet:

There is a script that is manually put on the camera in the home dir. 
It is manually triggered `./footageRetentionPolicy.sh` and runs indefinitely.

[footageRetentionPolicy.sh script](https://github.com/micklay93/SecurityCamera/blob/main/Scripts/footageRetentionPolicy.sh)

Improvements can be made to add this script to the camera `startup.sh` script, which is executed after the camera has booted up from within the named `yi-hack-v3`

To see if the process is running:
* `ps -ef | grep footage`


To kill the running process:
* `kill <PID from above>`
