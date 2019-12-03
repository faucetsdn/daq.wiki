# Welcome to the DAQ documentation wiki!

[DAQ (Device Automated Qualification)](https://github.com/faucetsdn/daq) is a framework based on the [Software Defined Networking (SDN)](https://en.wikipedia.org/wiki/Software-defined_networking) approach and it uses the [Faucet SDN controller](https://faucet.nz/) for multi table [OpenFlow](https://www.opennetworking.org/software-defined-standards/specifications/) switches to automate network configuration and Internet of Things (IoT) device testing. 

At the basis of the DAQ framework there is the idea to apply security principles to IP-based devices installed in the built environment throughout their lifecycle: before, during, and after construction.

## Tutorials

### Pre-requisites and software dependencies

To get started with DAQ and to do the tutorials you need to have a computer with at least 2GB of RAM and 10GB of free disk storage.

DAQ has many software dependencies, but it simplifies the installation to the end user by providing scripts that automate the installation of its software dependencies for basic and development mode operation.

The most important dependencies are the [Faucet SDN controller](https://faucet.nz/), [Mininet](http://mininet.org/) and [Open vSwitch](https://www.openvswitch.org/). 
Because Open vSwitch is based on the Linux kernel, **DAQ can only run on Linux distributions**.

DAQ is developed and tested on [Debian GNU/linux 9.4 (Stretch)](https://wiki.debian.org/DebianStretch) and can be used in virtual machines with an operating system installation of Debian Linux or derivative distributions such as Ubuntu linux. However, operation in virtual machines is known to have intermittent problems with configuration of network interfaces and is not recommended.

DAQ can be setup to use virtual ethernet interfaces for initial system testing and for learning purposes. 
For testing hardware devices, one or more ethernet ports/interfaces will be needed. These can be [USB ethernet adapters](https://www.google.co.uk/search?rlz=1C5CHFA_enGB765GB765&biw=1379&bih=798&tbm=shop&ei=Bcf5W8-fM4yMgAbQy67gBQ&q=usb+wired+ethernet+adapter&oq=usb+wired+ethernet+adapter). 
Hardware [OpenFlow compliant switches](https://docs.faucet.nz/en/latest/vendors/index.html) are also supported for enterprise grade installations in production environments.

### List of tutorials
The following list of tutorials will take you through a series of steps to configure and run DAQ.

The tutorials are divided in two sections (qualification and flow testing) and should be done sequentially.

* [[Device security qualification]]
    * [[Getting started with DAQ]]
    * [[Set up the DAQ dashboard]]
    * [[Using DAQ with an OpenFlow switch]]
        * [[Northbound Networks Zodiac FX]]
        * [[Allied Telesis x230]]
        * [[Cisco 9300]]
    * [[Device testing workflow]]
* [[MUD file specification and flow testing]]
    * [[MUD files and ACLs]]
    * [[Device specifications and groups]]
    * [[BACnet communication testing]]

## Reference documentation
For further information, check the reference documentation that is provided in the DAQ [docs folder](https://github.com/faucetsdn/daq/blob/master/docs).

### Introduction
* [DAQ Readme](https://github.com/faucetsdn/daq)
* [Building DAQ](https://github.com/faucetsdn/daq/blob/master/docs/build.md)

### Configuration
* [Configuration options](https://github.com/faucetsdn/daq/blob/master/docs/options.md)
* [Firebase dashboard installation instructions](https://github.com/faucetsdn/daq/blob/master/docs/firebase.md)
* [Network topologies](https://github.com/faucetsdn/daq/blob/master/docs/topologies.md)
* [Test lab setup](https://github.com/faucetsdn/daq/blob/master/docs/test_lab.md)
* [MUD files ACL generator](https://github.com/faucetsdn/daq/blob/master/docs/mudacl.md)
* [Device configuration](https://github.com/faucetsdn/daq/blob/master/docs/device_specs.md)
* [Schema validator setup](https://github.com/faucetsdn/daq/blob/master/docs/validator.md)

### Usage examples

* [DAQ run log](https://github.com/faucetsdn/daq/blob/master/docs/run_log.md)
* [Packet capture of DAQ startup sequence](https://github.com/faucetsdn/daq/blob/master/docs/startup_pcap.md)

### Testing

* [Testing BACnet](https://github.com/faucetsdn/daq/blob/master/docs/testing_bacnet.md)
* [Adding a runtime test](https://github.com/faucetsdn/daq/blob/master/docs/add_test.md)

## Questions?

Join the [daq-users@googlegroups.com](https://groups.google.com/forum/#!forum/daq-users) mailing
list to post a question and participate in the discussions about using DAQ for device testing.

If you would like to report a bug or problem with using DAQ, please [file and issue](https://github.com/faucetsdn/daq/issues), including information about the context of your problem. 

## Further readings

* [DAQ change log](https://github.com/faucetsdn/daq/blob/master/docs/changelog.md)
* [Taming the IoT: Operationalized Testing to Secure Connected Devices](https://www.computer.org/csdl/mags/co/2018/06/mco2018060090-abs.html)
