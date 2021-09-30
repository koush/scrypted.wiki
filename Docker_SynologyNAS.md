[List of Synology NAS that can run docker](https://www.synology.com/en-global/dsm/packages/Docker)

Start Docker and select "Registry" search for scrypted, select koush/scrypted and press "Download"
![Picture of download-page](https://scrypted.jorgen.net/img/1_download.png)

When the docker image is downloaded, select it and press "Launch"
![Picture of launch-page](https://scrypted.jorgen.net/img/2_launch.png)

It will show the general settings, please press "Advanced Settings"
![Picture of general settings-page](https://scrypted.jorgen.net/img/3_general_settings.png)

Select "Volume" tab and press "Add Folder", choose a folder on the nas where you would like to store all files used by Scrypted (that way all settings will survive upgrades of the docker image), and set the Mount path to /server/volume 
![Picture of launch-page](https://scrypted.jorgen.net/img/4_adv_vol.png)