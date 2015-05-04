> This wiki explains how to extract audio-only stream from Audio/Video MediaStream object using Firefox.

```javascript
// mozAV2AudioOnly.js
// this script takes MediaStream with both audio/video tracks
// and returns only audio stream
// keep "audioContext" global to make sure "destination" isn't auto disconnected.
var audioContext, microphone, audioDestination;

navigator.mozGetUserMedia({
    audio: true,
    video: true
}, function(avStream) {
    audioContext = new AudioContext();

    // simply connect with audio (live) APM source
    microphone = audioContext.createMediaStreamSource(avStream);

    // simply create destination node
    audioDestination = audioContext.createMediaStreamDestination();
    microphone.connect(audioDestination);

    // preview in DOM
    var audio = document.createElement('audio');
    audio.src = URL.createObjectURL(audioDestination.stream);
    audio.controls = true;
    audio.play();
    document.body.appendChild(audio);
}, function(error) {});
```