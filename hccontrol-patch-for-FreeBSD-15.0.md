Here is a patch so hccontrol can be used for generic legacy (31 byte) Bluetooth LE advertising on FreeBSD 15.0 (and older).

* It is needed for uxplay-beacon.py to work on FreeBSD with its HCI module uxplay_beacon_module_HCI.py

Apply the patch with `sudo patch -p 1 < hccontrol_FreeBSD_15_0_patch.txt when you are in the FreeBSD src directory
`/usr/src/usr.sbin/bluetooth/hccontrol/`.  Only the file hcconfig/le.c is patched.

[hccontrol_FreeBSD_15_0_patch.txt](https://github.com/user-attachments/files/26654587/hccontrol_FreeBSD_15_0_patch.txt)

   or `wget https://github.com/user-attachments/files/26654587/hccontrol_FreeBSD_15_0_patch.txt`

* This [patch](https://github.com/freebsd/freebsd-src/pull/2082) has been accepted (2026-04-11)  into the FreeBSD source tree (you may need to apply it if it is not included in the FreeBSD Release you are using)


     