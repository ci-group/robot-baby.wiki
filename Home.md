Welcome to the robot-baby wiki!

# Setup

## Setup raspian

- format sd-card with latest version of raspian (jessie as I write this)
- modify `/etc/network/interfaces` to
```
auto lo
iface lo inet loopback

iface eth0 inet dhcp

allow-hotplug wlan0
iface wlan0 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```
- modify `/etc/wpa_supplicant/wpa_supplicant.conf`
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
        ssid="WIFI network name"
        #psk="your password"
        psk=your psk if you don't want to save the password in a file
}
```
and modify `/etc/hostname` so that you can quickly recognize the robot after login

## Install dependencies

Do first and `apt-get update && apt-get upgrade`. Then with apt-get install add this packages:
- git
- ...


## Download and install roboy-baby software

`$ git clone https://github.com/ci-group/robot-baby.git`