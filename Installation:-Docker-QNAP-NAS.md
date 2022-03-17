Start "Container Station" and select "Create" search for scrypted, select koush/scrypted and press "Install" 

![Install Screen](https://sanity.fail/Scrypted/Install.png)

It will show the general settings, please press "Advanced Settings" 

![Advanced Settings](https://sanity.fail/Scrypted/Container.png)

Select "Shared Folder" tab and press "Add" from the Volume on Host, choose a folder on the nas where you would like to store all files used by Scrypted (that way all settings will survive upgrades of the docker image). Specify the Mount Point as `/server/volume`.

![Volume](https://user-images.githubusercontent.com/13804067/158689753-2450ba34-6a9e-4b20-9f6d-973112e63005.png)

Then choose the "Network" tab and change the "Network Mode" to "Host"

![Network Mode](https://sanity.fail/Scrypted/Network-Mode.png) 

Select "Create" and you will see the summary, press "Ok" and you can now connect to Scrypted at https://{IP of nas}:10443/ 

![Summary Page](https://sanity.fail/Scrypted/Summary.png)
