In this tutorial we will be using a network switch from the [Cisco Catalyst 9300 Series](https://www.cisco.com/c/en/us/products/switches/catalyst-9300-series-switches/index.html).

<img alt="Cisco Catalyst 9300 Series" src="https://www.cisco.com/c/en/us/products/switches/catalyst-9300-series-switches/index/_jcr_content/Grid/category_atl_f46a/layout-category-atl/anchor_info_e36b.img.png/1583817393015.png" width="80%" height="80%">

These are 24 or 48 10/100/1000T UPoE+ ports network switches that supports OpenFlow.

These instruction should work on any Cisco Catalyst 9300 Series network switch.

## Connection to the serial console

In order to program the x230 switch, connect the USB mini or serial to RJ45 cable to the switch and to your computer. A USB to serial converter is needed if you have a serial cable and no serial port on your computer.

The USB mini cable can be connected to the USB console port located in the front of the switch, indicated with the number (2) in the image below.

<img alt="Front of Cisco Catalyst 9300 Series" src="https://user-images.githubusercontent.com/1533891/78036019-ba217c00-7361-11ea-8d13-33419cb8df2e.jpg" width="100%" height="100%">


The serial to RJ45 cable can be connected to the console RJ45 port at the back of the switch, indicated with the blue colour in the area indicated with the number (1) in the image below.

<img alt="Back of Cisco Catalyst 9300 Series" src="https://user-images.githubusercontent.com/1533891/78036064-ca395b80-7361-11ea-88b1-9cbd3be9e9af.jpg" width="100%" height="100%">

For reference, the installation and configuration guides for the Cisco Catalyst 9300 series switches are [linked here](https://www.cisco.com/c/en/us/support/switches/catalyst-9300-series-switches/tsd-products-support-series-home.html).

The serial connection settings for the communication to the switch are these:

* Baud rate: 9600 bps (The baud rate of the Console Port is adjustable from 1200 to 115200 bps. The default is 9600 bps.)
* Data bits: 8
* Parity: None
* Stop bits: 1
* Flow control: None 

First, let's find the name of the USB interface:

```
ls /dev/tty*
```

Open a serial console. On Linux or MacOS you can use this command (if the serial interface is `/dev/ttyACM0`):

```
screen /dev/ttyACM0 9600
```


