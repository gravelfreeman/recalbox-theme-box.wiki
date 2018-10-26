# INSTALLATION

THEME
-----

- Download latest theme release

- Extract 

- Copy "Emulga Box" folder

- Access your Recalbox through network

- Navigate to "RECALBOX/share/system/.emulationstation/themes"

- Paste "Emulga Box" folder

SPLASHSCREEN
-----------
- Login to your Recalbox using WinSCP (https://git.io/fx9f8)

- Go to root "/" using the breadcrumb path

- Delete all the ".mp4" video files in the folder "RECALBOX/recalbox/system/ressources/splash"

- Delete all the ".png" image files in the folder "RECALBOX/recalbox/system/ressources/splash"

- Paste new splashscreen files in "RECALBOX/recalbox/system/ressources/splash"

- Go to root "/" using the breadcrumb path

- Navigate to "RECALBOX/etc/init.d/"

- Open console and type "mount -o remount,rw /" without the brackets

- Right click "S02splash" file and edit

- Once in text editor locate the line "# Finish with a one second fade out."

- Add a new line under and write sleep 38 (always have 20 seconds less than the total length of your video. In our case the video last 60 seconds, so 60-20=40)

- Save and quit WinSCP