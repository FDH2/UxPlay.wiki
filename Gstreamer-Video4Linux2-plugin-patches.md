## 2022-03-15 patches updated: `v4l2_1_xx_x_diff.txt` replaced by ``v4l2_1_xx_x.diff2.txt`` 

# GStreamer Video4Linux2 issues are  now solved by backports from GStreamer-1.21.0.1

Recipes for patching The GStreamer Video4Linux2 plugin from gstreamer1.0-plugins-good are given here for (1) GStreamer-1.18.4 as used on Debian Bullseye-based systems such as Rapberry Pi OS (2) GStreamer-1.18.5 systems such as Ubuntu 21.20, and (3) GStreamer-1.20.0 systems such as Manjaro-Arm-RPi4. (These are for use until your distribution provides these updates.)

Before you begin, install the GStreamer packages libgstreamer1.0-dev, libgstreamer-plugins-base1.0-dev,
which are needed in the build process. (If you have already built UxPlay, these will be already be installed.) Also install gstreamer1.0-plugins-good.

**Note: the patched version of libgstvideo4linux2.so that you will install here will get overwritten by reinstallation or installation of updates of the gstreamer1.0-plugins-good package.**

## GStreamer-1.18.4 (Debian-Bullseye-based: Raspbery Pi OS, Ubuntu, etc.).

