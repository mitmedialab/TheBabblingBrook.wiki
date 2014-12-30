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

I followed the instructions for setting up the Google voice translate thing (in the associated issue in this repo), which required installing some 'alsa-' related tools, and then also, in order to make sure audio will go out of the headphone jack, use the amixer command (may need to install if using Occidentalis), here:

http://www.raspberrypi.org/documentation/configuration/audio-config.md

This required additionally installing 'amixer', via:

> sudo apt-get install mpg321 

And making sure that we've set the output to the headphone jack, via:
> sudo amixer cset numid=3 1



