# Installation

## The installation guide describes the following steps:

- Flash firmware to ESP32
- Wifi / Network Setup
- How to mount the Device
- Device configuration


## Firmware flash - esptool

Esptool needs python, so make sure you have installed python 3, run the following command to install esptool:

**pip install esptool**

After this is done, run the following commands to erase and flash the system, make sure you choose the right usb port:

Erase command:
**esptool.py --port /dev/cu.usbserial-0001 erase_flash**

Flash command:
**esptool.py --port /dev/cu.usbserial-0001 write_flash 0x1000 boot.bin 0x8000 filesystem.bin 0x10000 firmware_[version].bin**

Further information can be found on the [espressif webpage](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html)

## Wifi / network setup

1. Connect the blind motor via micro usb cable to power
2. Use your phone or notebook and search for wifi network „Blindsetup“ and connect, wifi password is „12345679“
3. Open the webinterface of the blind motor by opening the site „http://192.168.4.1/“
3. Go to page „Wifi“ and put in you local wifi name and wifi password and press „Submit“, system restarts and connects to your local wifi network and has now an ip from your local wifi router, you can check the router setting to find out the ip
4. Open the webinterface of the blind motor by opening the site http://[new Blind Motor IP]

## How to mount the device

The device is a replacement of the pearl chain drive, mount it like shown on the picture:

![Device mounted](https://github.com/mysmartblinds/mysmartblinds/blob/master/images/device_mounted.png)

## Device configuration

1. Go to page „Setup“ and follow the setup instructions written on the page, left/right is used, depending if the device is mounted on left or right side of the blind. Different blinds have different rolling mechanisms, so you got to find out which setting is the right one for you :)

- Sleep Mode sends the system into deep sleep between the up/down actions, set in the timer menu. The webinterface is not reachable while the device is sleeping

- Factory reset brings the system back to factory state and removes all data

2. Go to page „Timer“, set your time zone (check help link) and desired up/down times. The Blind will open and close by itself at those times

- If you use the system with a battery or power bank, then the sleep mode function comes handy in order to save energy

3. Go to page „Control“ in order to control the movement manually
