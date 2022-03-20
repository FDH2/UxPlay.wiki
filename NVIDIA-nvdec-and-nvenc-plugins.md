# Installation of nvdec (and nvenc) plugins from gstreamer1.0-plugins-bad, for GStreamer-1.16.x or earlier.

Since GStreamer-1.18.0, the NVIDIA nvcodec plugins have been shipped with GStreamer, but
before then, the NVIDIA plugins were named nvdec and nvenc, and 
require three proprietary-header files from NVIDIA to be copied into the gst-plugins-bad source in order to be built.    Because of this, they were not included in binary distributions of gstreamer1.0-plugins-bad packages, and end-users had to build these plugins themselves.

If you are using GStreamer-1.16.3 or earlier (e.g. OpenSUSE-15.3) here is the build procedure:

GStreamer-1.16.3  tests to see that that development files from CUDA-10.1 or earlier are installed, in order to build (it builds against a "stub" (dummy) version of libcuda.so in /usr/local/cuda-10.1/targets/x86_64-linux/lib/stubs/); on OpenSUSE-15.3, this required that the package cuda-driver-dev-10.1 was installed.     This allows the plugin to be build without have the real libcuda.do installed at build time, and allows the plugin to run with the version of libcuda.so that is actually 
installed at runtime, which is likely to be the most recent update from NVIDIA, with CUDA > 10.1, such as CUDA-11.6. 




in /usr/local/cuda-10.x/targets/x86_64-linux/lib/stubs/libcuda.so), but the plugin will use later versions of libcuda.so that 


against a more recent version of libcuda.so if that is also installed; the example below used Video_Codec_SDK_11.5.1 and build against ).


1.   Download the appropriate [NVIDIA Video_Codec_SDK](https://developer.nvidia.com/nvidia-video-codec-sdk/download) from NVIDIA.  It is free (of charge),  but "non-free" in the free-software sense: you have to register to access it, and agree to respect NVIDIA's intellectual property.

2.  These instructions are based on Video_Codec_SDK_10.0.26, which requires CUDA-10.0.  A version of the SDK (and CUDA)  compatible with your NVIDIA graphics card should be used: see the NVIDIA site for the [NVIDIA GPU Support Matrix](https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new).

The header files needed are in Video_Codec_SDK_xx.x.x/Interface/: they are

 * cuviddec.h, nvcuvid.h      (needed for nvdec plugin)
 * nvEncodeAPI.h       (needed for nvenc plugin).



First determine where the GStreamer plugins are installed on your system:

```
find / -name gstreamer-1.0
```
They will be in _(path to)_/gstreamer-1.0, 
where _(path to)_ is something like /usr/lib  (it is /usr/lib64 on OpenSUSE15.3).
You should also  make sure pkg-config is installed:

```
which pkg-config
```

If you need to install it, the package that supplies it  may also be called pkgconf,
or  pkgconfig (as in OpenSuse 15.3).

Also install the cuda-10.1 driver development files (cuda-driver-devel-10.1 on OpenSUSE-15.3).
The latest Video_Codec_SDK_11.1.5 is used below as the source of the NVIDIA header files

0. _(install required packages)_ meson flex bison 
1. git clone https://gitlab.freedesktop.org/gstreamer/gst-build.git
2. cd gst-build
3. git checkout 1.16.3
4. meson build
5. cd gst-plugins-bad
5. cp _(path to)_/Video_Codec_SDK_11.1.5/Interface/*.h sys/nvdec
6. meson build
7. cd build
8. ninja
9. cd sys/nvdec
10. strip libgstnvdec.so
11. cp libgstnvdec.so  _(path to)_/gstreamer-1.0


If step 7 fails because of missing wayland*.h files   (these are expected to be in /usr/include but could be installed elsewhere, as in /usr/include/wayland on OpenSUSE15.3), find them and copy them to
gst-build/gst-plugins-bad/gst-libs/gst/wayland/.

If you want to also build the nvenc plugin for encoding video, repeat step 6 with "nvenc" replacing "nvdec" before proceding to step 7, and similarly repeat steps 10-12.



