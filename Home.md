Welcome to the secure-pubsub wiki!

## What Problem Are We Solving?

To make a device communicate securely with a cloud service, it is common to use secrete credentials such as passwords or API keys in a device client. But because IoT devices typically don't require human interaction to operate, IoT developers face the challenge of how to distribute those secretes to a device. Sometimes, a manufacturing process is employed to send the secretes to a device by a cable or by a secure communication channel inside a factory. This process is inflexible and difficult to scale. Another way to deliver a secrete to a device is over the air (OTA) through a secure cellular network. This OTA method has the advantage of significantly reducing the cost of secure key distribution by allowing an IoT developer to apply the same light-weight distribution method to development, manufacturing and deployment.

## How Are We Solving It?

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