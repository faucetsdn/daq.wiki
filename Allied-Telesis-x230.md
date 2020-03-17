In this tutorial we will be using the [Allied Telesis x230-18GP](https://www.alliedtelesis.com/products/switches/x230-18gp) network switch.

<img alt="Allied Telesis x230-18GP" src="https://www.alliedtelesis.com/sites/default/files/products/switches/images/large/x230-18gp_angle_reduced_640px.png" width="80%" height="80%">

This is a 16 x 10/100/1000T PoE+ ports network switch that supports OpenFlow.

These instruction should work on any x230 Allied Telesis switch.

## Connection to the serial console

In order to program the x230 switch, connect the serial or USB serial to RJ45 cable to the switch and to your computer. A USB to serial converter is needed if you have a serial cable and no serial port on your computer.

For reference, the installation guide of the x230 series switches is [linked here](https://www.alliedtelesis.com/sites/default/files/documents/installation-guides/x230_installation_guide_revd.pdf).

The serial connection settings for the communication to the switch are these:

* Baud rate: 9600 bps (The baud rate of the Console Port is adjustable from 1200 to 115200 bps. The default is 9600 bps.)
* Data bits: 8
* Parity: None
* Stop bits: 1
* Flow control: None 

First, let's find the name of the Zodiac FX USB interface:

```
ls /dev/tty*
```

Open a serial console. On Linux or MacOS you can use this command (if the serial interface is `/dev/ttyUSB0`):

```
screen /dev/ttyUSB0 9600
```

The previous command opens a console terminal. Hit the Enter key a couple of times and you'll see the x230 login prompt. Enter username and password. The default username is `manager` and the default password is `friend`.

## Configuration of the Allied Telesis x230 network switch

After login, the switch shows the normal prompt.

```
awplus>
```

Enter the commande `enable` to turn on privileged mode, so that the privileged mode prompt below appears. Note the `#` character at the end.

```
awplus#
```

The `?` command will give you a list of commands you can use to configure the device. 

TO BE CONTINUED ...

Go to the next tutorial > [[Cisco 9300]]