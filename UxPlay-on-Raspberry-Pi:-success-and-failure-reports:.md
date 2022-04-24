# Successes (complete)

### **Raspberry Pi OS (Bullseye) Lite 64-bit**   Kernel 5.15.32-v8+ aarch64 and Kernel 5.15.32-v7 eabihf R Pi model 4B 8GB; hdmi audio
   Gstreamer-1.18.4 (with v4l2 patch v4l2_1_18_4_diff2.txt):
   UxPlay-1.50:m `uxplay -rpi`   (using framebuffer video)
* both 32-bit and 64-bit work fine with 'uxplay -rpi'  (use kms framebuffer video)
* need to install pulseaudio (and use raspi-config) to get hdmi audi working.

* note that R Pi OS package `gstreamer1.0-plugins-good-1.18.4-2+~rpt1` contains only some of the backports in  the patch (it will work, but is not stable against rotations of the iOS device that change image size); a promised second update that contains the missing parts of the backports was still unreleased as of 2022-04-24.
 
### **Ubuntu Desktop 21.10 64-bit**. Kernel 5.13.0-1024-raspi aarch64. R Pi model 4b, 8GB; hdmi audio  

  GStreamer-1.18.5 (with v4l2 patch V4L2_1_18_5_diff2.txt): 
  UxPlay-1.50:  `uxplay -rpiwl` (Wayland) or `uxplay -rpiwl -fs` (Wayland full-screen)
  
* working well 


### **Ubuntu Mate 21.10 64 bit**. Kernel 5.13.0-1025-raspi aarch64.  R Pi model 4B, 8GB. ; hdmi audio 

GStreamer-1.18.5 (with v4l2 patch V4L2_1_18_5_diff2.txt): 
  UxPlay-1.50:  just `uxplay` (no options) works, and appears to be equivalent to 
```
uxplay -vp h264parse -vd v4l2h264dec -vc videoconvert -vs xvimagesink -as pulsesink 
```
 * working well

### **Manjaro ARM Minimal 22.04**. Kernel 5.15.32-2 aarch64  R Pi model 4B, 8 GB; hdmi audio 

GStreamer-1.20.1 (with v4l2 patch V4L2_1_20_0_diff2.txt): 

UxPlay-1.50 `uxplay -rpi`  : uses ksmsink (framebuffer, no X11)

* working well

# Successes with 5.10.x Linux kernel that were broken by upgrade to 5.15.x

### Raspberry Pi OS (Bullseye) Desktop 64-bit Kernel 5.15.32-v8+ aarch64 and Kernel 5.15.32-v7 eabihf R Pi model 4B 8GB; hdmi audio

Gstreamer-1.18.4 (with v4l2 patch v4l2_1_18_4_diff2.txt): UxPlay-1.50:m uxplay -rpigl (using OpenGL)
 
### **Manjaro ARM KDE Plasma 22.04** Kernel 5.15.32-2 aarch64 (Desktop system); hdmi audio 

GStreamer-1.20.1 (with v4l2 patch V4L2_1_20_0_diff2.txt): 

* worked well with kernel 5.10.x and ``uxplay -rpigl``

* stopped working well (unacceptable latency) with kernel upgrade to 5.15.32
