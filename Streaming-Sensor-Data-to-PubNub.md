In a Pi terminal window, go to the directory under which you downloaded "securePubNub.js" file. Then, run the command like the following:

```sh
$ node securePubNub.js
publishing: [object Object]
Listening to channel events.
publish success:  { error: false,
  operation: 'PNPublishOperation',
  statusCode: 200 } { timetoken: '14895339257055227' }
publish success:  { error: false,
  operation: 'PNPublishOperation',
  statusCode: 200 } { timetoken: '14895339258473040' }
^C

```

You can see the data sent from the Pi in PubNub's debug console. Go to the [debug console](https://www.pubnub.com/console), enter PiCpu in the channel name field. Alternatively, you can enter PiFi in the channel name field. 

Next, enter the publish and subscribe key generated at the step above.

Finally, go back to your Pi and run the securePubNub.js on your terminal. Then you should see the message from the PiCpu or PiWi in the messages section:

[[https://github.com/aerisiot/secure-pubsub/blob/master/docs/images/pubnub_monitor_channel.png]]