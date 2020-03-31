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

The previous command opens a console terminal. Hit the Enter key a couple of times and you'll see the x230 login prompt. Enter username and password. The default username is `manager` and the default password is `friend`.

## Configuration of the Cisco Catalyst 9300 network switch

If this is the first time you are configuring the switch, a few things will be asked:

```
Would you like to enter the initial configuration dialog? [yes/no]: yes

At any point you may enter a question mark '?' for help.
Use ctrl-c to abort configuration dialog at any prompt.
Default settings are in square brackets '[]'.

Basic management setup configures only enough connectivity
for management of the system, extended setup will ask you
to configure each interface on the system.

Would you like to enter basic management setup? [yes/no]: yes

Enter host name [Switch]: daq-switch

Enter enable secret: cisco

Enter enable password: cisco

Enter virtual terminal password: cisco

Configure SNMP Network Management? [no]: no

```

In the example above the name of the switch has been set as **daq-switch** and all the passwords have been set as **cisco**.

The next step is to reboot the switch and enable the OpenFlow features on the switch.

From the console

```
daq-switch>
```

enter the command `enable` to turn on privileged mode, so that the privileged mode prompt below appears. Note the `#` character at the end and that you will have to enter the *enable* password that you have set earlier.

```
daq-switch#
```

Now reboot the switch with the `reload` command.

```
daq-switch#reload
```

Wait until the switch has rebooted and type the following commands to enable the OpenFlow features:

```
daq-switch> enable
Password:
daq-switch#
daq-switch#configure terminal
daq-switch(config)#boot mode ?
openflow  openflow forwarding mode

daq-switch(config)#boot mode openflow
Changes to the boot mode preferences have been stored,
but it cannot take effect until the next reload.
Use "show boot mode" to check the boot mode currently
active.
daq-switch(config)#end

daq-switch#show boot mode
System initialized in normal switching mode
System configured to boot in openflow forwarding mode

Reload required to boot switch in configured boot mode.
```

The switch is now configured to boot in OpenFlow forwarding mode, but it needs to be rebooted to enable this feature:

```
daq-switch#reload
```

Wait for the reboot process to complete and the enter the following commands to configure the management interface communicate with controller. The **management interface** is the one marked in yellow colour behind the switch. 

<img alt="Back of Cisco Catalyst 9300 Series" src="https://user-images.githubusercontent.com/1533891/78036064-ca395b80-7361-11ea-88b1-9cbd3be9e9af.jpg" width="100%" height="100%">

```
daq-switch>enable
Password:
daq-switch#
daq-switch#configure terminal
daq-switch(config)#interface GigabitEthernet0/0
daq-switch(config-if)#vrf forwarding Mgmt-vrf
daq-switch(config-if)#ip address 192.168.0.41 255.255.255.0
daq-switch(config-if)#negotiation auto
daq-switch(config-if)#end
daq-switch#
```
