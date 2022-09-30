## Example Setup of Docker on Single-board Computer

Hi there,

Thought I'd quickly share my dead easy to set up Scrypted/Docker config that has worked _exceptionally_ well for me for the past couple of months.

Hopefully might help someone else.

### Overview

Odroid single-board computer, running 'headless', Scrypted in a Docker container, booting/running from 16GB microSD but with 1TB USB SSD attached for video storage, hard-wired Ethernet (currently only) 3 cameras, Homekit, averages about 8% CPU utilisation.

End-to-end install, from blank SD card to running instance of Scrypted takes about 30 minutes (most of that time waiting for stuff to download & install).

### Hardware

*   Odroid N2
    *   [https://www.hardkernel.com/shop/odroid-n2-with-4gbyte-ram-2/](https://www.hardkernel.com/shop/odroid-n2-with-4gbyte-ram-2/)
    *   A cheap and exceptionally powerful single-board computer, pre-mounted on a really big heatsink, based on a 6 core Amlogic S922X CPU based on bigLITTLE architecture with 4GB RAM (they also have a nice little snap-on cover, good plugpack power supply, etc etc).
    *   Like a Raspberry Pi, but fast.  Really fast.  Has USB3 & 'proper' gigabit ethernet. 
    *   Runs very cool
    *   Normally only uses a couple of watts power whilst running Scrypted - even when rebroadcasting multiple video stream
    *   Also has some tremendous video decode/encode capabilities which I hope to be able to use later (using its Amlogic Video Engine (AVE-10) which supports hardware video decoding (VDEC) of MVC, MPEG-1/2/4, VC-1/WMV, AVS, AVS+, AVS2 RealVideo, MJPEG streams, H.264, H265-10 and VP9. Also video encoding up to 1080p60 H.264/H.265)
    *   My test/dev server is a Raspberry Pi, which has also been really good - just not as snappy
*   SanDisk Extreme microSD
    *   ⚠ Get the **\*A1\*** version NOT A2!  Ignore the hype - A2 requires kernel support to take on some of the card performance & management tasks, and Linux currently doesn't support that, so it's treated as a 'standard' SD card & is actually slower than the A1 whilst being more expensive…
*   Samsung T5 1TB USB3 portable SSD
    *   Cheap, reliable, fast, and voluminous.  I added this just to store HKSV videos, but will probably end up moving the OS etc over to this as well (rather than running from SD card).

The nice thing with this combination of SSD drive, USB3, the Odroid platform, and Armbian is that the drive mounts in "UAS" (USB attached SCSI) mode - which is significantly snappier than the 'normal' Bulk-Only Transport (BOT) protocol mode, in both random access and throughput dimensions. Many combinations of drive/SBC/OS flavour don't support this automatically, or even at all.

### Operating System

Armbian (currently Bullseye).  Dead easy to install.  Simply write the SD card with something like Balena Etcher, pop it into the Odroid, plug in keyboard/monitor/ethernet cable/power supply, and follow the simple instructions to set up keyboard, timezone, user account, etc. Takes about 5 minutes & you're done.

I found Armbian really simple to set up, incredibly stable & robust, and with a really well considered out-of-box preconfiguration to run as a headless server on a single-board computer with limited resources that boots off a microSD card.  For instance, use of zram for swap, RAM-based tmp folders, sensible log setup (writes to RAM with reduced writes to SD card), pre-rolled FSTRIM etc which all contribute to performance and long lifecycle by, for example, minimising SD card wear; maximising RAM utilisation; etc

The version for Raspberry Pi works really well and, in my opinion anyway, is _much_ easier to set up & manage than Raspbian.

⚠ NOTE: all the remaining setup/config steps are done whilst logged in as the root user

⇒ Make a convenient mount point for the SSD (eg `mkdir -p /mnt/surveillance`, whatever), plug in the USB drive, run `blkid` to get the UUID, and use that to create a sensible entry in `/etc/fstab`, eg: "`UUID=<the UUID from blkid> /mnt/surveillance exfat defaults,noatime,errors=remount-ro 0 2`"

### Docker

Use the Repository Install method for Docker Engine as per instructions at [https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).

This is literally copy/pasta 7 commands & you're done.  With the added benefit of '`apt upgrade`' from then on.

⚠ NOTE: Do **NOT** install `docker-compose`.  This is now deprecated, with the replacement built straight into docker (you'll see that the install instructions include `docker-compose-plugin`).

### Scrypted

*   Make a directory somewhere for scrypted (eg `mkdir -p /mnt/surveillance/scrypted`)
*   Make a couple of directories for Scrypted to use, for example  
       - /mnt/surveillance/scrypted/volume <- this is where all of Scrypted's configuration is written, and where its database is saved  
       - /mnt/surveillance/scrypted/hksv-clips <- this is where hksv files will end up being written... if you set up ‘HomeKit Secure Video Local Copy’
*   Create a '`compose.yaml`' file in your scrypted directory
```
mkdir -p /mnt/surveillance/scrypted
cd /mnt/surveillance/scrypted
nano compose.yaml
```
*   Run '`docker compose up -d`'  <== note: '`_docker compose_`', not ‘`_docker-compose_`’
*   Wait about 5 minutes for everything to download & set up
*   Et voila, connect to your new Scrypted instance at https://\<hostaddress>:10443/

My compose.yaml file:
```yaml
version: "3.5"

services:
    scrypted:
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped
        network_mode: host
        environment:
            - TZ=Antarctica/McMurdo
        volumes:
            - /mnt/surveillance/scrypted/volume:/server/volume
            - /mnt/surveillance/scrypted/hksv-clips:/server/volume/plugins/@scrypted/homekit/files/hksv
            - /etc/localtime:/etc/localtime:ro
        logging:
            driver: syslog
            options:
                mode: non-blocking
                tag: scrypted
```

####   
Notes:

*   **host** network mode so that Scrypted's network is 'directly connected' to the host machine's network.  Everything then 'just works'.  Alternative is to map lots of port ranges but that can be a real pain & quite tricky to get right (depending on what sort of services you want to run).  Generally, you really need to understand what you're doing if you're going to go down that particular alternative rabbit hole
*   the TZ environment variable (assuming you set your correct value: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), plus the `/etc/localtime` mapping (assuming you've set timezone up properly on the host, but that's part of the guided setup anyways and is a no-brainer), assures that everything that runs in the container is in the right timezone and properly localised
*   Assuming the SSD is mounted on `/mnt/surveillance`, then all your config, scrypted DB, video clips etc are written to the SSD in their own directories.  This makes it super-easy to back up, copy to other places, update the Scrypted docker image, move your whole install to another host (ie a more powerful PC) by just plugging the SSD into another box, etc etc.  Also means that all the DB update writes are going to SSD rather than microSD, which will significantly reduce SSD wear
*   strictly speaking, the hksv-clips mapping isn't necessary. If you didn't have it then you could simply dive into the `/mnt/surveillance/scrypted/volume/plugins/@scrypted/homekit/files/hksv` directory.  Having a separate mapping though  
       - makes it easier to find the clips, and  
       - through the power of Docker lets you 'split' off the hksv files (so they appear in the scrypted/hksv-clips directory, and the abovementioned deep directory is empty).  
*   This means you could store your config and database on one drive, and your clips on another, just by having two different mount points if you wanted
*   By using the syslog logging driver instead of the default Docker JSON driver (assuming you have syslog set up - but that comes pre-rolled with Armbian) I integrate several different log sources which sometimes makes it easier to debug problems because you can see what else is going on as well.  Also, in theory, reduces SD card writes as well
*   I don't user Watchtower.  Not a big fan of automatic ad-hoc fundamental changes to your entire platform.  I prefer to review changes and understand what I'm getting into before doing an update.  

### Updating the Docker image

Updates to the Docker image in this config are trivial"
```cd /mnt/surveillance/scrypted  
docker compose down  
docker compose pull  
docker compose up -d
```
... and you're done!

### Moving to a different machine
A great advantage of putting your config & mapped volumes on an external SSD is how easy it makes it to migrate to a different machine (for instance, your Pi isn't powerful enough to run the AI image processing & recognition, so you want to run it on a NUC, or old desktop machine with a GPU).

The really cool thing is that you can move between machine types and operating systems.  For instance from a Raspberry Pi to a Macbook.

Assuming the 'new' machine has docker installed and running, then it's as simple as:
*   Plug the SSD into the new machine
*   Mount the SSD as per the requirements of the operating system
*   Open a command prompt ('admin' or 'root' privileges)
*   Change to the directory containing the `compose.yaml` file 
*   Type `docker compose up -d`
*   You're done!

Anyways, hope someone finds this useful!