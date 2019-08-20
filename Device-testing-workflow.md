In this tutorial you will go through the workflow to test a physical device with DAQ, generating test reports that can be stored in a repository supporting revision history.

You will:
1. Set up DAQ in test lab mode,
2. Set up the reporting template,
3. Edit a file to describe the physical device,
4. Select the tests to be run for the device,
5. Execute the tests,
6. Edit the report that has been output to include summary notes,
7. Store the report in a repository supporting revision history.
8. Convert the report from markdown to PDF so that it can be distributed and stored on a different system.

## Prerequisites

The prerequisites for this tutorial are:

1. a good understanding of how to set up and run DAQ
2. having [[set up the DAQ dashboard]] (optional)

## Set up DAQ in test lab mode

To set up DAQ in test lab mode, follow the tutorial [[Using DAQ with an OpenFlow switch]].

## Set up reporting

Reporting output in DAQ makes use of a report template.

An example of the report template is stored in [`qualification/report_template.md`](https://github.com/arupiot/daq/blob/master/qualification/report_template.md)

To use the report template, copy the report template to the `local/site/` folder:

```
cp qualification/report_template.md local/site/
```

## Edit the physical device description  

To set up the physical device description, do a first DAQ dry run to make it generate the device folder.

1. connect device to the DAQ system, plugging it to a switch port 
2. run DAQ in single shot mode: `cmd/run -s`
3. check that `local/site/mac_addr/############` has been created, where `############` is the MAC address of the connected device

After the `local/site/mac_addr/############` has been generate, copy the relevant configuration JSON template files in the `local/site` and `local/site/mac_addr/############` folders.

4. `cp qualification/system_module_config.json local/site/module_config.json`
5. `cp qualification/device_module_config.json local/site/mac_addrs/############/module_config.json` where `############` is the MAC address of the connected device being tested

Now edit the `local/site/mac_addrs/############/module_config.json` file, including in the respective fields relevant information about the device. For instance, substitute all the fields with asterisks (`*`) with relevant information:

```
...
  "device_datasheets_url": "*** Device Datasheets URL ***",
  "device_description": "*** Device Description ***",
  "device_image": "*** Device Image URL ***",
  "device_info": {
    "guid": "*** GUID ***",
    "hostname": "*** Network Hostname ***",
    "make": "*** Make ***",
    "model": "*** Model ***",
    "name": "*** Name ***",
    "serial": "*** Serial ***",
    "type": "*** Type ***",
    "firmware_version": "*** Firmware Version ***"
  },
  "device_manuals_url": "*** Device Manuals URL ***",
  "device_type": "*** Device Type ***",
...
```

Note that the `device_type` field refers to the name of a folder placed inside the `local/site/device_types` directory where the inclusion of a `module_config.json` file with pre-populated device fields automatically fills in the other device information fields. It can therefore act as a shortcut to avoid typing this information for devices with the same make and model.

For instance, instead of editing each device independently, place a `module_config.json` file inside `local/site/device_types/type_of_device`, where `type_of_device` is your arbitrary name for a device type. 
Add a `"device_type": "type_of_device"` line inside your local/site/mac_addrs/############/module_config.json` you can then get this configuration replicated across similar devices.

## Select the tests

TODO 

1. add this line `host_tests=misc/all_tests.conf` to `local/system.conf` to include all tests
2. edit the `local/site/report_template.md`, `local/site/module_config.json` and `local/site/mac_addrs/############/module_config.json` according to your needs (enable/disable tests, edit operator name, device information etc.)


## Tests execution

TODO

`cmd/run -s` or `cmd/run -n` and trigger the test using the web UI.

## Report output

Check inside `inst/reports` to get the device report (for example `inst/reports/report_9a02571e8f00_2019-06-24T115221+0000.md`).

## Report upload to project repository

TODO