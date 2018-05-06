# DEPRECATED
> This wiki was written in 2013. That's why it is now deprecated.

---

In [RTCPeerConnection-v1.4.js](https://bit.ly/RTCPeerConnection-v1-4); answerer opens data channel before offerer.

So, generate 2 random ports when you're trying to create answer:

```javascript
function onCreateAnswer(offerSDP) {
    var dataPorts = [random1, random2];
    var peer = RTCPeerConnection({
        dataPorts: dataPorts,
        offerSDP: offerSDP,
        onAnswerSDP: function (answerSDP) {
            socket.send({
                answerSDP: answerSDP,
                dataPorts: dataPorts /* sending data ports to offerer */
            });
        }
    });
}
```

On the offerer side; when you’ll get "answer sdp" along with those data ports:

```javascript
peer.addAnswerSDP(answerSDP, dataPorts);  /* see 2nd argument */
```

[Group text chat](https://webrtc-experiment.appspot.com/chat-hangout/), [group file sharing](https://webrtc-experiment.appspot.com/file-hangout/) and [part of screen sharing](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/realtime-chat/); all these experiments using random ports and supporting unlimited RTCDataChannel connections on Firefox!