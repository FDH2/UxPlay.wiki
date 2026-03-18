Here is a patch so hccontrol can be used for generic legacy (31 byte) Bluetooth LE advertising on FreeBSD 15.0 (and older).

Apply the patch with `sudo patch -p 1 < *.patch` when you are in the FreeBsd src directory
`/usr/src/usr.sbin/bluetooth/hccontrol/`.  Only the file le.c is patched.

[hcontrol_FreeBSD_15_0_patch.txt](https://github.com/user-attachments/files/26074862/hcontrol_FreeBSD_15_0_patch.txt)
