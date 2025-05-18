##  _EDIT  (2025-05-01: MacPorts now supplies recent GStreamer)_ but it may still be sometimes useful to build gstreamer from source.

GStreamer 1.26.1 (most recent stable release) can be successfully built from source on MacOS systems using MacPorts 2.10.4 (this 
was tested on macOS 14.7.1 Sonoma with Xcode 16.1 (Apple Silicon)):

* install the build system:

```
sudo port install meson ninja bison flex cmake git pkgconfig gitlint pre-commit
```
* Optionally install some of the external libraries used by GStreamer:

```
sudo port install glib2 libvorbis libogg libopus libdv libjpeg-turbo flac harfbuzz fribidi 
       pango graphene glib-networking libsoup nasm json-glib libvpx libfdk-aac soundtouch
       openh264 gtest openjpeg abseil libsdl2 lame
```
(This prevent these libraries from being downloaded and built: this reduces compile time and
 may be  needed because if you let the GStreamer build process download and compile them itself, some may fail to build.)
With these installed, gstreamer will only download and  build these external dependencies: FFmpeg, orc, lame, pcre2.

* now download GStreamer, build and install (this assumes v1.24.9; modify as needed, method is valid for 1.20.0 and later). This installs GStreamer in /usr/local/lib.

Note in GStreamer-1.26.1, gst-plugins-bad the plugin "decklink" failed to build , so is disabled below.
```
git clone https://gitlab.freedesktop.org/gstreamer/gstreamer.git
cd gstreamer
git checkout 1.26
export LIBRARY_PATH=/opt/local/lib:$LIBRARY_PATH
meson setup build -Dgst-plugins-base:gl_winsys=cocoa -Dqt5=disabled -Dqt6=disabled -Dpython=disabled -Dgst-plugins-bad:decklink=disabled
cd build
ninja
sudo ninja install

```
_(the -D options above were to stop compilation of unnecessary components that failed to compile; you may have to identify and
remove similar but different errors when you attempt your own GStreamer build)_.

* after installing  (but before testing)  run `gst-inspect-1.0` to rebuild the gstreamer cache $HOME/.cache/gstreamer-1.0/  (this may take some time).https://gitlab.freedesktop.org/gstreamer/gstreamer/-/issues/1119

On systems using MacPorts, it is important that LIBRARY_PATH points first to the MacPorts libraries in /opt/local/lib during
 compilation of GStreamer, because MacPorts has modified symbols in libiconv, and you must prevent the macOS version of libiconv in /usr/lib from being used. (This leads to build failures with the error "`_iconv not found`".)