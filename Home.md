Welcome to the tn40xx-driver wiki!

## FAQ:
### Q: where i can get the firmware for Marvell PHY?
A: Tehuti Networks say:
> If you own a TN9210 or TN9710 NIC based on Marvell PHY, you will need to obtain the firmware file in .hdr format prior to compiling this driver from either your NIC manufacturer or from Marvell directly.

That's not particularly helpful or convenient for most people, but it indicates that there is a licensing problem. Unfortunately the files can't be distributed without Marvell's cooperation, but you can probably find an old copy of the driver somewhere that still includes the files.

You can extract the 88X3140-FW-R02-06-03.hdr from the MV88X3120_phy.h or MV88X3140_phy.h file. Look for version 0.3.6.14.1 or earlier of the driver.