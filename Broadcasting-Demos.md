> This wiki page lists & explains all WebRTC broadcasting experiments and their usages & customizations.

# Scalable Broadcast

Source code: [https://github.com/muaz-khan/WebRTC-Scalable-Broadcast](https://github.com/muaz-khan/WebRTC-Scalable-Broadcast)

This peer-to-peer solution allows you [share your files with unlimited users](https://github.com/muaz-khan/WebRTC-Scalable-Broadcast/blob/master/share-files.html) in oneway direction. No users limit. No bandwidth or CPU issues. Highly scalable and reliable solution. Only moderator or broadcast-initiator can share files. This solution works on any WebRTC (1.0) compatible browser.

Same solution also allows you [broadcast your video or audio or screen over unlimited users](https://github.com/muaz-khan/WebRTC-Scalable-Broadcast/blob/master/index.html). Broadcast of "streams" [may bring](http://stackoverflow.com/questions/18318983/webrtc-scalable-live-stream-broadcasting-multicasting) some quality and delay issues however it seems working fine in both Chrome and Firefox.

This solution is using nodejs and socket.io to bring reliability in the peers detection & connections.

# Broadcast video using RTCMultiConnection

The demo source:

* [video-broadcasting.html](https://github.com/muaz-khan/RTCMultiConnection/blob/master/demos/video-broadcasting.html)

This demo is using Firebase as signaling medium and RTCMultiConnection as a wrapper for WebRTC connections. It can broadcast video over about 14 users, at least.

Don't forget checking possible issues: [WebRTC RTP Usage](https://www.webrtc-experiment.com/docs/RTP-usage.html)

# Standalone Broadcasting Demo

The demo source:

* [webrtc-broadcasting](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/webrtc-broadcasting)

This demo works similar like previous section, however it isn't using any external library e.g. RTCMultiConnection.

This demo allows you share/broadcast video/audio/screen over at least 14 users.

# Screen Broadcast

Here are some oneway screen broadcasting demos:

* [Screen Broadcast using RTCMultiConnection](https://github.com/muaz-khan/RTCMultiConnection/blob/master/demos/screen-sharing.html)
* [Standalone Screen Broadcasting demo](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/Pluginfree-Screen-Sharing)
* [Screen Broadcast using Screen.js](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/screen-sharing)

and

* [Realtime part-of-screen sharing](https://github.com/muaz-khan/RTCMultiConnection/blob/master/demos/cropped-screen-sharing.html)
* [Part of screen sharing using Canvas2D --- not realtime](https://github.com/muaz-khan/RTCMultiConnection/blob/master/demos/RTCMultiConnection.sharePartOfScreen.html)

> All above demos are one-way broadcasting demos. Below demos are implementing one-to-many broadcasting pattern.
> 
> One-to-Many means each user can watch/talk with broadcaster however participants are NOT interconnected.
>
> It is useful in teacher-to-students cases.

A few one-to-many style of broadcasting demos:

1. [Simple One-to-Many Video Broadcasting demo](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/broadcast)
2. [Simple One-to-Many Audio Broadcasting demo](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/audio-broadcast)
3. [Another one-to-many video broadcast](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/one-to-many-video-broadcasting)
4. [Another one-to-many audio broadcast](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/one-to-many-audio-broadcasting)

# Complex Broadcasts

There is a demo that allows broadcasting screen in oneway direction, but audio in two-way.

* [OneWay-Screen-TwoWay-Audio.html](https://github.com/muaz-khan/RTCMultiConnection/blob/master/demos/OneWay-Screen-TwoWay-Audio.html)

There is another demo allows broadcasting multiple cameras. It is simple (not-complex) though:

* [Broadcast-Multiple-Cameras.html](https://github.com/muaz-khan/RTCMultiConnection/blob/master/demos/Broadcast-Multiple-Cameras.html)

One of the most complex and useful broadcasting demo is **Multiple Broadcasters and Many Viewers**:

* [Multi-Broadcasters-and-Many-Viewers.html](https://github.com/muaz-khan/RTCMultiConnection/blob/master/demos/Multi-Broadcasters-and-Many-Viewers.html)

**Multiple Broadcasters and Many Viewers** demo allows broadcasting multiple teachers' videos over all students. Students can merely watch/listen all teachers' broadcasts.

# Chrome Extensions

Here is a chrome-extension that allows you broadcast screen over at least 14 users:

* [https://chrome.google.com/webstore/detail/webrtc-desktop-sharing/nkemblooioekjnpfekmjhpgkackcajhg](https://chrome.google.com/webstore/detail/webrtc-desktop-sharing/nkemblooioekjnpfekmjhpgkackcajhg)

Here is a chrome-extension that allows you broadcast tabs over at least 14 users:

* [https://chrome.google.com/webstore/detail/tab-capturing-sharing/pcnepejfgcmidedoimegcafiabjnodhk](https://chrome.google.com/webstore/detail/tab-capturing-sharing/pcnepejfgcmidedoimegcafiabjnodhk)

Here is a chrome extension that allows you broadcast/share files with at least 14-users. It is oneway style of file sharing:

* [https://chrome.google.com/webstore/detail/webrtc-file-sharing/nbnncbdkhpmbnkfngmkdbepoemljbnfo](https://chrome.google.com/webstore/detail/webrtc-file-sharing/nbnncbdkhpmbnkfngmkdbepoemljbnfo)