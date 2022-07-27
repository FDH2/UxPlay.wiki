### 2022-07-29 patches updated: ``v4l2_1_xx_x.diff3.txt``  **now supplies a GStreamer patch where v4l2 recognizes Apple's color settings without the "bt709" workaround.**  (from GStreamer development branch)

* **do NOT use UxPlay option -bt709 (or convenience options -rpi, -rpiwl -rpifb which include it) with these new patches.**


[v4l2_1_18_4_diff3.txt](https://github.com/FDH2/UxPlay/files/9196641/v4l2_1_18_4_diff3.txt)  for Raspberry Pi OS Bullseye

`wget https://github.com/FDH2/UxPlay/files/9196641/v4l2_1_18_4_diff3.txt`

[v4l2_1_18_5_diff3.txt](https://github.com/FDH2/UxPlay/files/9196643/v4l2_1_18_5_diff3.txt)  for Ubuntu 21.10

`wget https://github.com/FDH2/UxPlay/files/9196643/v4l2_1_18_5_diff3.txt`

[v4l2_1_18_6_diff3.txt](https://github.com/FDH2/UxPlay/files/9196647/v4l2_1_18_6_diff3.txt)

`wget https://github.com/FDH2/UxPlay/files/9196647/v4l2_1_18_6_diff3.txt`

[v4l2_1_20_0_diff3.txt](https://github.com/FDH2/UxPlay/files/9196648/v4l2_1_20_0_diff3.txt)

`wget https://github.com/FDH2/UxPlay/files/9196648/v4l2_1_20_0_diff3.txt`

[v4l2_1_20_1_diff3.txt](https://github.com/FDH2/UxPlay/files/9196657/v4l2_1_20_1_diff3.txt)  for Ubuntu 22.04

`wget https://github.com/FDH2/UxPlay/files/9196657/v4l2_1_20_1_diff3.txt`

[v4l2_1_20_2_diff3.txt](https://github.com/FDH2/UxPlay/files/9196660/v4l2_1_20_2_diff3.txt)

`wget https://github.com/FDH2/UxPlay/files/9196660/v4l2_1_20_2_diff3.txt`

[v4l2_1_20_3_diff3.txt](https://github.com/FDH2/UxPlay/files/9196663/v4l2_1_20_3_diff3.txt)  for latest Manjaro RPi4 (2022-07-05)

`wget https://github.com/FDH2/UxPlay/files/9196663/v4l2_1_20_3_diff3.txt`



### older 2022-03-15 patches`v4l2_1_xx_x_diff.txt` which still need the ``-bt709`` workaround (or -rpi -riwl -rpifb)

[v4l2_1_18_4_diff2.txt](https://github.com/FDH2/UxPlay/files/8295290/v4l2_1_18_4_diff2.txt)

[v4l2_1_18_5_diff2.txt](https://github.com/FDH2/UxPlay/files/8301914/v4l2_1_18_5_diff2.txt)

[v4l2_1_20_0_diff2.txt](https://github.com/FDH2/UxPlay/files/8310588/v4l2_1_20_0_diff2.txt)

[v4l2_1_20_1_diff2.txt](https://github.com/FDH2/UxPlay/files/8633235/v4l2_1_20_1_diff2.txt)

[v4l2_1_20_2_diff2.txt](https://github.com/FDH2/UxPlay/files/8633240/v4l2_1_20_2_diff2.txt)

[v4l2_1_20_3_diff2.txt](https://github.com/FDH2/UxPlay/files/9175144/v4l2_1_20_3_diff2.txt)



#  Patching instructions for GStreamer 1.18.4 and later (backport from GStreamer development, will not be needed for GStreamer-1.22)

* An alternative to patching is to **completely replace your GStreamer with the latest development version built 
from source**: see [here](https://github.com/FDH2/UxPlay/wiki/Building-latest-GStreamer-from-source-on-distributions-with-older-GStreamer-(e.g.-Raspberry-Pi-OS).).


After patching the GStreamer Video4Linux2 plugin, following these instructions, and using UxPlay-1.51 or later, `uxplay -rpifb` will work on  systems with framebuffer video (Raspberry Pi OS "Lite"); `uxplay -rpiwl` will work on Ubuntu systems with Wayland video.    On systems with X11 video, just `uxplay` or ``uxplay -rpi`` should work (you can also select different videosinks with the ```-vs``` option).  

* **Recipes for patching The GStreamer Video4Linux2 plugin from gstreamer1.0-plugins-good are given here for (1) GStreamer-1.18.4 as used on Debian Bullseye-based systems such as Rapberry Pi OS (2) GStreamer-1.18.5 systems such as Ubuntu 21.20, and (3) GStreamer-1.20.1 systems such as Ubuntu-22.04 as well as (4) the Arch-based GStreamer-1.20.2 system Manjaro-Arm-RPi4-22.04. (These are for use until your distribution provides these updates.)**

* **Note: the patched version of libgstvideo4linux2.so that you will install here will get overwritten by re-installation or installation of updates of the gstreamer1.0-plugins-good package.**


Before starting, verify that you have a complete Video4linux2 plugin in the installed gstreamer1.0-plugins-good package from your distribution , using `gst-inspect-1.0 video4linux2`   (In Debian-based systems, this requires that gstreamer1.0-tools is installed):

```
pi@raspberrypi:~ $ gst-inspect-1.0 video4linux2
Plugin Details:
  Name                     video4linux2
  Description              elements for Video 4 Linux
  Filename                 /usr/lib/aarch64-linux-gnu/gstreamer-1.0/libgstvideo4linux2.so
  Version                  1.18.4
  License                  LGPL
  Source module            gst-plugins-good
  Source release date      2021-03-15
  Binary package           GStreamer Good Plug-ins source release
  Origin URL               Unknown package origin

  v4l2src: Video (video4linux2) Source
  v4l2sink: Video (video4linux2) Sink
  v4l2radio: Radio (video4linux2) Tuner
  v4l2deviceprovider: Video (video4linux2) Device Provider
  v4l2jpegdec: V4L2 JPEG Decoder
  v4l2h264dec: V4L2 H264 Decoder
  v4l2h264enc: V4L2 H.264 Encoder
  v4l2convert: V4L2 Video Converter
  v4l2video18convert: V4L2 Video Converter
  v4l2jpegenc: V4L2 JPEG Encoder

  10 features:
  +-- 9 elements
  +-- 1 device providers
```
UxPlay will need the v4l2h264dec and v4l2convert plugins, and v4l2h264dec needs to have fixes from gstreamer-1.21 development series backported to it.   If none of the decoders, encoders and converters are shown, your system may be missing a required kernel module such as **bcm2835_codec.ko**.   (This was the case found on a "pure Debian" image for the RPi, presumably because the BCM2835 GPU drivers are "non-free", so Debian avoids them as much as possible.).

* **Without the bcm2835_codec kernel module, hardware decoding of h264 video will not be available on the RPi.   Correct this before proceeding.**



## Debian-based systems (Raspberry Pi OS, Ubuntu): patch the deb package source.

Before you begin, install the GStreamer packages libgstreamer1.0-dev, libgstreamer-plugins-base1.0-dev,
which are needed in the build process. (If you have already built UxPlay, these will be already be installed.) Also install gstreamer1.0-plugins-good.



### GStreamer-1.18.4 (Debian-Bullseye-based Raspberry Pi OS.).

Download the patch: [v4l2_1_18_4_diff3.txt](https://github.com/FDH2/UxPlay/files/9196641/v4l2_1_18_4_diff3.txt); if you are doing this from the command line, use
 ```
wget https://github.com/FDH2/UxPlay/files/9196641/v4l2_1_18_4_diff3.txt
```

The first step is to download the gstreamer1.0-plugins-good source package: edit /etc/apt/sources.list to uncomment the deb-src entries (or duplicate your deb entries and change "deb" to "deb-src")
**and then  run** `sudo apt-get update`. Then do
```
sudo apt-get install devscripts
sudo apt-get build-dep gstreamer1.0-plugins-good
```
Next (in a directory where you will rebuild the package, and  without using "sudo"),
do
```
apt-get source gstreamer1.0-plugins-good
cd gst-plugins-good1.0-1.18.4
debuild
```
This rebuilds the unpatched package.  When all has finished, don't worry about a message that "running debsign failed",
and do:
```
patch -p1 < (path to the patch)/v4l2_1_18_4_diff2.txt
cd obj-aarch64-linux-gnu          
ninja
cd sys/v4l2
strip libgstvideo4linux2.so
```
This is on the 64-bit OS; on the 32-bit variant, the build directory is `obj-arm-linux-gnueabihf` .
The GStreamer plugins are found in (location)/gstreamer-1.0/ where (location) is /usr/lib/aarch64-linux-gnu on 64-bit Raspberry Pi OS, 
and /usr/lib/arm-linux-gnueabihf on the 32 bit version.  Then for the 64-bit OS

```
sudo cp libgstvideo4linux2.so /usr/lib/aarch64-linux-gnu/gstreamer-1.0/
```
and for the 32-bit OS
```
sudo cp libgstvideo4linux2.so /usr/lib/arm-linux-gnueabihf/gstreamer-1.0/
```
(It is possible you may need to reboot before the patch works.) Unless it is already running, you need to start avahi-daemon 
(`sudo systemctl start avahi-daemon`) before testing, and if the Pi is running a firewall, open up the network ports you will use 
with UxPlay's -p option.

*  If you are using the "Lite" version of Raspberry Pi OS without X11, use uxplay -vs kmssink . In "Desktop" versions just use uxplay  (or uxplay -vs waylandsink if Wayland graphics are being used) (This assumes UxPlay-1.55 or later).   The extra option -v4l2 may also be helful.

In the test on a clean install of "Lite", sound through hdmi was got to work by installing pulseaudio (use raspi-config to select the sound output device).

### GStreamer-1.18.5 (for Ubuntu 21.10)

patch is: [v4l2_1_18_5_diff2.txt](https://github.com/FDH2/UxPlay/files/8301914/v4l2_1_18_5_diff2.txt). 
```
wget https://github.com/FDH2/UxPlay/files/8301914/v4l2_1_18_5_diff2.txt
```
Build is same as above, except replace 1.18.4 with 1.18.5, 1_18_4 with 1_18_5 .

Ubuntu 21.10 uses the 5.13 kernel; the "Desktop" version uses Wayland and works well.   Use uxplay -rpiwl on the Desktop version (add -fs for fullscreen mode).   Use "settings" to set the sound output device.

### GStreamer-1.20.1 (for Ubuntu 22.04)

patch is: [v4l2_1_20_1_diff2.txt](https://github.com/FDH2/UxPlay/files/8633235/v4l2_1_20_1_diff2.txt).
```
wget https://github.com/FDH2/UxPlay/files/8633235/v4l2_1_20_1_diff2.txt
```
Build is same as above, except replace 1.18.4 with 1.20.1, 1_18_4 with 1_20_1. 

Ubuntu 22.04 uses the 5.15 kernel; the "Desktop" version uses Wayland and works well.  Use uxplay -rpiwl on the Desktop version (add -fs for fullscreen mode). Use "settings" to set the sound output device.

## Non-Debian systems (e.g., Manjaro-Arm 64bit Linux for RPi 4, with GStreamer-1.20.2): patch the official GStreamer source. 

First make sure build tools such as git, gcc, cmake, patch and  pkg-config  are installed
(packages for pkg-config can also have names  like "pkgconfig" or "pkgconf").

The GStreamer source will be taken from the Official GStreamer site.

### Patching GStreamer-1.20.x:

 * To patch GStreamer-1.20.0: Download the patch [v4l2_1_20_0_diff2.txt](https://github.com/FDH2/UxPlay/files/8310588/v4l2_1_20_0_diff2.txt).
```
wget https://github.com/FDH2/UxPlay/files/8310588/v4l2_1_20_0_diff2.txt
```

* To patch GStreamer-1.20.1: Download the patch [v4l2_1_20_1_diff2.txt](https://github.com/FDH2/UxPlay/files/8633235/v4l2_1_20_1_diff2.txt)
```
wget https://github.com/FDH2/UxPlay/files/8633235/v4l2_1_20_1_diff2.txt
```

 * To patch GStreamer-1.20.2: Download the patch [v4l2_1_20_2_diff2.txt](https://github.com/FDH2/UxPlay/files/8633240/v4l2_1_20_2_diff2.txt)
```
wget https://github.com/FDH2/UxPlay/files/8633240/v4l2_1_20_2_diff2.txt
```

 * To patch GStreamer-1.20.3: Download the patch [v4l2_1_20_3_diff2.txt](https://github.com/FDH2/UxPlay/files/9175144/v4l2_1_20_3_diff2.txt)

```
wget https://github.com/FDH2/UxPlay/files/9175144/v4l2_1_20_3_diff2.txt
```

On Manjaro (currently using GStreamer-1.20.3), _(install package)_ = pacman -S

0.    _(install package)_ meson flex bison 
1.    git clone https://gitlab.freedesktop.org/gstreamer/gstreamer.git
2.    cd gstreamer
3.    git checkout 1.20.3    
4.    cd subprojects/gst-plugins-good
5.    patch -p1 < _(path to the patch)_/v4l2_1_20_3_diff2.txt
6.    meson build
7.    cd build
8.    ninja
9.    cd sys/v4l2
10.    strip libgstvideo4linux.so

Install libgstvideo4linux.so as for Raspberry Pi OS (above). On Manjaro, (location) = /usr/lib/.

* **make sure that step 6 `meson build` succeeded before continuing to step 7 (it will fail if bison or flex are not installed)**

### To patch GStreamer < 1.20.0 , e.g. 1.18.4,  using gitlab.freedesktop.org source:

 * (note: the patch v4l2_1_18_5_diff2.txt can also be applied to GStreamer-1.18.6.)

0.    _(install package)_ meson flex bison
1.    git clone https://gitlab.freedesktop.org/gstreamer/gst-build.git
2.    cd gst-build
3.    git checkout 1.18.4   
4.    meson build
5.    cd subprojects/gst-plugins-good
6.    patch -p1 < _(path to patch)_/v4l2_1_18_4_diff2.txt
7.    meson build
8.    cd build
9.    ninja
10.    cd sys/v4l2
11.    strip libgstv4l2videodec.so

install libgstvideo4linux.so as for Raspberry Pi OS (above).

* **make sure that step 4 `meson build` succeeded before continuing to step 5 (it will fail if bison or flex are not installed)**