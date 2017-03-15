Raspian, the default OS for Raspberry Pi, comes with [usb_modeswitch](http://www.draisberghof.de/usb_modeswitch/) which enables most of the USB modems to work out-of-the-box with the Pi by plug-n-play. 

* [Disable WiFi](#wifi)
* [Activate Aeris SIM](#activate)
* [Connect the USB Modem](#connect)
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

Finally, install the SIM card into the modem after your SIM is successfully activated in the Aeris portal.

<a name="modem"/>

## Connect the USB Modem

<a name="cellular"/>

## Connect to the Aeris Cellular Network
