Go to Aeris [AerPort](https://aerport.aeris.com). Find the SIM card using its ICCID in the portal, then use the "Send SMS" menu to send a SMS to the Pi. 

[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/send_sms.png]]

The SMS text should be in the following format:

```sh
<device id>,<PubNub Publish Key>,<PubNub Subscribe Key>
```

This SMS text will be stored in the cellular modem connected to the Pi and later be retrieved by our data connector for publishing sensor data to PubNub.

For a production system, the SMS can be sent using the [AerFrame API](http://neo.aeris.com/support/accessing-the-aeris-network/send-receive-sms-api/).

[[>>Streaming Sensor Data to PubNub | Streaming Sensor Data to PubNub]]