Download the patch: [v4l2_1_18_4_diff2.txt](https://github.com/FDH2/UxPlay/files/8295290/v4l2_1_18_4_diff2.txt)

The first step is to download the gstreamer1.0-plugins-good source package: edit /etc/apt/sources.list to uncomment the deb-src entries 
and run sudo apt-get update. Then (in a directory where you will rebuild the package):

```
sudo apt-get install devscripts
sudo apt-get build-dep gstreamer1.0-plugins-good
apt-get source gstreamer1.0-plugins-good
cd gst-plugins-good1.0-1.18.4
debuild
```
This rebuilds the unpatched package. When all has finished:
```
patch -p1 < (path to the patch)/v4l2_1_18_4_diff2.txt
cd obj-aarch64-linux-gnu          
ninja
cd sys/v4l2
strip libgstvideo4linux2.so
```
(_This is on the 64-bit  on the 32-bit variant, the build directory is  (?? `obj_arm-linux-gnueabihf` .)
The GStreamer plugins are found in (location)/gstreamer-1.0/ where (location) is /usr/lib/aarch64-linux-gnu on 64-bit Raspberry Pi OS, 
and /usr/lib/arm-linux-gnueabihf on the 32 bit version.  Then for the 64-bit OS

```
sudo cp libgstvideo4linux2.so /usr/lib/aarch64-linux-gnu/gstreamer-1.0/
```
and for the 32-bit OS
```
sudo cp libgstvideo4linux2.so /usr/lib/arm-linux-gnueabihf/gstreamer-1.0/

For a non-Debian-based system with gstreamer1.0-1.8.4 
   0. (install package) meson flex bisonpkgconf cmake git gcc make
 
   1. git clone https://gitlab.freedesktop.org/gstreamer/gst-build.git
   2. cd gst-build
   3. git checkout 1.18.4
   4. meson build
   5. patch -p1 < (path to the patch)/v4l2_1_18_4_diff2.txt
   6. cd build
   7. ninja
   8. cd sys/v4l2
   9. strip libgstvideo4linux.so




 0. sudo apt-get install meson ninja flex bison pkgconf cmake git gcc make
 1. git clone https://github.com/6by9/gst-plugins-good   
 2. cd gst-plugins-good
 3. git checkout 1_18_res_change
 4. meson build
 5. patch -p1 < (path to the patch)/v4l2_6by9_diff.txt
 6. cd build
 7. ninja
 8. cd sys/v4l2
 9. strip libgstvideo4linux.so

Hopefully "ls -l *.so" will now report something like -rwxr-xr-x 1 pi pi 329224 Mar 10 17:59 libgstvideo4linux2.so.
The GStreamer plugins are found in (location)/gstreamer-1.0/ where (location) is /usr/lib/aarch64-linux-gnu on 64-bit Raspberry Pi OS, 
and /usr/lib/arm-linux-gnueabihf on the 32 bit version.  Then for the 64-bit OS

```
sudo cp libgstvideo4linux2.so /usr/lib/aarch64-linux-gnu/gstreamer-1.0/
```
and for the 32-bit OS
```
sudo cp libgstvideo4linux2.so /usr/lib/arm-linux-gnueabihf/gstreamer-1.0/
```

(It is possible you may need to reboot before the patch works.) Remember to start avahi-daemon before testing, and if the PI is running a firewall, open up the network ports you will use 
with UxPlay's -p option.

*  If you are using the "Lite" version of Raspberry Pi OS without X11, use uxplay -rpi -vs kmssink. In the test on a clean install of "Lite", sound through hdmi   was got to work by installing pulseaudio

*  Some further (unknown) configuration is needed: without it,  sound (through hdmi)  in RPi OS only seems to work for the special "pi" user.

## GStreamer-1.18.5 (e.g. Ubuntu 20.10 aarch64)

Download the patch [v4l2_1_18_5_diff2.txt](https://github.com/FDH2/UxPlay/files/8260134/v4l2_1_18_5_diff2.txt)

### (a) patch the Ubuntu souce (even though the Ubuntu source is itself patched, the above patch applies cleanly)

First download the Ubuntu 20.10 gstreamer1.0-plugins-good source package: edit /etc/apt/sources.list to uncomment the deb-src entries 
and run sudo apt-get update. Then (in a directory where you will rebuild the package):

```
sudo apt-get install devscripts
sudo apt-get build-dep gstreamer1.0-plugins-good
apt-get source gstreamer1.0-plugins-good
cd gst-plugins-good1.0-1.18.5
debuild
```
This rebuilds the unpatched package. When all has finished:

```
patch -p1 < (path to the patch)/v4l2_1_18_5_diff2.txt`
cd obj-aarch64-linux-gnu          
ninja
cd sys/v4l2
strip libgstvideo4linux2.so
```
(_This is on 64-bit Ubuntu; on the 32-bit variant, the build directory is probably (?)_ `obj_arm-linux-gnueabihf` .)
Install as for 1.18.4 above. Note that on Ubuntu 20.10, the Wayland display manager is used by default: use the UxPlay options 
`uxplay -rpi -vs waylandsink`.

### (b) To build from the pure GStreamer-1.18.5 source, make sure that git, cmake, pkg-config, patch, gcc, make, etc. are installed.

   0. (install package) meson flex bison
   1. git clone https://gitlab.freedesktop.org/gstreamer/gst-build.git
   2. cd gst-build
   3. git checkout 1.18.5
   4. meson build
   5. patch -p1 < (path to the patch)/v4l2_1_18_5_diff2.txt
   6. cd build
   7. ninja
   8. cd sys/v4l2
   9. strip libgstvideo4linux.so

## GStreamer-1.20.0 (e.g., Manjaro-Arm 64bit Linux for RPi 4)

* **Note: this patch can also be applied to GStreamer-1.20.1**

Download the patch [v4l2_1_20_0_diff2.txt](https://github.com/FDH2/UxPlay/files/8259865/v4l2_1_20_0_diff2.txt)

(install package) = pacman -S

0.    (install package) meson ninja flex bison pkgconf cmake git
1.    git clone https://gitlab.freedesktop.org/gstreamer/gstreamer.git
2.    cd gstreamer
3.    git checkout 1.20.0         _(or 1.20.1, if that is your distribution's current release)_
4.    meson build
5.    patch -p1 < (path to the patch)/v4l2_1_20_0_diff2.txt
6.    cd build
7.    ninja
8.    cd subprojects/gst-plugins-good/sys/v4l2
9.    strip libgstvideo4linux.so

Install as for Raspberry Pi OS (above). On Manjaro, (location) = /usr/lib/.


