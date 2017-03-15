**DONOT** plugin your cellular modem yet. Install all required packages through the WiFi or the Ethernet connection on your Pi to avoid unnecessary cellular charges.

[NodeJS](# NodeJS)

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