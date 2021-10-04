Please set your GPU Memory as high as possible as to minimize Problems when de- or encoding video.

To do this you can either use:
* The `raspi-config` command
* Edit your /boot/config.txt

# Raspi-config

Run `sudo raspi-config`, select number 4 - Performance Options
and select GPU Memory.

Set it to 256 for e.g. a Raspberry Pi 4.

# Editing /boot/config.txt

open /boot/config.txt in your favorite text editor (vi/nano...)
`vi /boot/config.txt`

and add a line to the end of the file with your wanted Gpu Memory Size:

`gpu_mem=256`