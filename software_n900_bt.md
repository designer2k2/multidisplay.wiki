# Setup Bluetooth on the N900

..to use the mUI on Maemo/N900 wireless. :-)

**Bluetooth Module must be set to 115200 baud!**

## pairing

Pair n900 and module in the settings->bluetooth 
## r00t shell

Open an r00t shell on your N900
 1. *hcitool scan*
 1. *vi /etc/bluetooth/rfcomm.conf*
   add 
```
rfcomm0 {
        1. Automatically bind the device at startup
        bind yes;

        1. Bluetooth address of the device
        device 00:12:01:11:08:88;

        1. RFCOMM channel for the connection
        channel 1;

        1. Description of the connection
        comment "multidisplayV2";
}
```
 1. *rfcomm bind 0*
 1. *rfcomm show all* should give an output like **rfcomm0: 00:12:01:11:08:88 channel 1 closed**
