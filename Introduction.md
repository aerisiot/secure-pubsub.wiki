## What is Raspberry Pi?

The Raspberry Pi is a series of sub $50 single-board computers developed by the Raspberry Pi Foundation to promote the teaching of basic computer science in schools and in developing countries. Despite being originally developed as an education tool, it quickly gained popularity and widely used  for interesting hobbyist projects and prototyping IoT applications. In this project, we will use Raspberry's on-board Wi-Fi chip to collect Wi-Fi information and then publish to PubNub via cellular connectivity.
[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/pi_image.jpg]]

## What is PubNub?
PubNub is a popular realtime stream service. It operates a global Data Stream Network (DSN) and offers its product as infrastructure-as-a-service (IaaS). It uses a Publish/Subscribe model for realtime data streaming. In this project we will use PubNub to facilitate the publication and subscription of Wi-Fi signal strength collected by the Pi.  
[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/pubnub_logo.png]]

## Which IoT Connectivity?
There are many IoT connectivity technologies available. Below is a quick comparison of the most popular ones.

| |Cellular (2G/3G) |	Cellular (LTE)|	Wi-Fi|Bluetooth|ZigBee
|-|-----------------|---------------|------|---------|------
|Coverage|Global/ wide area|Global/ wide area|local|local|local
|Data rate|Med|High|High|Mid|Low
|Security|High|High|Mid|Mid|Mid
|Ecosystem(chipset&device availability)|Good|Good|Very good|Very good|Poor
|IP supported?|Yes|Yes|Yes|Only recently (since BTv4.2)|No
|Power consumption|High|High|Mid|Low|Low
|Hardware cost|Med|High|Low|Low|Low

We use Aeris cellular connectivity in this project to bootstrap PubNub API keys before publishing data to the Cloud. This example demonstrates how to remotely configure a device for cloud communication without the need to write any server-side software.
[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/aeris-neo.jpg]]