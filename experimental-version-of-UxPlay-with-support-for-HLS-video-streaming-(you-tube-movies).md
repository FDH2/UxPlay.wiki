The experimental version of UxPlay-1.69 can be found at https://github.com/FDH2/UxPlay/tree/video.

* it will play a youtube video from the youtube app on an iOS client. using the airplay button.    The protocol is HLS  (Http Live  Streaming).     The experimental UxPlay uses a third-party HLS parsing library written in C : https://github.com/frejoel/hlsparse .
This supports version 7 HLS  (August 2017): https://datatracker.ietf.org/doc/html/rfc8216

* a C++ interface to this HLS parser is 