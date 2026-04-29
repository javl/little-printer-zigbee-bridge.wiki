The simplest way to fully replace your old bridge device is to use a Raspberry Pi. You don't need a very fast one for this to work: I like to use a Raspberry Pi Zero W as they are easy to find second-hand, are small and pretty cheap. Make sure to get the `W` model as the original Raspberry Pi Zero doesn't have wifi.

The new bridge device you'll create can connect to your network over WiFi (or use ethernet if you want) and will communicate with [Nord Projects' Little Printer Sirius instance](https://littleprinter.nordprojects.co/) by default. 

> **A quick note on Nord Projects' system**: to prevent having to create a login system they decided to connect to Twitter for authenticating users. With Twitter becoming X the login link seems to have broken, but there is an easy fix: when you press the 'Sign in with Twitter' button you are redirected to an url like `https://twitter.com/i/oauth2/authorize?...`. Simply replace `twitter` with `x` so it reads `https://x.com/i/oauth2/authorize` and press enter to reload the page).


## What you need:

* A micro SD card (a 'small' one like 8Gb is fine)
* An SD card reader to read the card on your computer
* Raspberry Pi Zero W (or any other model)
* Power adapter for the Raspberry Pi
* A Zigbee USB dongle. I'm using the Sonoff ZBDongle-E
* A USB A to micro SUB adapter to connect the dongle to the Pi (if you use a model that doesn't have full size USB ports, like the Zero(


## Installing software

In short, these are the steps needed to install the Zigbee bridge code. Below you'll find the extended instructions with screenshots.

1. Download little-printer-zigbee-bridge.img.gz and flash it to an SD card using [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [balenaEtcher](https://etcher.balena.io/)
2. After flashing, open the boot partition of the SD card (visible on Windows, Mac, and Linux as a small FAT drive)
3. Open network-config and replace YourNetworkName and YourPassword with your WiFi credentials
4. Optionally update regulatory-domain to your country code (e.g. GB, US, DE)
5. Save the file, eject the SD card, and insert it into the Raspberry Pi
6. Power on - the Pi will configure WiFi, install Python dependencies, and start the bridge automatically on first boot. The first boot takes a little longer than usual while dependencies are installed.

## Using Raspberry Pi imager

We'll set up the script from our computer (not from the Pi). Download the [Rasperry Pi Imager](https://www.raspberrypi.com/software/) software and run it.

### 1. Select model
Select the Raspberry Pi model you are using from the list

<img width="675" height="480" alt="imager_step_01" src="https://github.com/user-attachments/assets/14f5a11f-9a15-4315-869e-e0827f23063b" />

### 2. Select Custom OS 
For the operating system (OS) scroll down to `Use Custom` and in the popup that opens select the `little-printer-zigbee-bridge.img.gz` image you downloaded.

<img width="675" height="480" alt="imager_step_02" src="https://github.com/user-attachments/assets/23dc58b6-e803-44e5-99e3-bcec92a1a11c" />

### 3. Select your SD card
Select the SD card you want to write the image to. Double-check you are selecting the right one!

<img width="675" height="480" alt="imager_step_03" src="https://github.com/user-attachments/assets/d04af58c-f7af-431e-b542-13d51cb18ee2" />

### 4. Start writing file to card 
Check the settings and click `WRITE` to start writing the image to the SD card. The writing itself can take a while.

<img width="675" height="480" alt="imager_step_04" src="https://github.com/user-attachments/assets/ce49e3d2-24c9-4cef-a3ee-b1c9dbf6e39f" />

### 5. Setup WiFi credentials 
When it's done, two new partitions should appear in your file explorer (you might have to remove and re-insert the SD card into the card reader). 

Enter the one called `bootfs'. Create a file called `wifi.txt` (all lowercase) and paste the following code into it. Update the `SSID` and `PASSWORD` values to match your network.

```ini
# Enter your WiFi credentials below, then save the file.
# This file will be deleted automatically on first boot for security.

SSID=YourNetworkName
PASSWORD=YourPassword

# Optional: set your country code (default: GB)
# COUNTRY=GB
```

<img width="675" height="480" alt="imager_step_06" src="https://github.com/user-attachments/assets/c13179c4-6902-4ca1-a55d-17d44e44c38c" />

### 6. Start the pi and print!
Thats it! Safely eject your SD card, insert it into your Raspberry Pi. Connect your Zigbee dongle and power the Pi.

Booting might take a while (up to a few minutes), but if you check your printer status in the app or on the website it should change to `online` and you should be able to send your files!
