Select the Raspberry Pi model you are using:

<img width="675" height="480" alt="imager_step_01" src="https://github.com/user-attachments/assets/14f5a11f-9a15-4315-869e-e0827f23063b" />

For the operating system (OS) scroll down to `Use Custom` and in the popup that opens select the `little-printer-zigbee-bridge.img.gz` image you downloaded.

<img width="675" height="480" alt="imager_step_02" src="https://github.com/user-attachments/assets/23dc58b6-e803-44e5-99e3-bcec92a1a11c" />

Select the SD card you want to write the image to. Double-check you are selecting the right one!

<img width="675" height="480" alt="imager_step_03" src="https://github.com/user-attachments/assets/d04af58c-f7af-431e-b542-13d51cb18ee2" />

Check the settings and click `WRITE` to start writing the image to the SD card. The writing itself can take a while.

<img width="675" height="480" alt="imager_step_04" src="https://github.com/user-attachments/assets/ce49e3d2-24c9-4cef-a3ee-b1c9dbf6e39f" />

When it's done, two new partitions should appear in your file explorer (you might have to remove and re-insert the SD card into the card reader). 

Enter the one called `bootfs'. Create a file called `wifi.txt`, paste the below code into it and update the `SSID` and `PASSWORD` values to match you network. Optionally uncomment the `COUNTRY` line by removing the `#` character, and update it to match your country.

<img width="675" height="480" alt="imager_step_06" src="https://github.com/user-attachments/assets/c13179c4-6902-4ca1-a55d-17d44e44c38c" />


```ini
# Enter your WiFi credentials below, then save the file.
# This file will be deleted automatically on first boot for security.

SSID=YourNetworkName
PASSWORD=YourPassword

# Optional: set your country code (default: GB)
# COUNTRY=GB
```

Thats it! Safely eject your SD card, insert it into your Raspberry Pi. Connect your Zigbee dongle and power the Pi.

Booting might take a while, but if you check you're printer status in the app or on the website it should change to `online` and you can send your receipts!
