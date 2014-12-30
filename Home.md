Welcome to the TheBabblingBrook wiki!


### General Notes

- [General Development Notes](https://github.com/c4fcm/TheBabblingBrook/wiki/General-Development-Notes): miscellaneous useful stuff that can then be pulled out as 'special topics', below.

### Special Topics / Tutorials

- [Rasbperry Pi Setup](https://github.com/c4fcm/TheBabblingBrook/wiki/Raspberry-Pi-Installation) - SD card formatting, setting up ssh + wireless, etc.

### Sensors

- [Setting up general Arduino-based sensors](https://github.com/c4fcm/TheBabblingBrook/wiki/Sensors)
- http://www.raspberrypi.org/documentation/usage/audio/
- Need to install serial via sudo apt-get install python-serial

### Speakers

Using the Occidentalis distro, I followed the instructions for setting up the Google voice translate thing (in the associated issue in this repo), which required installing some 'alsa-' related tools (alsa, and mplayer, and etc -- just follow the instructions):

http://www.raspberrypi.org/documentation/configuration/audio-config.md

Then, to make sure that audio went out the headphone jack, I needed to install amixer, via:

> sudo apt-get install mpg321 

Note: this may not be necessary on Raspbian, which I think already has amixer installed.

And making sure that we've set the output to the headphone jack, via:

> sudo amixer cset numid=3 1

# Speech Synthesis on the Pi

A nice guide to various options, here:
http://elinux.org/RPi_Text_to_Speech_%28Speech_Synthesis%29

