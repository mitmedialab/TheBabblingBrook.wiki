Welcome to the TheBabblingBrook wiki!


### Basic Setup

We are using Raspberry Pi B+ model installed with NOOBS.

NOOBS is a system that allows one to choose different raspberry Pi systems.  We chose Raspbian during setup.  We also enabled ssh.  All this was done when starting up the RPi with the NOOBS distro, and connecting the system to an external monitor, mouse, and keyboard.

### Basic wifi setup

Plug in your USB network adapter. 

FOLLOWED THIS TO GET WIFI:
http://www.maketecheasier.com/setup-wifi-on-raspberry-pi/

We edited the wpa_supplicant.conf file and the /etc/network/interfaces file -- see our dir /raspberrypi for examples.

Go into Raspiconfig - Enable SSH in the UI.
https://learn.adafruit.com/adafruits-raspberry-pi-lesson-6-using-ssh/enabling-ssh

### Easy ssh into the Pi

Guide here:
http://www.raspberrypi.org/forums/viewtopic.php?f=26&t=7280

## Using Occidentalis (Adafruit alternative to NOOBS)

- Burn the SD image
- Boot up
- Performing 'resize' takes ... a looong time ... 
- login as 'pi', password 'raspberry'
- If you can connect to a 'password-less' network, then you should be good to go. Otherwise, follow instructions, here, to get connected to a wifi network with a password (it requires editing a single file): https://learn.adafruit.com/adafruits-raspberry-pi-lesson-3-network-setup/setting-up-wifi-with-occidentalis 
- (Note: even with an open network, I had to enter the name of the network using the previous bullet point's instructions -- then I deleted the line for the password.)
