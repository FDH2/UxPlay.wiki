This page collects information on parts of AirPlay2 protocol.   It could be useful if Apple drops "legacy" protocol support.

* Here is a [description](https://github.com/FDH2/UxPlay/wiki/crypto) of  the initial "Legacy Pairing" protocol  (pair-pin-start + pair-setup-pin + pair-verify) and (pair-setup + pair-verify)
   implemented in Uxplay 
 

* Here are other links to  information on pair-pin-setup for modern AirPlay2 pairing with encrypted client-server communication.  

  
* warren banks digest https://github.com/warren-bank/Android-AirPlay-Client/issues/7


   https://htmlpreview.github.io/?https://github.com/philippe44/RAOP-Player/blob/master/doc/auth_protocol.html



   https://github.com/philippe44/libraop

   https://github.com/warren-bank/Java-AirPlay2-Receiver

   https://github.com/openairplay/airplay2-receiver



   https://github.com/cocagne/csrp/tree/rfc5054_compat

   
    
  OpenSSL: [srp_lib.c](https://github.com/FDH2/UxPlay/files/12871795/srp_lib.c.txt) [srp.h](https://github.com/FDH2/UxPlay/files/12871827/srp.h.txt)



*  pyatv  (AirPlay2 client) protocol page

   https://pyatv.dev/documentation/protocols


* The 2 sec Audio delay in ALAC mode:

  https://www.reddit.com/r/HomePod/comments/su3sh6/why_has_audio_airplay_such_a_big_delay_compared/


* warren banks digest https://github.com/warren-bank/Android-AirPlay-Client/issues/7

```
function process_http_response() {
  http_status=$(echo "$http_response" | head -n 1 | grep -s -o -P '\d{3}')
  echo "$http_status"

  if [ "$http_status" == '200' ];then
    echo 'OK'
    return 0
  fi

  if [ "$http_status" == '401' ];then
    nonce=$(echo "$http_response" | grep -i 'WWW-Authenticate' | grep -s -o -P 'nonce="[^"]+')
    nonce=${nonce:7}
    #echo "$nonce"

    HA1=$(MD5 "${username}:AirPlay:${password}")
    HA2=$(MD5 "${http_method}:${http_uri}")
    response=$(MD5 "${HA1}:${nonce}:${HA2}")

    http_auth_header="Authorization: Digest username=\"${username}\", realm=\"AirPlay\", nonce=\"${nonce}\", uri=\"${http_uri}\", response=\"${response}\""
    echo "$http_auth_header"
    sendRequest
    return $?
  fi

  return 1
}

function MD5() {
  text="$1"
  hash=$(echo -n "$text" | md5sum | awk '{print $1}')
  echo "$hash"
}

http_auth_header='X-Foo: Bar'
sendRequest
exit $?


```

* openairplay Unofficial AirPlay1 specs 

  http://nto.github.io/AirPlay.html

  https://emanuelecozzi.net/docs/airplay2/features


  https://openairplay.github.io/airplay-spec/


  https://git.zx2c4.com/Airtunes2/about/

  https://air-display.github.io/airplay-internal/

* Apple docs

  https://developer.apple.com/documentation/avfoundation

* HLS  version 7 (2017): https://datatracker.ietf.org/doc/html/rfc8216

* HLS (slighly older) supported by hlsparse https://datatracker.ietf.org/doc/html/draft-pantos-http-live-streaming-23

* https://developer.apple.com/documentation/http-live-streaming

* https://developer.apple.com/documentation/avfoundation/avplayer/actionatitemend

* https://developer.apple.com/documentation/avfoundation/avplayeritem/1385622-forwardplaybackendtime




* https://www.toptal.com/apple/introduction-to-http-live-streaming-hls

* https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/StreamingMediaGuide/UsingHTTPLiveStreaming/UsingHTTPLiveStreaming.html

* https://github.com/VKCOM/m3u8/tree/master/sample-playlists

* homekit pairing implementations

https://github.com/openairplay/airplay2-receiver/tree/master

 https://github.com/ejurgensen/pair_ap