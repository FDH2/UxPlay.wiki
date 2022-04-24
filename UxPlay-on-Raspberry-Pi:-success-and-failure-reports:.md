
## **Ubuntu Desktop 21.10 64-bit**. Kernel 5.13.0-1024-raspi aarch64. R Pi model 4b, 8GB; hdmi audio  

  GStreamer-1.18.5 (with v4l2 patch V4L2_1_18_5_diff.txt): 
  UxPlay-1.50:  `uxplay -rpiwl` (Wayland) or `uxplay -rpiwl -fs` (Wayland full-screen)
  
* working well 


## **Ubuntu Mate 21.10 64 bit**. Kernel 5.13.0-1025-raspi aarch64.  R Pi model 4B, 8GB. ; hdmi audio 

GStreamer-1.18.5 (with v4l2 patch V4L2_1_18_5_diff.txt): 
  UxPlay-1.50:  just `uxplay ` works, and appears to be equivalent to 
```
uxplay -vp h264parse -vd v4l2h264dec -vc videoconvert -vs xvimagesink -as pulsesink 
```
 * working well

## **Manjaro ARM Minimal 22.04**. Kernel 5.15.32-2 aarch64  R Pi model 4B, 8 GB; hdmi audio 

GStreamer-1.20.1 (with v4l2 patch V4L2_1_20_0_diff.txt): 

UxPlay-1.50 `uxplay -rpi`  : uses ksmsink (framebuffer, no X11)

* working well
 
## **Manjaro ARM KDE Plasma 22.04** Kernel 5.15.32-2 aarch64 (Desktop system); hdmi audio 

GStreamer-1.20.1 (with v4l2 patch V4L2_1_20_0_diff.txt): 

* worked well with kernel 5.10.x and ``uxplay -rpigl``

* stopped working well (unacceptable latency) with kernel upgrade to 5.15.32
