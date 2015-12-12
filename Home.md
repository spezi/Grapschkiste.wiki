Welcome to the Grapschkiste wiki!

##links
http://www.raspberry-pi-geek.de/Magazin/2014/03/Kindgerechter-Audioplayer-mit-dem-Raspberry-Pi/%28offset%29/6
https://blog.milsystems.de/2013/08/wie-benutze-ich-die-raspberry-pi-als-qr-code-lesegeraet/
## ssh mit x
 ssh -X
 startlxde oder lxsession

## if /dev/video0 is missing
sudo rpi-update # to make sure the v4L2 drive is available.
sudo modprobe bcm2835-v4l2 # to load it and create /dev/video0



## usb soundkarte läuft nur im usb 1 mode
Did you lower USB-speed, yet?
In /boot/cmdline.txt :
dwc_otg.speed=1

http://wiki.linuxaudio.org/wiki/raspberrypi

If your soundcard can't work with USB1.1, you can't use it. Raspberry Pi doesn't work well with USB2.0 Soundcards.
There is an USB-Audio-Fix you could try. (But it doesn't work for me)

http://www.raspyfi.com/raspberry-pi-usb-audio-fix/

(the instructions on this site are old, the fix is included in the "next"-branch, not "fiq_split"-branch:)

sudo apt-get install git-core
sudo wget http://goo.gl/1BOfJ -O /usr/bin/rpi-update && sudo chmod +x /usr/bin/rpi-update
sudo BRANCH=next rpi-update

best regards
