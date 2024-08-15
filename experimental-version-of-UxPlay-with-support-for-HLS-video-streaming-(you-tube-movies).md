## HELP needed/welcomed in getting the experimental version with HLS support working well!    GStreamer and HLS expertise, especially!

The experimental version of UxPlay-1.69 can be found at https://github.com/FDH2/UxPlay/tree/video.

* it will play a youtube video from the youtube app on an iOS client. using the airplay button.    The protocol is HLS  (Http Live  Streaming).     The experimental UxPlay uses a third-party HLS parsing library with MIT license written in C : https://github.com/frejoel/hlsparse.  The code is in UxPlay subdirectory lib/hlsparse.
This supports version 7 HLS  (August 2017): https://datatracker.ietf.org/doc/html/rfc8216

* a C++ interface to this HLS parser is adapted  from the C++ library https://github.com/air-display/apsdk-public , and is in UxPlay subdirectory lib/media_data_store.  The license is GPL v3+, like UxPlay.  

* **The experimental version works, but needs work in terminating after the youtube video has finished and reached EOS  (end of stream)** .

In particular, if youtube plays an advertisement first, it is not understood how to transition to playing the main video after the ad has finished or been skipped.   The GStreamer pipeline for HLS video is playbin3.  Run UxPlay -d to see what is happening.   Open the youtube app on the iOS client, click on the airplay button, and select a video.

## the HLS AirPlay protocol:

(More to come)