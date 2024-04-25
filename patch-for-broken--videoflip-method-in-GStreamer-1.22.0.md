A regression that broke user setting of "videoflip" was introduced in GStreamer-plugins-good v. 1.22.0

The problem appeared in GStreamer-1.22.0, and was first fixed in 1.22.3. 
Evidently this did not completely solve all related issues, as versions of an additional fix were merged 3 times, becoming stable in 1.22.6

The patch here includes all these fixes, and can be applied to gstreamer-plugins-good 1.22.0, 1.22.1, and 1.22.2

References:

https://gitlab.freedesktop.org/gstreamer/gstreamer/-/commit/b17fbb231cde6fd72e356daa43122084693fef7d

https://gitlab.freedesktop.org/gstreamer/gstreamer/-/commit/2dc0e1ac877c7122ff57d557395f768dbc7ec55a

https://gitlab.freedesktop.org/gstreamer/gstreamer/-/commit/4c77bc21617d3717bcd677d1fd3dce71713edb2b

https://gitlab.freedesktop.org/gstreamer/gstreamer/-/commit/bbca6cc8c8125f53b74f7b9a5b7a559595f9cf89

The patch is:

https://github.com/FDH2/UxPlay/files/14551547/gst_videoflip_1_22_0_diff.txt

* Debian Bookworm users (including derivatives such as Raspberry Pi OS (Bookworm)) have this bug.

* The problem also affects Ubuntu 23.04 which provides GStreamer 1.22.1 (but not Ubuntu 23.10, which supplies the fully-fixed GStreamer-1.22.6)

If you need to use the videoflip (and rotate) feature of UxPlay, use the same patch procedure described
[here](https://github.com/FDH2/UxPlay/wiki/Gstreamer-Video4Linux2-plugin-patches#debian-based-systems-raspberry-pi-os-ubuntu-patch-the-deb-package-source) (used there for patching Video4Linux2 in GStreamer-1.18.4 in Raspberry Pi OS (Bullseye)) to patch libgstvideofilter.so.  The only (obvious) changes are:

   * 1.18.4 is replaced by 1.22.0
   * v4l2_1_18_4_diff3.txt is replaced by gst_videoflip_1_22_0_diff.txt
   *  sys/v4l2 is replaced by gst/videofilter
   * libgstvideo4linux2.so is replaced by libgstvideofilter.so

**If your distribution updates gstreamer1.0-plugins-good, your patched libgstvideofilter.so will be overwritten, and needs to be recopied to the gstreamer-1.0 directory (unless the update fixes the problem).**

-------------------------------------------
@steveredden has written up the above recipe in full detail, in case it is difficult to follow:

He reports:
 
"Here are the compiled commands I entered:"

    1. mkdir ~/gstream-patch
    2. cd ~/gstream-patch
    3. wget https://github.com/FDH2/UxPlay/files/14551547/gst_videoflip_1_22_0_diff.txt
    4. sudo nano /etc/apt/sources.list
    5. >> uncomment out the deb-src entries; save; exit <<
    6. sudo apt update
    7. sudo apt install devscripts -y
    8. sudo apt build-dep gstreamer1.0-plugins-good -y
    9. apt source gstreamer1.0-plugins-good
    10. cd gst-plugins-good1.0-1.22.0
    11.debuild
    12. patch -p1 < ../gst_videoflip_1_22_0_diff.txt
    13. cd obj*
    14. ninja
    15. cd gst/videofilter
    16. strip libgstvideofilter.so
    17. sudo cp libgstvideofilter.so /usr/lib/aarch64-linux-gnu/gstreamer-1.0/
    18. sudo reboot


