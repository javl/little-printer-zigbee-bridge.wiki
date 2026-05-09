# Little Printer Zigbee Bridge - Setup Guide

The simplest way to fully replace your old bridge device is to use a Raspberry Pi. You don't need a very fast one for this to work: I like to use a Raspberry Pi Zero W as they are easy to find second-hand, are small and pretty cheap. Do make sure to get the `W` model as the original Raspberry Pi Zero doesn't have WiFi.

The new bridge device you'll create will connect to your network over WiFi (or use ethernet if you want) and by default communicates with [Nord Projects' Little Printer Sirius instance](https://littleprinter.nordprojects.co/).

## note
I’ve also been working on am ESP32 based bridge which is cheaper, smaller and completely plug-and-play, so if you just want to replace your bridge you might want to wait for a little bit to see if this will suit you more. 

## Other notes:
> * To prevent having to create a login system they decided to connect to Twitter for authenticating users. With Twitter becoming X the login link seems to have broken, but there is an easy fix: when you press the 'Sign in with Twitter' button you are redirected to an url like `https://twitter.com/i/oauth2/...`. Simply replace `twitter` with `x` so it reads `https://x.com/i/oauth2/...`).
> * This shouldn't be needed, but if you want to log in to the Raspberry Pi, the default username and password are `bridge` and `littleprinterlives`. You can change these in `/bootfs/user-data` after flashing (but before booting).
> * For security reasons SSH is disabled in this image by default. You can change this in the `/bootfs/user-data` file. Make sure to at least change the password, or better yet, disable password login and use a keyfile.

---

## Support
Did you find this tool useful? Feel free to support my open source tools - especially when using them commercially:

[![GitHub Sponsor](https://img.shields.io/badge/_-sponsor_on_Github-blue?logo=github)](https://github.com/sponsors/javl) [![BMC](https://img.shields.io/badge/Buy_Me_a_Coffee-orange?logo=buymeacoffee)](https://www.buymeacoffee.com/javl)
---

## What you need

* A micro SD card (a 'small' one like 8GB is fine)
* An SD card reader to read the card on your computer
* Raspberry Pi Zero W (or any other model)
* Power adapter for the Raspberry Pi
* A Zigbee USB dongle - I'm using the Sonoff ZBDongle-E
* An USB A to micro USB adapter (if you use a model that doesn't have full size USB ports, like the Zero)


## Installing software

In short, these are the steps needed to install the Zigbee bridge:

1. Download `little-printer-zigbee-bridge.img.gz` and flash it to an SD card
2. Open the boot partition of the SD card and edit `network-config` with your WiFi credentials
3. Eject the SD card, insert it into the Raspberry Pi, and power on

Below you'll find the extended instructions with screenshots.

---

## Step by step

### 1. Select model

Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) software and run it. Select any Raspberry Pi model from the list (doesn't matter which one).

<img width="675" height="480" alt="imager_step_01" src="https://github.com/user-attachments/assets/14f5a11f-9a15-4315-869e-e0827f23063b" />

### 2. Select Custom OS

For the operating system scroll down to `Use Custom` and in the popup that opens select the `little-printer-zigbee-bridge.img.gz` image you downloaded.

<img width="675" height="480" alt="imager_step_02" src="https://github.com/user-attachments/assets/23dc58b6-e803-44e5-99e3-bcec92a1a11c" />

### 3. Select your SD card

Select the SD card you want to write the image to. Double-check you are selecting the right one!

<img width="675" height="480" alt="imager_step_03" src="https://github.com/user-attachments/assets/d04af58c-f7af-431e-b542-13d51cb18ee2" />

### 4. Start writing the image to the card

Check the settings and click `WRITE` to start writing the image to the SD card. This can take a while.

> **Note:** if Raspberry Pi Imager asks whether you want to apply OS customisation settings, click **No**. WiFi is configured in the next step instead.

<img width="675" height="480" alt="imager_step_04" src="https://github.com/user-attachments/assets/ce49e3d2-24c9-4cef-a3ee-b1c9dbf6e39f" />

### 5. Set up WiFi credentials

When it's done, a partition called `bootfs` should appear in your file explorer (you might need to remove and re-insert the SD card).

Open `bootfs` and find the file called `network-config`. Open it in a text editor and fill in your WiFi network name and password:

```yaml
network:
  version: 2
  wifis:
    wlan0:
      dhcp4: true
      # Change this to your country code (ISO 3166-1 alpha-2)
      regulatory-domain: "NL"
      access-points:
        "YourNetworkName":
          password: "YourPassword"
      optional: false
```

Replace `YourNetworkName` and `YourPassword` with your WiFi credentials. Optionally update `regulatory-domain` to your country code (e.g. `GB`, `US`, `DE`).

Save the file when done.

### 6. Start the Pi and print!

That's it! Safely eject the SD card and insert it into your Raspberry Pi. Connect your Zigbee dongle and power the Pi.

The first boot takes a while (about 20 minutes on my RPi Zero W) as it will need to download and install some software. 

If your printer was already added on the website, check its printer status in the app or on the website - it should change to `online` and you'll be able to send your files! 

If you didn't add the printer yet, follow the original instructions:

1. Plug in your Little Printer.
2. Open it up and use something like a paperclip to press the button on the inside. Hold it until the light turns off.
3. Unplug the power adapter, put the paper back, and close the printer.
4. Power the printer again. Once it detects your network the LED on top will change. Press the button on top of the printer to print the claim code.
5. Enter the claim code on the website.
