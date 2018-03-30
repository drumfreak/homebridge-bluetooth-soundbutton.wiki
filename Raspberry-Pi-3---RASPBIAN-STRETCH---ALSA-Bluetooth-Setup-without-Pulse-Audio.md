In March of 2018, RASPBIAN STRETCH was released for Raspberry Pi and major updates to the bluetooth and audio handling have been implemented. For example, Pulse Audio is no longer recommended or required, as bluez or BlueAlsa have replaced the older stuff. In my experience, I started off with Jesse and later decided to backup my /home/pi and /etc configuration files, and start fresh with Stretch.  To do that, I used a separate memory card and setup Raspberry Pi Raspbian Stretch default (non N00bs) install.

## Useful Links: 
* [ALSA dmix Plugin](https://alsa.opensrc.org/Dmix)
* [Linux ALSA sound notes](http://www.sabi.co.uk/Notes/linuxSoundALSA.html)

## Raspberrian Stretch Bluez-Alsa / BlueAlsa and PulseAudio


## Raspberry Pi Other Notes:
* Disable onboard bluetooth and use LAN if sound is studdering: `/boot/config.txt`
`dtoverlay=pi3-disable-wifi`

* [Baby Bluetooth Steps on Raspberry Pi 3 - Raspbian (Stretch)](https://www.sigmdel.ca/michel/ha/rpi/bluetooth_01_en.html)
* [BlueAlsa and PulseAudio Together on Raspberry Pi 3 - Raspbian (Stretch)] (https://wiki.archlinux.org/index.php/Bluetooth_headset)
* [BlueAlsa and PulseAudio Bluetooth on Raspberry Pi 3 - Raspbian (Stretch)] (http://youness.net/raspberry-pi/how-to-connect-bluetooth-headset-or-speaker-to-raspberry-pi-3)
* [A2DP with ALSA and BlueAlsa and PulseAudio](http://variwiki.com/index.php?title=BlueZ5_and_A2DP)
