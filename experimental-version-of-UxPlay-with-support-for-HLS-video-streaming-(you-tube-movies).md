## PLEASE TEST! Help welcomed in getting the experimental version with HLS support working well!    GStreamer and HLS expertise would be useful, especially!

The experimental version of UxPlay-1.69 can be found at https://github.com/FDH2/UxPlay/tree/video.

* it will play a youtube video from the youtube app on an iOS client. using the airplay button.    The protocol is HLS  (Http Live  Streaming).     


## issues:
* "scrub"   (changing position in the video with the slider bar on the  client) is not working properly.

* a smooth transtion from advertisements to the video isnt implemented.   The video sups when the ad ends.   You need to restart the video with the airplay button after  the ad plays.

* sometimes the audio restarts from the beginning, midway in the video.

* use uxplay -d to see what is happening as the video plays.

## Design:

The experimental UxPlay uses a third-party HLS parsing library with MIT license written in C : https://github.com/frejoel/hlsparse.  The code is in UxPlay subdirectory lib/hlsparse.
This supports version 7 HLS  (August 2017): https://datatracker.ietf.org/doc/html/rfc8216


* a C++ interface to this HLS parser is adapted  from the C++ library https://github.com/air-display/apsdk-public , and is in UxPlay subdirectory lib/media_data_store.  The license is GPL v3+, like UxPlay.  

* **The experimental version works, but needs work in terminating after the youtube video has finished and reached EOS  (end of stream)** .

In particular, if youtube plays an advertisement first, it is not understood how to transition to playing the main video after the ad has finished or been skipped.   The GStreamer pipeline for HLS video is playbin3.  Run UxPlay -d to see what is happening.   Open the youtube app on the iOS client, click on the airplay button, and select a video.

## the HLS AirPlay protocol:

* When UxPlay starts, a standard RAOP  RTSP connection is made.

* starting a HLS video , opens an Airplay HTTP connection.   This is then "reversed" (to provide an "Event" HTTP connection) that allows UxPlay  to send http requests to the client.    A second Airplay http connection is then opened to allow the client to send requests to the server (UxPlay).  

* The HLS Playlist is sent from the client on the  unreversed Airplay connection.

* when it is fully sent, an internal http connection (the "HLS connection")  from the player is set up .  Then the "on_video_play" command is issued, and playing starts.
