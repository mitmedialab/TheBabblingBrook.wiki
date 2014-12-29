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
- Follow instructions, here, to get connected to a wifi network with a password (it requires editing a single file): https://learn.adafruit.com/adafruits-raspberry-pi-lesson-3-network-setup/setting-up-wifi-with-occidentalis 
- The instructions above say to edit the file: sudo nano /etc/network/interfaces. The shorter version they suggest didn't work.  The longer version, which did work, is here: 

`auto lo`

`iface lo inet loopback`
`iface eth0 inet dhcp`

`auto wlan0`
`allow-hotplug wlan0`
`iface wlan0 inet dhcp`
   `wpa-scan-ssid 1`
   `wpa-ap-scan 1`
   `wpa-key-mgmt WPA-PSK`
   `wpa-proto RSN WPA`
   `wpa-pairwise CCMP TKIP`
   `wpa-group CCMP TKIP`
   `wpa-ssid "My Secret SSID"`
   `wpa-psk "My SSID PSK"`

`iface default inet dhcp`

To connect at MIT, I edited this file to look like this:

`auto lo`

`iface lo inet loopback`
`iface eth0 inet dhcp`

`auto wlan0`
`allow-hotplug wlan0`
`iface wlan0 inet dhcp`
   `wpa-scan-ssid 1`
   `wpa-ap-scan 1`
   `wpa-key-mgmt WPA-PSK`
   `wpa-proto RSN WPA`
   `wpa-pairwise CCMP TKIP`
   `wpa-group CCMP TKIP`
   `wpa-ssid "My Secret SSID"`
   `wpa-psk "My SSID PSK"`

`iface default inet dhcp`

I'm not sure yet, but I think this means that if you're on the same wifi network, you can just type 'ssh raspberrypi.local' and get in!