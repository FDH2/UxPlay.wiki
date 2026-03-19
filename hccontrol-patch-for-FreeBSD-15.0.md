Here is a patch so hccontrol can be used for generic legacy (31 byte) Bluetooth LE advertising on FreeBSD 15.0 (and older).*

* It is needed for uxplay-beacon.py to work on FreeBSD with its HCI module uxplay_beacon_module_HCI.py

Apply the patch with `sudo patch -p 1 < hccontrol_FreeBSD_15_0_patch.txt when you are in the FreeBSD src directory
`/usr/src/usr.sbin/bluetooth/hccontrol/`.  Only the file hcconfig/le.c is patched.


[hccontrol_FreeBSD_15_0_patch.txt](https://github.com/user-attachments/files/26074904/hccontrol_FreeBSD_15_0_patch.txt)


   or `wget https://github.com/user-attachments/files/26074904/hccontrol_FreeBSD_15_0_patch.txt`

* This patch has been submitted in github for inclusion in the FreeBSD source tree (and hopefully will eventually be accepted)

      [ https://github.com/freebsd/freebsd-src/pull/2082 ]