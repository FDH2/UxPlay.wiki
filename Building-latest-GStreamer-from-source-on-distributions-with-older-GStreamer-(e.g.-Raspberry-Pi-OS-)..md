If you want to build a newer GStreamer (such as the development branch or 1.22.0, on Raspberry Pi OS (Bullseye)), 
there are a number of workarounds needed to use a GStreamer newer than the one provided by your distribution.

* **You should also do this if you wish to run UxPlay with GPU support on RPi OS "Legacy" (Buster), which supplies GStreamer-1.14.4  (too old to be patched for v4l2 support.).  In this case the recommended and tested upgrade is to GStreamer-1.18.6, the final release in the 1.18.x series.**

The "Lite" versions of Raspberry Pi OS (both Bullseye and Buster (Legacy)) don't have GStreamer installed by default: if you have installed it, remove it with "`apt remove gstreamer1.0`".

If you start from a desktop system with GStreamer provided by your distribution fully installed, many things dependent on GStreamer may be installed, and it may be too difficult to remove and replace it.   Because of the way GStreamer uses a cache, two different installations of GStreamer cannot both be active on the same system.

### First get the lastest meson and ninja (and maybe update cmake)

These provide the build system used by GStreamer.

#### On Raspberry Pi OS:

The Raspberry Pi OS Bullseye version of meson is too old to build GStreamer-1.22: if it is installed, uninstall it: `sudo apt remove meson`

Install a new build system for gstreamer (meson + ninja)
```
sudo apt install bison flex cmake git pkg-config libssl-dev python3-pip
```

Now install meson:

```
sudo pip3 install meson
```


Also install the latest ninja:

```
git clone https://github.com/ninja-build/ninja
cd ninja
cmake .
make
sudo make install 
cd ..
```

### Cmake issues:

GStreamer uses meson to setup its own build, but when meson builds some of Gstreamer's external dependencies it may use cmake;
meson currently issues a warning that cmake < 3.17 is "deprecated" and will eventually no longer be supported. Raspberry Pi OS (Legacy, Buster) only provides cmake-3.16, which is fine for building the GStreamer-1.18.6 recommended for it, but if a later meson release refuses to build GStreamer using cmake-3.16 you can easily upgrade to a later cmake version.   

* To upgrade cmake, download the newer cmake source from  https://github.com/kitware/CMake/releases/ .  Choose a release, and download the "tar.gz" source code. Untar it, cd to the unpacked directory, then "`cmake . ; make ; sudo make install "`.  Then uninstall the old cmake ("``sudo apt remove cmake``"). (If an old cmake is not installed, instead run "`./boostrap ; make ; sudo make install`", which takes longer.)  Check that the new cmake (now installed in /usr/local/bin, rather than /usr/bin) is seen, with `cmake --version`.



### Next download GStreamer :

To build 1.20 or later (latest stable release is currently 1.22.3)
```
git clone https://gitlab.freedesktop.org/gstreamer/gstreamer
cd gstreamer
git checkout 1.22.3
```
To rebuild a 1.18.x or older version (for example, for Raspberry Pi OS Legacy (Buster) recommended version is 1.18.6), this becomes
```
git clone https://gitlab.freedesktop.org/gstreamer/gst-build
cd gst-build
git checkout 1.18.6
```

You may wish to now install some optional dependencies: this is an incomplete list,
and not all may be useful for you.  In principle, GStreamer is complete in that it will attempt
to download and build for itself any dependencies that your system does not provide, but it is better to
use the versions your system provides,  if available (this reduces the chance of build failures when building the external dependencies). If a dependency cannot be satisfied, the corresponding plugin is not built.

```
sudo apt install libglib2.0-dev libjson-glib-dev libffi-dev libmicrodns-dev libdrm-dev libsoup2.4-dev libxml2-dev 

sudo apt install libdw-dev libunwind-dev libgmp-dev libgsl-dev libbz2-dev libgcrypt-dev libmount-dev

sudo apt install libmicrodns-dev libmount-dev  liba52-dev              (for Debian 10 : R Pi OS Legacy (Buster) only)

```
Install support for various audio/video codecs (list is probably incomplete)
```

sudo apt install libx264-dev libx265-dev libopus-dev libtheora-dev libvorbis-dev libogg-dev libasound-dev libpulse-dev 

sudo apt install libdv4-dev libmpeg2-4-dev libsndio-dev liba52-dev libflac-dev libvpx-dev libgsm1-dev



``` 
This list is sufficient for running UxPlay with GPU support on Debian-10-based Raspberry Pi OS Lite Legacy (Buster) with pulseaudio installed for sound.

