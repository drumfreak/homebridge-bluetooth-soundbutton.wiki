In March of 2018, RASPBIAN STRETCH was released for Raspberry Pi and major updates to the bluetooth and audio handling have been implemented. For example, Pulse Audio is no longer recommended or required, as bluez or BlueAlsa have replaced the older stuff. In my experience, I started off with Jesse and later decided to backup my /home/pi and /etc configuration files, and start fresh with Stretch.  To do that, I used a separate memory card and setup Raspberry Pi Raspbian Stretch default (non N00bs) install.

## Bluetooth on Raspberry Pi 3 with Raspbian Stretch Notes:
* Disable onboard WIFI and use onboard LAN if sound is studering: 
> **Warning** this will disable your wifi, make sure you have a network cable!

`sudo nano /boot/config.txt`

`dtoverlay=pi3-disable-wifi`

## Bluetooth on Raspbian Stretch Bluez-Alsa / BlueAlsa and PulseAudio
 
* [Baby Bluetooth Steps on Raspberry Pi 3 - Raspbian Stretch](https://www.sigmdel.ca/michel/ha/rpi/bluetooth_01_en.html)
* [BlueAlsa and PulseAudio Together on Raspberry Pi 3 - Raspbian Stretch](https://wiki.archlinux.org/index.php/Bluetooth_headset)
* [Bluetooth Headphones on Raspberry Pi 3 - Raspbian Stretch](http://youness.net/raspberry-pi/how-to-connect-bluetooth-headset-or-speaker-to-raspberry-pi-3)
* [A2DP with ALSA and BlueAlsa and PulseAudio](http://variwiki.com/index.php?title=BlueZ5_and_A2DP)
* [ALSA dmix Plugin](https://alsa.opensrc.org/Dmix)
* [Linux ALSA sound notes](http://www.sabi.co.uk/Notes/linuxSoundALSA.html)
* [Combine or Aggregate Speakers with Alsa .asoundrc](http://www.6by9.net/output-to-multiple-audio-devices-with-alsa) - Note: Does not work with bluetooth yet.
* [Understanding Bluez5 A2DP Sinks with PulseAudio](http://variwiki.com/index.php?title=BlueZ5_and_A2DP)
