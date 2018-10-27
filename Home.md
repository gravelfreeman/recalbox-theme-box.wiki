Installation
============

Theme
-----

- Download latest theme release

- Extract "theme-emulga-box.zip"

- Copy "Emulga Box" folder

- Activate hidden files and folders

- Access your Recalbox through network

- Navigate to "RECALBOX/share/system/.emulationstation/themes"

- Paste "Emulga Box" folder

Splashscreen
------------

- Login to your Recalbox using WinSCP (https://git.io/fx9f8)

- Go to root "/" using the breadcrumb path

- Navigate to "RECALBOX/recalbox/system/ressources/splash" folder

- Delete all the files in the folder

- Copy all the files in "splash" folder

- Paste all the files in "RECALBOX/recalbox/system/ressources/splash" folder

- Access Recalbox Manager using your Recalbox IP address in a web browser

- Edit "recalbox.conf" to the length of your choice

OUTDATED METHOD :

- Go to root "/" using the breadcrumb path

- Navigate to "RECALBOX/etc/init.d/"

- Open console and type "mount -o remount,rw /" without the brackets

- Right click "S02splash" file and edit

- Once in text editor locate the line "# Finish with a one second fade out."

- Add a new line under and write sleep 38 (always have 20 seconds less than the total length of your video. In our case the video last 60 seconds, so 60-20=40)

- Save and quit WinSCP