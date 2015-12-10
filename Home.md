Welcome to the Grapschkiste wiki!

##links
http://www.raspberry-pi-geek.de/Magazin/2014/03/Kindgerechter-Audioplayer-mit-dem-Raspberry-Pi/%28offset%29/6
https://blog.milsystems.de/2013/08/wie-benutze-ich-die-raspberry-pi-als-qr-code-lesegeraet/

## if /dev/video0 is missing
sudo rpi-update # to make sure the v4L2 drive is available.
sudo modprobe bcm2835-v4l2 # to load it and create /dev/video0