For GStreamer-1.22.3 on  Debian-11-based Raspberry Pi OS Lite (Bullseye), in addition add at least these:

```
sudo apt install lib harfbuzz-dev libfribidi-dev libfontconfig-dev     (for Debian 11 : R Pi OS (Bullseye))
sudo apt install lame libmp3lame-dev libfdk-aac-dev                    (for Debian 11 : R Pi OS (Bullseye))
```


### Building GStreamer

To complete the installation, which by default is in /usr/local:

```
meson setup build
```
To save the output from "meson setup", replace the above with "`meson setup build > meson.out`", and examine meson.out for other missing  dependencies you might wish to add, such as those needed for openGL support, if you want to add support for video on X11 rather than just framebuffer video.

If you need to apply the v4l2 patch (for GStreamer older than 1.22.0, but not older than 1.18.4), get it for the version of GStreamer that you are building
from https://github.com/FDH2/UxPlay/wiki/Gstreamer-Video4Linux2-plugin-patches .  For 1.18.6, get it with `wget https://github.com/FDH2/UxPlay/files/9196647/v4l2_1_18_6_diff3.txt`

```
cd subprojects/gst-plugins-good
patch -p1 < (path to patch)/v4l2_1_18_6_diff3.txt
cd ../..
```

Finally, build and install GStreamer:
```
cd build
ninja
sudo ninja install
```
* Since the installation is in /usr/local/lib, on Debian-based systems, you may need to use sudo to add a line "/usr/local/lib",
to /etc/ld.so.conf, if that has not yet been done.   Then  make the new GStreamer libraries installed in /usr/local/lib available with
```
sudo ldconfig
```  

* If GStreamer was previously installed, it is also recommended  to clear its cache in the users' home directories: "rm -rf ~/.cache/gstreamer-1.0/".



###  **Troubleshooting:**
If the build fails on Raspberry Pi OS (Bullseye) with error messages mentioning "DISPMANX" (should not occur for GStreamer later than 1.20.4), see below:

### the "**DISPMANX autoconfiguration problem**" in Raspberry Pi OS (Bluetooth) and GStreamer-1.20.4 and earlier.

 On Raspberry Pi OS with GStreamer-1.20.4 or older, with X11 support, you will need to choose which gl-windowing system to use in gst-plugins-base: the option `gl_winsys` take values that are
_'A comma separated list of opengl windows systems to enable building against'_.
Supported values are chosen from the list 

`x11, wayland, win32, winrt, cocoa, dispmanx, egl, viv-fb, gbm, android`.

The alternative choice is the default value `auto`, which causes a search of your system  for appropriate values.

Unfortunately, the default choice "auto" will incorrectly attempt to include "dispmanx" on a Raspberry Pi OS system.   This is a deprecated 32-bit windowing system that should no longer be present on the Pi, but enough pieces of it to be detected, but not to build, are left behind in Raspberry Pi OS: this will prevent GStreamer from building.    Choices `x11, wayland, egl, gbm` are possible on Raspberry Pi.   The appropriate libraries must be available for the choices you explicitly  make.


A choice that works on Raspberry Pi OS (Lite) without X11, is egl,wayland:
```
sudo apt-get install bison flex
cd gstreamer
meson build -Dgst-plugins-base:gl_winsys=egl,wayland

```
Other choices for gl_winsys on Raspberry Pi might be x11 or gbm ("Generic Buffer Management:
GBM is intended to be used as a native platform for EGL on DRM or openwfd"), or maybe just nothing,
`gl_winsys=`, for no GL windows.

* **The problem of incorrect selection of dispmanx  by gl_winsys=auto is probably specific to Raspberry Pi OS**. Just use `meson build` in other cases.



