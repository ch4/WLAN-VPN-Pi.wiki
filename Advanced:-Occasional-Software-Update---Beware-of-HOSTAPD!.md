The ensure security, it is recommended to keep the device up to date by regularly performing software updates as follows:

Update the kernel:

```
sudo rpi-update
```

Update the software packages:

```
sudo apt-get update && sudo apt-get upgrade.
```

**Note: The text below only applies to versions before v1.4. Beginning with v1.4 the HOSTAPD package is blocked from updating thus preventing accidental update of the hostapd binary which would remove the special hostapd binary for the Wifi USB stick.**

IMPORTANT: If the software update wants to replace HOSTAPD, the Wi-Fi Access Point functionality will be broken as soon as the package is updated and the service restarted. In this case let the update process finish even if the rest of the process can't be monitored (due to the ssh over Wi-Fi link being interrupted). Afterward, insert the SD card into a PC and do the following:

1. Go to the mount point of the SD card volume that contains the root partition of the Raspi installation
2. Go to /ROOT-PARTITION-OF-RASPBERRY/usr/sbin
3. Replace ```hostapd``` with ```hostapd.edimax``` (which is still present from the initial installation)
4. Unmount the boot partition and the root partition of the Raspi SD card and boot the VPN gateway again. Now the Wi-Fi Access point will come up again.