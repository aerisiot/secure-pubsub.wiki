Welcome to the secure-pubsub wiki!

## What Problem We Are Solving
A common design pattern to make a device communicate securely with a backend server or a Cloud over Internet is to use TLS and secrete credentials, or "keys", on the device. For example, to publish events from an IoT device to the [PubNub](https://www.pubnub.com) cloud, the PubNub client on the device must use HTTPS along with a PubNub-issued key, called [Publish Key](https://www.pubnub.com/docs/tutorials/pubnub-publish-subscribe), to send messages to PubNub. But how will this Publish Key be distributed to a device deployed in the field? The IoT project samples hosted by cloud vendors like PubNub are often littered with hard-coded API keys in the sample code but hard-coding API keys for production design is an open invitation for security breaches. If a key is not hard-coded, how will a device client get this key? It can't just be put on the open Internet because then everybody else will know about it. So how will the client get the key securely? One way to do it is to install the key during the device manufacturing process but that process is not only inflexible but difficult to scale to large volume production.

## How We Are Solving It

In this project, we will demonstrate how to deliver API keys and other device configuration information **over the air** through Aeris Secure SMS. As one of the largest IoT operators in the world, Aeris provides a Secure SMS infrastructure that can be utilized to bootstrap secrete credentials like API keys, WiFi passwords and etc from the Aeris Network. We kept this project simple to demonstrate the concept using a Raspberry Pi. No server-side coding is required. 

At the end of this tutorial, you will learn:

1. How to setup a cellular modem on a Raspberry Pi
2. How to connect the modem to the Aeris Network
3. How to use [AerPort](https://aerport.aeris.com) to send secure SMS
4. How to read the SMS on the Pi.
5. How to use the API keys from the secure SMS to send PubNub CPU temperature and WiFi signal strength collected from the Pi.

The last two are captured in our NodeJS client [securePubNub.js](https://github.com/aerisiot/secure-pubsub). This client can be easily adapted to use other clouds other than PubNub.

## What We Need For This Project

Main components:
* Raspberry Pi 3 model B
* ZTE MF 691 modem
* Aeris NEO 2G/3G SIM card
* PubNub account.

[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/pi_setup.png]]

[[>>Introduction | Introduction]]