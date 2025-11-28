# Introduction
These are detailed instructions for converting a Raspberry Pi Zero 2W + Carlinkit device into a fully functional CarPlay/Android Auto system. This also serves as documentation of a long journey that I have gone with this setup, including lessons learned along the way.

The guide may also benefit beginners working on other Raspberry Pi projects, as it covers several general setup procedures commonly needed elsewhere.

Further will be all sequential steps required to get the set up. You should follow them in order unless you're looking for help with a specific part. Each page is designed to include complete, standalone instructions for each individual step. *Step 0: The story* can be skipped.

> [!WARNING]  
> This is work in progress. I will slowly add content to this guide

## Steps
0. [The story](#0-story)
1. [Flashing Raspberry Pi OS Lite](#1-flashing)
2. [Custom partition scheme: mount partitions, first boot, move /home to own partition](#2-partitioning)
3. [Connect to WIFI using wpa_supplicant and systemd-networkd](#3-wpa-supplicant)
4. [Optimise RPI boot: remove unnecessary services, overclock sd card, zram](#4-optimise-boot)
5. [Set up JWM minimal desktop with autologin](#5-minimal-desktop)
6. [Install ST (Simple Terminal) with scrollback support](#6-st-terminal)
7. [Set up sound (PWM or I2S) with pulseaudio](#7-audio)
8. [RPI AUX (TV) output](#8-tv-out)
9. [Set up FastCarPlay: Carplay and Android Auto receiver](#9-fastcarplay)
10. [Wifi connection and hotspot scripts, integrating them into JWM](#10-wifi-scripts)
11. Tweaking RPi cmd line and boot config
12. Overlay file system

## Prerequisites
This guide is build on following hardware:
- **Car Head Unit with HDMI or Analog input** - Or any other device that you will use as screen.
- **Raspberry Pi Zero 2 W** - This guide is specifically written for the Raspberry Pi Zero 2 W. Other models may require different configurations.
- **MicroSD Card** - I'm using 64GB UHS-II card for performance, you should be ok with minimum 16GB, Class 10 card.
- **Autokit Adapter** - CPC200-CCPA CarPlay Dongle. Any dongles that work with Autokit andorid application should be ok.
- **USB OTG Adapter** - Need to connect dongle, keyboard and mouse.
- **5V Power Supply**  - A reliable 5V, 2.5A power supply is essential for stable operation.
- **Optional: I2S Sound Card** - I'm using PCM5102A I2S player module. Any RPI compatible I2S should work. 

> [!IMPORTANT]  
>  - Throughout this guide, the username **carplay** will be used for the Raspberry Pi user account. You need to adjust commands if you are using different one.

# 0 Story
The idea of this project came when I was looking in a way to get apple car play for my old car. I have a special video input that allows to connect external media with RCA, but generally this can be used on any car that have some source of RCA input. In most cases reverse camera are connected as same RCA video input. So with a little bit of creativity this can be implemented on wide area of cases.

I wanted to have something minimalistic and fast, that I can seamlessly integrate as a ready made module. My research bring me to the Autobox dongle that promised to get Carplay for any Android device. At that point of time I had Orange PI at hand that can run Android OS, so my plans were just to plug and play. But things doesn't went quite smooth and I found a problems with connection RCA to Orange PI as well as I didn't want to have the whole Android system to boot for only one application.

From there I started to investigate other options to use the dongle with Linux and found [electric-monk's pycarplay](https://github.com/electric-monk/pycarplay) implementation. Also i decided to get really minimalistic and try to run everything on Raspberry Pi Zero 2W that I have already successfully connected to my car with RCA. But the problem came that all of the implementations were not using hardware decoding or required other frameworks that was not possible to run on 512 MB or RPI Zero 2W. So after several failed attempts to get smooth Carplay on RPI and digging into sources I decided to write own piece of software with something compilable to binary that will be CPU and Memory efficient and use HW decoding.

After some coding, protocol digging and learning new thing I have ended up with this project. Also I decided to document all the steps that will allow you to get from 0 to full kiosk mode Carplay solution, cause in attempts to build a solid minimalistic system that I want, I figure out that there are no good guidance on setting up a lot of things that for me looks essential. Or if the steps are described a lot of "details" what settings are doing and why they needed are missing. So I hope that this guide will help not only people who are building FastCarPlay but it will also allow others to learn how to set up simple and effective kiosk single app solutions with RPI with minimal CPU/Memory usage.

# 1 Flashing
Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Open it and choose your Raspberry Pi model.

![Flashing 1](pictures/rpi-flash1.png)

Choose **Raspberry Pi OS (other)** and select **Raspberry Pi OS Lite (32-bit)**. This provides a minimal Debian-based system with lower memory footprint.

![Flashing 2](pictures/rpi-flash2.png)

Select the target micro-SD card you have inserted.

![Flashing 3](pictures/rpi-flash3.png)

> [!NOTE]  
> There was a bug with **Customisation** step at the version 2.0.0 that do not create user properly. If customisation is working, set up hostname and locale as needed. Define the username and password. We will connect RPI directly to screen and keyboard and configure networking manually later, so leave the **Wi-Fi** section empty settings empty. 
> SSH also can be enabled so you can connect to the device later. Password authentication is sufficient for basic use and avoids managing key files, though public key authentication provides stronger security. In this setup the system won’t be connected to the internet except when manually managed or updated, so password authentication is sufficient.

Skip customisation step to set up accounts and locales on first boot.

![Flashing 4](pictures/rpi-flash4.png)

Review the configuration and write the image to the SD card. Wait for the process to finish.

![Flashing 5](pictures/rpi-flash5.png)

# 2 Partitioning
> [!NOTE]  
>This optional step prepares the system for an overlay filesystem, allowing the core system to run in read-only mode while keeping the user directory writable. It also creates a Linux swap partition. If you don’t need an overlay setup, you can skip this and boot the Pi normally. The SD card partitions will be expanded automatically on first boot.

In this step we create additional SD-card partitions for **swap** and the **home folder**. This allows the OS partition to run in read-only mode using an **overlay filesystem**, reducing write operations and improving stability and protection. At the same time, data can still be written to **/home** without disabling the overlay for persistent files or frequent updates.

## Partitioning with gparted
You will need a Linux machine or a virtual machine running any Linux distribution. Install **gparted** on your system (use apt on Debian-based systems):
``` shell
sudo apt install gparted
```
> [!IMPORTANT]  
You need to perform partitioning after flashing the image to the SD card. On the first boot, RPI OS will expand the initial partition to fill the SD card, and shrinking it afterward is more complicated and risky.

Plug your SD card in, or attach it to the virtual machine. Open **gparted** and select the SD card. You should see the **bootfs** and **rootfs** partitions, followed by free space.

**bootfs** contains the bootloader and firmware files needed for the system to start. **rootfs** holds the main filesystem with the OS and applications.

![Partitioning 1](pictures/rpi-partition1.png)

First, increase the size of **rootfs**. Open *Partition* → *Resize/Move* and set the new partition size. About 8 GB is sufficient for a minimal setup.

![Partitioning 2](pictures/rpi-partition2.png)

Next, create a partition for **/home**. Choose *Partition* → *New* and set *Free space following* for swap (at least 512 MB on an RPI Zero 2W). Set the filesystem to **ext4**, enter a label such as **home**.

![Partitioning 3](pictures/rpi-partition3.png)

Finally, create the swap partition using the remaining unallocated space. Use *Partition* → *New*,  choose the **linux-swap** filesystem type and enter a label such as **swap**.

![Partitioning 4](pictures/rpi-partition4.png)

Review the changes and apply them

![Partitioning 5](pictures/rpi-partition5.png)

## First boot

## Mount partitions


# 3 WPA-Supplicant

# 4 Optimise boot

# 5 Minimal desktop

# 6 ST terminal

# 7 Audio

# 8 TV Output

# 9 FastCarPlay

# 10 Wifi scripts
> [!TIP]
> Our setup does not require a constant Wi-Fi connection, so we will manually enable Wi-Fi only when needed to install updates or create a hotspot to access the Pi for logs or control without internet.
> To achieve this, we will create two scripts:
> - Connect to wifi using WPA Supplicant (step 3)
> - Start wifi hot spot using hostapd with DHCP service using dnsmasq. 
> 
> Additionally, we will add these scripts to the JWM mouse menu (step 5) for quick access.

The scripts will be stored in the `/opt/scripts` directory. First, create this directory:
``` shell
sudo mkdir /opt/scripts
```
## WIFI hotspot with DHCP
We will use **hostapd** to configure the hotspot and **dnsmasq** to provide DHCP addresses to connected clients. First, install both packages:
``` shell
sudo apt install dnsmasq
sudo apt install hostapd
```
Since we will run these services manually, disable **dnsmasq** from starting automatically and stop it:
``` shell
sudo systemctl disable dnsmasq.service
sudo systemctl stop dnsmasq
```
Next, configure the Wi-Fi hotspot by creating the hostapd configuration file:
``` shell
sudo nano /etc/hostapd/hostapd.conf
```
Add the following content, adjusting SSID, password and other settings as needed:
```
interface=wlan0 
driver=nl80211
ssid=Carplay
hw_mode=g
channel=6
wmm_enabled=0
auth_algs=1
wpa=2
wpa_passphrase=wifipassword
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
country_code=US
max_num_sta=5
```
> [!NOTE]  
> Replace values of interface with your wireless interface, ssid with network name and wpa_passphrase with wifi password

- **interface** - Specifies the wireless interface used for the access point
- **driver** - Select driver for wireless device, nl80211 is standard for modern Linux wireless devices and supports most Wi-Fi chipsets
- **ssid** - The network name broadcasted by the AP
- **hw_mode** - Operation mode, 802.11g is compatible with most of devices.
- **channel** - Wifi channel number in the 2.4 GHz band
- **wmm_enabled** - Controls Wi-Fi Multimedia (WMM), which prioritizes traffic for better Quality of Service (QoS)
- **auth_algs** -  Authentication algorithm. Bit field: 1: WPA, 2: WEP, 3: Both. 
- **wpa** -  Select WPA security protocol version
- **wpa_passphrase** - Wi-Fi password (must be 8–63 characters)
- **wpa_key_mgmt** - Key management algorithm for WPA, PSK is suitable for small networks
- **rsn_pairwise** -  Select encryption for WPA, AES-CCMP is secure and standard
- **country_code** - Specifying the country code ensures compliance with local Wi-Fi regulations
- **max_num_sta** - Limits the number of connected clients

Create a script to start and manage the Wi-Fi access point:
``` shell
sudo nano /opt/scripts/enable_ap.sh
```
The script will enable Wi-Fi, stop any existing connections, and set up the Wi-Fi access point address according to our configuration to 10.0.10.1. It then starts the DHCP service to assign client IPs in the range 10.0.10.2 to 10.0.10.20. The `&` at the end of each start command runs the service in the background in separate process, allowing the script to continue without blocking. Add the following to the file:
``` shell
#!/bin/bash

echo "> Stopping services"
sudo rfkill unblock wifi
sudo killall hostapd dnsmasq wpa_supplicant

echo "> Setting static IP on wlan0"
sudo ip link set wlan0 down
sudo ip addr flush dev wlan0
sudo ip addr add 10.0.10.1/24 dev wlan0
sudo ip link set wlan0 up

echo "> Starting dnsmasq"
sudo dnsmasq --interface=wlan0 --bind-interfaces --dhcp-range=10.0.10.2,10.0.10.20,255.255.255.0,12h &

echo "> Starting hostapd"
sudo hostapd /etc/hostapd/hostapd.conf &
```
> [!NOTE]  
> Replace wlan0 with your wireless interface

Finally, make the script executable with:
``` shell
sudo chmod +x /opt/scripts/enable_ap.sh
```

## Connect to WIFI with WPA Supplicant
For wifi connection we will use same wpa_supplicant configuration that we created on step 3. Create the script to run wpa_supplicant manually.
``` shell
sudo nano /opt/scripts/connect_wifi.sh
```
Put the following into the file. The script will activate wifi, stop any active wifi connections, connect to wifi using wpa_supplicant and start service that sync time with NTP server.
``` shell
#!/bin/bash

echo "> Stopping services"
sudo rfkill unblock wifi
sudo killall hostapd dnsmasq wpa_supplicant

echo "> Resetting wlan0"
sudo ip link set wlan0 down
sudo ip addr flush dev wlan0
sudo ip link set wlan0 up

echo "> Starting wpa_supplicant"
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
sudo systemctl start systemd-timesyncd.service
```
> [!NOTE]  
> Replace wlan0 with your wireless interface, replace wpa_supplicant-wlan0.conf with wpa supplicant configuration created on step 3

Finally we need to make script executable and disable automatic start of wpa_supplicant and timesync services cause we will run them manually now
``` shell
sudo chmod +x /opt/scripts/connect_wifi.sh
sudo systemctl disable systemd-timesyncd.service
sudo systemctl disable wpa_supplicant.service
sudo systemctl disable wpa_supplicant@wlan0.service
```
## Enable SUDO in scripts
Our scripts are using SUDO which require elevate permissions. Thats require to enter password, but we want to run scripts from menu. So we need to configure our user to run sudo commands without password. There is a way to configure certain commands only, but simple (and less secure) way is to enable everything.
> [!WARNING]  
> This might be already enabled on Raspberry Pi OS, so check if you can run those scripts without password

Create extra configuration for /etc/sudoers
``` shell
sudo nano /etc/sudoers.d/010_pi-nopasswd
```
Put this into the file. Enable your user to execute all sudo commands without password
```
raspberry ALL=(ALL) NOPASSWD: ALL
```
## Add wifi scripts to JWM
Now we can add wifi scripts to JWM click menu. Edit main configurations
``` shell
sudo nano /etc/jwm/system.jwmrc
```
Under \<RootMenu> add following lines. You can also add \<Separator> to make it into own section.
``` xml
<Program label="Enabe Aceess Point" icon="network-wireless">/opt/scripts/enable_ap.sh</Program>
<Program label="Connect to Wi-Fi" icon="network-wireless">/opt/scripts/connect_wifi.sh</Program>
```
Now you can restart JWM from mouse menu to check that scripts are there. After reboot you will need to activate one of those scripts to connect to wifi.
# 11 Tweaks

# 12 Overlay FS
