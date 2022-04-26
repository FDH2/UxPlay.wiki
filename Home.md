Here is the full debug output of a successful start-up of AirPlay Mirroring by uxplay:
[uxplay-1.51-debug-2022-04-26.txt](https://github.com/FDH2/UxPlay/files/8559852/uxplay-1.51-debug-2022-04-26.txt)

Compare with your own debug output to see where any problem is shown.
(from uxplay in git_master, 2022-02-19)

----------------------------------------------------------------------------------
Here are [instructions](https://github.com/FDH2/UxPlay/wiki/NVIDIA-nvdec-and-nvenc-plugins) for building the (missing)  NVIDIA  nvdec (and nvenc) plugins in  gstreamer1.0-plugins-bad-1.16.3 or earlier, using the NVIDIA Video_Codec_SDK.   They were not supplied in binary form by Linux distributions  prior to GStreamer-1.18.x because before then,  three proprietary NVIDIA header files had to be added to the source by the user in order that they can be built.

---------------------------------------------------------------------------------------
Here are [instructions](https://github.com/FDH2/UxPlay/wiki/Gstreamer-Video4Linux2-plugin-patches) for 
patching the Video4Linux2 plugin from gstreamer1.0-plugins-good v 1.18.4, 1.18.5, 1.20.0:

---------------------------------------------------------------------------------------
Here is the [analysis of the AirPlay2 Mirror protocol](https://github.com/FDH2/UxPlay/wiki/AirPlay2) by the author 
of [AirplayServer](https://github.com/KqSMea8/AirplayServer) (the ancestor of RPiPlay and UxPlay) translated from 
https://www.itread01.com/hkeyxif.html . (The original can also be easily read in english using the translation feature of Google Chrome browser.)