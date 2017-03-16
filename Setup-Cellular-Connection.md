Raspian, the default OS for Raspberry Pi, comes with [usb_modeswitch](http://www.draisberghof.de/usb_modeswitch/) which enables most of the USB modems to work out-of-the-box with the Pi by plug-n-play. 

* [Disable WiFi](#wifi)
* [Activate Aeris SIM](#activate)
* [Connect the USB Modem](#modem)
* [Connect to the Aeris Cellular Network](#cellular)

<a name="wifi"/>

## Disable WiFi

You can disable WiFi either from the GUI or from the command line. In this project, we will use the command line utility 'nmcli' to manage wifi so we can script it. In order to do so, we first need to remove 'wlan0' from _/etc/network/interfaces_:

```sh
$ sudo vi /etc/network/interfaces
```

Then comment out 'wlan0" like the following:
```sh
# Comment out for the Pi Day
#allow-hotplug wlan0
#iface wlan0 inet manual
#    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

Next, add a "usb0" interface to the same file:
```sh
# Added for ZTE modem MF691
auto usb0
iface usb0 inet dhcp
```
Our cellular modem will use this new interface later to automatically acquire an IP address from the Aeris network.

Reboot the Pi after all is done.

Then disable wifi using _nmcli_:

```sh
$ nmcli radio wifi off
```

Now we are ready to proceed to set up the cellular connection.

<a name="activate"/>

## Activate Aeris SIM

Follow the [SIM activation process](http://neo.aeris.com/support/get-started/get-started-overview/) from Aeris to complete the SIM activation. Then note down the ICCID of your SIM card. You will need this ICCID later in other steps in this tutorial.

When you are still in the Aeris portal, note down the APN assigned for your SIM. It is "neo.iot.net" for this project:

[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/check_apn.png]]

Finally, install the SIM card into the modem after your SIM is successfully activated in the Aeris portal.

<a name="modem"/>

## Connect the USB Modem

Plug in the USB modem. Wait for the light indicator to turn blue. Then check if the USB device has been switched to the modem mode:

```sh
$ sudo lsusb
Bus 001 Device 005: ID 413c:2003 Dell Computer Corp. Keyboard
Bus 001 Device 004: ID 046d:c00e Logitech, Inc. M-BJ58/M-BJ69 Optical Wheel Mouse
Bus 001 Device 017: ID 19d2:1203 ZTE WCDMA Technologies MSM MF691 [ T-Mobile webConnect Rocket 2.0]
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter
Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp.
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

Note the line containing "ID 19d2:1203 ZTE WCDMA Technologies MSM MF691" in the output. The number "1203" indicates that the USB is now in the modem mode. It is also confirmed by the modem model "MF691" in the output. If the output doesn't have a modem model but rather displays "USB mass storage", then the USB device has not been switched to the modem mode. In that case, unplug the modem and plug it back in again. This will usually fix the problem. If not, follow the troubleshooting guide [here](http://www.draisberghof.de/usb_modeswitch/#usage).

Once the USB modem is actually switched to the modem mode, we can find the device file connected to the modem using 'dmesg':
```sh
$ dmesg | grep tty
[25534.967721] cdc_acm 1-1.2:1.1: ttyACM10: USB ACM device
[25534.974510] cdc_acm 1-1.2:1.3: ttyACM11: USB ACM device
```
It is not unusual for the modem to be connected with 2 tty devices. Any one will work if you want to open an AT terminal to the modem. But we will use a Modem Manger utility called "mmcli" instead because it is much simpler to use than raw AT commands.

<a name="cellular"/>

## Connect to the Aeris Cellular Network

Among many cellular setup utilities, Modem Manager is one of those simpler ones that make the entire process a snap. First, let the Modem Manager auto detect the modem:

```d
$ sudo mmcli -L

Found 1 modems:
        /org/freedesktop/ModemManager1/Modem/5 [T-Mobile] MF691
```
This output shows that the Modem Manager has found the modem at interface "5". You will use that interface number in the next command to connect to the cellular network.

Locate the APN, e.g. "neo.iot.net", from the Aeris portal and use that APN to connect to the Aeris network:

```d
$ sudo mmcli -m 5 --simple-connect="apn=neo.iot.net"
successfully connected the modem
```

Now you can check that the modem has acquired an IP from the Aeris network:

```d
$ ifconfig

usb0      Link encap:Ethernet  HWaddr 02:9e:70:78:07:9c
          inet addr:10.136.181.51  Bcast:10.136.181.255  Mask:255.255.255.0
          inet6 addr: fe80::e828:46ce:a99d:13b2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:34 errors:0 dropped:0 overruns:0 frame:0
          TX packets:70 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:3698 (3.6 KiB)  TX bytes:11400 (11.1 KiB)

```
Note the IP address next to "inet addr:" in the output. It should mach the IP address in the Aeris portal:

[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/check_ip.png]]

That's all for setting up the cellular connection!

[[>>Publishing Data to Cloud | Publishing Data to Cloud]]