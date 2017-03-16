**DONOT** plugin your cellular modem yet. Install all required packages through the WiFi or the Ethernet connection on your Pi to avoid unnecessary cellular charges.

* [NodeJS](#NodeJS)
* [NPM](#NPM)
* [PubNub NodeJS SDK](#PubNub)
* [Data Collector](#Data)
* [Network Utilities](#Network)

<a name="NodeJS"/>

## NodeJS

The official Raspian image has a rather older version of NodeJs:

```sh
$ node --version
v0.10.29
```
We need to upgrade it to a [ES6](http://es6-features.org) [compatible](http://node.green) version of NodejS. But the default Debian repository used by Raspian usually doesn't contain the latest NodeJs binary distributions. Therefore, we first add the official NodeSource repository to the Pi:

```sh
$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
```

Then we install the latest NodeJs binary distribution:

```sh
$ sudo apt install nodejs
```

We can check the version installed:

```sh
$ node --version
v6.10.0
```

<a name="NPM"/>

## NPM

Install the Node Package Manager so we can use it later to download required NodeJS packages to use PubNub:

```sh
$ sudo apt-get install npm
```

Check the NPM version installed:

```sh
$ npm --version
3.10.10
```

<a name="PubNub"/>

## PubNub NodeJS SDK

Create a new directory and install the PubNub SDK under that directory:
```sh
$ mkdir piday
$ cd piday
$ npm install pubnub 
```

<a name="Data"/>

## Data Collector

Download our collector client from Github:

```sh
$ curl https://github.com/aerisiot/secure-pubsub/blob/master/securePubNub.js
```

<a name="Network"/>

## Network Utilities

Finally, install network utilities used by the collector client to manage the cellular modem:

```sh
$ sudo apt-get network-manager usb-modeswitch modemmanager
```

[[>>Setup Cellular Connection | Setup Cellular Connection]]