_Click_ ⯈ _to expand_

## How do I force the Circuit Shield to shut down?
Turn the power switch "OFF" then press the "mode" button

## Why does the LCD have a piece of the FPC cut?
The LCDs originally had a touch panel stuck to them and had to be removed. Part of the cable remains on the screen and can be safely ignored.
Remove any black pieces of tape that may be stuck to the front of the LCD before assembly.

## How do I get USB functionality?
A vertical USB male header is required, these can be purchased cheaply online, for example: https://www.aliexpress.com/item/32809504675.html

_Search terms: USB 2.0 Type A Female 4 Pin 2 Foot 180 Short body Flat Side_

## Where can I get a glass lens for the screen?
[bluishsquirrel.co.uk](https://bluishsquirrel.co.uk/collections/game-boy-pocket-lenses/products/glass-game-boy-pocket-solid-color-screen-lens?variant=31959234215983) has many designs, select "Screen Size - Kite's Circuit Shield" from the configuration options.

## How do I install Circuit Shield Software updates?
1. Enable SSH and check that the Circuit Shield is connected to Wi-Fi then log in to the Raspberry Pi Compute Module 3 Lite using SSH
2. Run the command `cd Circuit-Shield` then run the command `sudo ./update.sh`

## How do I connect to Wi-Fi without typing out a password?
Insert your Circuit Shield SD card into a PC then create a file called `wpa_supplicant.conf` using “Notepad++” that contains the text below (insert your own country, ssid and psk)
```shell
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="My Network Name"
    psk="mypassword"
    key_mgmt=WPA-PSK
}
```

## How do I hide the battery icon?
_Note that this will hide the icon until the battery reaches 20%, when it will then be shown_
1. Enable SSH and check that the Circuit Shield is connected to Wi-Fi then log in to the Raspberry Pi Compute Module 3 Lite using SSH
2. Open the file `/lib/systemd/system/cs-hud.service` by running the command `sudo nano /lib/systemd/system/cs-hud.service` then change

```
ExecStart=/home/pi/Circuit-Shield/cs-hud/cs-hud
```

to

```
ExecStart=/home/pi/Circuit-Shield/cs-hud/cs-hud -s
```

3. Press `CTRL` and `X` then press `ENTER` to save
4. Run the command `sudo reboot`

## How do I enable the joystick?
The joystick is already enabled, no further software configuration is required.
For the hardware there are two options, one is to use a 'slidepad' style joystick like to PSP1000 and the other is to use a PSVITA FPC joystick.
The FPC cable orientation is shown below, note that this is an ALPS replacement and is generally the best to use:

<details>
<summary>Click to expand
</summary>
<br />
[[images/CSh/J.jpg]]
<br />
</details>

## Is there a button template?
Gerbers: [Click to download gerbers](https://raw.githubusercontent.com/wiki/kiteretro/Circuit-Shield/files/CSH_BTN_TEMPLATE_V3_44x36.zip)
<br />
PDF (printable): [Click to download PDF](https://raw.githubusercontent.com/wiki/kiteretro/Circuit-Shield/files/CSH_BTN_TEMPLATE_V3_44x36.pdf)
<br />
DXF of outline: [Click to download DXF](https://raw.githubusercontent.com/wiki/kiteretro/Circuit-Shield/files/CSH_V3.1g.dxf)
<details>
<summary>Click to expand preview
</summary>
<br />
[[files/CSH_BTN_TEMPLATE_V3_44x36.PNG]]
<br />
</details>

## How do I collect the log files?
1. Plug a USB keyboard into the Circuit Shield
2. Press the `F4` key
3. Run the command `sudo cp /var/log/messages /boot/messages.txt`
4. Run the command `sudo cp /var/log/syslog /boot/syslog.txt`
5. Power off the Circuit Shield
6. Insert the SD card into a PC and collect the `messages.txt` and `syslog.txt` log files

## Can’t find the answer you’re looking for?
Check out the [support forum](https://www.sudomod.com/forum/viewforum.php?f=51) or e-mail kite@kiteretro.com
