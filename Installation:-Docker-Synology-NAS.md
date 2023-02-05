[List of Synology NAS that can run docker](https://www.synology.com/en-global/dsm/packages/Docker)

Before you start, make sure the homekit and apple devices with home app can access the synology. If you can't access the Synology, make sure to turn off the Synology's firewall under "Control Panel > Security > Firewall" or make exception for all ports for them. Homekit uses dynamic ports to access the scrypted.

## Download Docker Image

Start Docker and select "Registry" search for scrypted, select koush/scrypted and press "Download"
![Picture of download-page](http://scrypted.jorgen.net/img/1_download.png)

## Configure Docker Image 

When the docker image is downloaded, select it and press "Launch"
![Picture of launch-page](http://scrypted.jorgen.net/img/2_launch.png)

It will show the general settings, please press "Advanced Settings"
![Picture of general settings-page](http://scrypted.jorgen.net/img/3_general_settings.png)

## Volume Setup

Select "Volume" tab and press "Add Folder", choose a folder on the nas where you would like to store all files used by Scrypted (that way all settings will survive upgrades of the docker image), and set the Mount path to /server/volume 
![Picture of launch-page](http://scrypted.jorgen.net/img/5_adv_vol.png)

## Network Setup

Then choose the "Network" tab and select "Use the same network as Docker host" 
![Picture of launch-page](http://scrypted.jorgen.net/img/6_adv_network.png)

Press "Apply" and you will see the summary, press done and if you selected "Run this container after the wizard is finished" you can now connect to Scrypted at https://{IP of nas}:10443/
![Picture of launch-page](http://scrypted.jorgen.net/img/7_summary.png)