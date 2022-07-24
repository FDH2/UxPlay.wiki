
* **Best results so far are either with framebuffer video without X11 (e.g. Raspberry Pi OS "Lite", Manjaro "Minimal") or  Desktop systems (e.g. Ubuntu 22.04 Desktop with WayLand video). Also Manjaro **

* For GStreamer patching instructions see https://github.com/FDH2/UxPlay/wiki/Gstreamer-Video4Linux2-plugin-patches

* SINCE UXPLAY-1.55, the only required uxplay option for RPi GPU support is -bt709 (a workaround for Apple's use of "full-range" bt709 color
  which is currently not recognised by the Gstreamer Video4Linux2 plugin).      This is combined with -v4l2 in option -rpi.
  For Wayland video,  -rpiwl adds -vs waylandsink to -rpi, and for framebuffer video, -rpifb adds -vs kmssink to -rpi.


### **Raspberry Pi OS (Bullseye)** Kernel 5.15.32-v8+ aarch64 and Kernel 5.15.32-v7 eabihf R Pi model 4B 8GB; hdmi audio
   Gstreamer-1.18.4 (with v4l2 patch v4l2_1_18_4_diff2.txt):
 
* "Lite" version (without X11)

   UxPlay-1.51: `uxplay -rpifb`   (using framebuffer video)

* "Desktop" version :

   UxPlay-1.51: `uxplay -rpi ` (using X11 video)


* both 32-bit and 64-bit  version  work well. 
* need to install pulseaudio (and use raspi-config) to get hdmi audio working.

* note that R Pi OS package `gstreamer1.0-plugins-good-1.18.4-2+~rpt1` contains only some of the backports in  the patch (it will work, but is not stable against rotations of the iOS device that change image size); a promised second update that contains the missing parts of the backports was still unreleased as of 2022-04-24.
 
### **Ubuntu Desktop 22.04 64-bit**. Kernel 5.15.0-1005-raspi aarch64. R Pi model 4B, 8GB; hdmi audio  

  GStreamer-1.20.1 (with v4l2 patch v4l2_1_20_1_diff2.txt): 

  UxPlay-1.51:  `uxplay -v4l2 -vs waylandsink` (Wayland) or `uxplay -v4l2 -vs waylandsink -fs` (Wayland full-screen)
  
* working well (-rpiwl is a synonym for "-v4l2 -vs waylandsink").


### **Ubuntu Desktop 21.10 64-bit**. Kernel 5.13.0-1024-raspi aarch64. R Pi model 4B, 8GB; hdmi audio  

  GStreamer-1.18.5 (with v4l2 patch v4l2_1_18_5_diff2.txt): 

  UxPlay-1.51:  `uxplay -v4l2 -vs waylandsink` (Wayland) or `uxplay -v4l2 -vs waylandsink -fs` (Wayland full-screen)
  
* working well (-rpiwl is a synonym for "-v4l2 -vs waylandsink").


### **Ubuntu Mate 21.10 64 bit**. Kernel 5.13.0-1025-raspi aarch64.  R Pi model 4B, 8GB ; hdmi audio 

  GStreamer-1.18.5 (with v4l2 patch v4l2_1_18_5_diff2.txt): 

  UxPlay-1.51:  just `uxplay` (no options) works, and appears to be equivalent to 
```
uxplay -vp h264parse -vd v4l2h264dec -vc videoconvert -vs xvimagesink -as pulsesink 
```
 * working well

### **Manjaro ARM 22.06** kernel 5.15.52-1-MANJARO-ARM-RPI RPi model 4B 8GB.

* KDE Plasma Desktop version (note that Manjaro Desktop runs a firewall by default: either stop it or open the default UxPlay ports and use the -p option):

 UxPlay-1.55: "uxplay -p -bt709"  
* working well 

### **Manjaro ARM 22.04**. Kernel 5.15.32-2 aarch64  R Pi model 4B, 8 GB; hdmi audio 

GStreamer-1.20.1 (with v4l2 patch v4l2_1_20_1_diff2.txt): 

 * "Minimal" version (without X11)

  UxPlay-1.51 `uxplay -vs kmssink`  : uses kmsink (framebuffer)

 * KDE Plasma Desktop version (note that Manjaro Desktop runs a firewall by default: either stop it or open the default UxPlay ports and use the -p option):

 UxPlay-1.51: `uxplay -p`  
* both working well


