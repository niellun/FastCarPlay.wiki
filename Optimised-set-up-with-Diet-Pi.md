# Introduction

These are updated instructions for converting a combination of a Raspberry Pi Zero 2W and a Carlinkit dongle into a fully functional CarPlay/Android Auto system. These instructions are evolution of a [previous version of the guide](https://github.com/niellun/FastCarPlay/wiki/Raspbery-Pi-Setup), but are focused on a more minimal kiosk setup with faster boot times.

Instead of Raspberry Pi OS Lite, this version uses DietPi OS. However, the previous guide still contains a lot of useful information that is worth reviewing. With this setup, I was able to achieve 12 seconds from power-on to the splash screen, 20 seconds to application load, and 30 seconds until CarPlay starts on a Raspberry Pi Zero 2W.

> [!WARNING]  
> This is work in progress from 28.03, content will be added section by section

## Steps
1. [Flashing DietPi Os](#1-flashing)
2. [First boot and inital set up](#2-initial-setup)
3. [Connect to WIFI using wpa_supplicant and systemd-networkd](#3-wpa-supplicant)
4. [Configure DietPI](#4-configuration)
4. [Set up FastCarPlay Carplay and Android Auto receiver](#4-fastcarplay)
5. [Splash screen](#5-splash-screen)
6. [Pipewire audio with equalizer](#6-pipewire)
7. [Optimize DietPi boot on RPI](#7-optimise-boot)
8. [Wi-Fi connection and hotspot scripts](#8-wifi-scripts)
9. [Additional hardware: AUX TV Output, I2S Audio, External key provider](#9-Additional-hardware)

## Prerequisites
This guide is build on following hardware:
- **Car Head Unit with HDMI or Analog input** - or any other device you will use as a display.
- **Raspberry Pi Zero 2 W** - this guide is specifically written for this model. Other models may require different configurations.
- **MicroSD Card** - Use UHS-II card for performance. A minimum 16GB Class 10 card should be enough, but faster cards will reduce boot times.
- **Autokit Adapter** - CPC200-CCPA CarPlay dongle. Any dongle that works with the Autokit Android application should be fine.
- **USB OTG Adapter** - required to connect the dongle and a keyboard.
- **5V Power Supply**  - a reliable 5V, 2.5A power supply is essential for stable operation.
- **Optional: I2S Sound Card** - this guide is based on PCM5102A I2S module. Any Raspberry Pi–compatible I2S device should work.

> [!IMPORTANT]  
>  - Throughout this guide, the username **carplay** is used for the Raspberry Pi user account. Adjust commands accordingly if you use a different username.

# 1 Flashing

Download Diet PI https://dietpi.com/#download
Exctract DietPi_RPi234-ARMv8-Trixie
Blena etcher
Select image
Select device
Flash
Wait Flashing and Validation

> [!WARNING]  
> Work in progress

# 2 Initial Setup

##Initial set up
Insert flash card, Connect display, keyboard
Boot RPI
login root, dietpi
Network settings
Ethernet off
IPv6 off
Onboard wifi on
WiFi enable
Set up country
Scan
Select network
Apply
Back
Exit
Reboot
login root, dietpi
Wait for diet pi Software Update
select keyboard layout
new password
repeat password
software update password
repeat
Disable serial/UART console -> yes
Dietpi software: defaults Desktop [None], SSH Server [Dropbear], Log system [DietPi-RAMlog #1] -> Install
Do you wish to continue as a pure minimal image -> yes
Diet-Pi survey -> as you wish
ip addr to get ip
connect with

> [!WARNING]  
> Work in progress

# 3 Configuration

> [!WARNING]  
> Work in progress

# 3 Wpa Supplicant

sudo iw dev
wpa_passphrase WifiSSID WifiPassword | sudo tee /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
sudo nano /etc/wpa_supplicant/wpa_supplicant-wlan0.conf

add 
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
country=US

sudo nano /etc/systemd/network/25-wlan.network

[Match] 
Name=wlan0 

[Network] 
DHCP=yes
# Optional DNS server 
DNS=8.8.8.8


> [!WARNING]  
> Work in progress

# 4 FastCarPlay

> [!WARNING]  
> Work in progress

# 5 Splash Screen

> [!WARNING]  
> Work in progress

# 6 Pipewire

> [!WARNING]  
> Work in progress

# 7 Optimise Boot

> [!WARNING]  
> Work in progress

# 8 Wifi Scripts

> [!WARNING]  
> Work in progress

# 9 Additional Hardware

> [!WARNING]  
> Work in progress