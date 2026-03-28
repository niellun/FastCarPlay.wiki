# Introduction

These are updated instructions for converting a combination of a Raspberry Pi Zero 2W and a Carlinkit dongle into a fully functional CarPlay/Android Auto system. These instructions are evolution of a [previous version of the guide](https://github.com/niellun/FastCarPlay/wiki/Raspbery-Pi-Setup), but are focused on a more minimal kiosk setup with faster boot times.

Instead of Raspberry Pi OS Lite, this version uses DietPi OS. However, the previous guide still contains a lot of useful information that is worth reviewing. With this setup, I was able to achieve 12 seconds from power-on to the splash screen, 20 seconds to application load, and 30 seconds until CarPlay starts on a Raspberry Pi Zero 2W.

> [!WARNING]  
> This is work in progress from 28.03, content will be added section by section

## Steps
1. [Flashing DietPi Os](#1-flashing)
2. [First boot and configuration](#2-configuration)
3. [Connect to WIFI using wpa_supplicant and systemd-networkd](#3-wpa-supplicant)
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

# 1 Flashing DietPi OS

> [!WARNING]  
> Work in progress

# 2 First Boot and Configuration

> [!WARNING]  
> Work in progress

# 3 Connect to Wi-Fi Using wpa_supplicant and systemd-networkd

> [!WARNING]  
> Work in progress

# 4 Set Up FastCarPlay CarPlay and Android Auto Receiver

> [!WARNING]  
> Work in progress

# 5 Splash Screen

> [!WARNING]  
> Work in progress

# 6 PipeWire Audio with Equalizer

> [!WARNING]  
> Work in progress

# 7 Optimize DietPi Boot on RPi

> [!WARNING]  
> Work in progress

# 8 Wi-Fi Connection and Hotspot Scripts

> [!WARNING]  
> Work in progress

# 9 Additional Hardware: AUX TV Output, I2S Audio, External Key Provider

> [!WARNING]  
> Work in progress
