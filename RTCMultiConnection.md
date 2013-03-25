**RTCMultiConnection** highly simplifies multi-user connectivity along with multi-session establishment. 

### Getting started with RTCMultiConnection / [A few examples](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/)

You should link [this library](https://bit.ly/RTCMultiConnection-v1-0) for all below examples and demos.

```html
<script src="https://bit.ly/RTCMultiConnection-v1-0"></script>
```

#### Write a `video conferencing` application using `RTCMultiConnection` / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/videoconferencing.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.ManyToMany,
    session: Session.AudioVideo,
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {},
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    }
});
rtcMultiConnection.initSession();
```

1. Default `direction` is `ManyToMany`; so you can skip that line.
2. Default `session` is `AudioVideo`; so you can skip that line too.
3. Only `openSignalingChannel` is mandatory.
4. To understand how to write your own socket.io implementation in `openSignalingChannel` method; click [here](#openSignalingChannel);

#### Write an `audio conferencing` application using `RTCMultiConnection` / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/audioconferencing.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.ManyToMany,
    session: Session.Audio,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {}
});
rtcMultiConnection.initSession();
```

#### Write `audio conferencing` application along with data/file sharing / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/audioconferencing-plus-filesharing-plus-textchat.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.OneWay,
    session: Session.AudioData,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {},
    onopen: function (channel) {},
    onmessage: function (data) {}
});
rtcMultiConnection.initSession();

// to send a file
rtcMultiConnection.send(file);

// to send data
rtcMultiConnection.send(data);

// to send text message
rtcMultiConnection.send('text message');
```

#### Write a `group file sharing` application using `RTCMultiConnection` / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/filesharing-plus-textchat.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.ManyToMany,
    session: Session.Data,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },
    onopen: function (channel) {},
    onmessage: function (data) {},
    onFileProgress: function (packets) {},
    onFileReceived: function (fileName) {},
    onFileSent: function (file) {}
});
rtcMultiConnection.initSession();

// to send a file
rtcMultiConnection.send(file);

// to send data
rtcMultiConnection.send(data);

// to send text message
rtcMultiConnection.send('text message');
```

#### Write one-way `screen sharing` application using `RTCMultiConnection` / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/screen-sharing.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.OneWay,
    session: Session.Screen,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {}
});
rtcMultiConnection.initSession();
```

#### Write one-way `screen sharing` application along with data/file sharing / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/screensharing-plus-filesharing-plus-textchat.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.OneWay,
    session: Session.ScreenData,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },

    // for screen sharing
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {},

    // for data/file sharing
    onopen: function (channel) {},
    onmessage: function (data) {}
});
rtcMultiConnection.initSession();

// to send a file
rtcMultiConnection.send(file);

// to send data
rtcMultiConnection.send(data);

// to send text message
rtcMultiConnection.send('text message');
```

#### Write one-way `video broadcasting` application using `RTCMultiConnection` / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/video-broadcasting.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.OneWay,
    session: Session.Video,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {}
});
rtcMultiConnection.initSession();
```

#### Write one-way `video broadcasting` application along with data/file sharing / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/video-broadcasting-plus-filesharing-plus-textchat.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.OneWay,
    session: Session.VideoData,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },

    // for video broadcasting
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {},

    // for data sharing
    onopen: function (channel) {},
    onmessage: function (data) {},

    // for file progress
    onFileProgress: function (packets) {},
    onFileReceived: function (fileName) {},
    onFileSent: function (file) {}
});
rtcMultiConnection.initSession();

// to send a file
rtcMultiConnection.send(file);

// to send data
rtcMultiConnection.send(data);

// to send text message
rtcMultiConnection.send('text message');
```

#### Write `video conferencing` application along with data/file sharing / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/videoconferencing-plus-filesharing-plus-textchat.html)

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    direction: Direction.ManyToMany,
    session: Session.AudioVideoData,
    openSignalingChannel: function (config) {
        throw 'use your socket.io implementation here';
    },

    // for video broadcasting
    onRemoteStream: function (media) {},
    onLocalStream: function (media) {},

    // for data sharing
    onopen: function (channel) {},
    onmessage: function (data) {},

    // for file progress
    onFileProgress: function (packets) {},
    onFileReceived: function (fileName) {},
    onFileSent: function (file) {}
});
rtcMultiConnection.initSession();

// to send a file
rtcMultiConnection.send(file);

// to send data
rtcMultiConnection.send(data);

// to send text message
rtcMultiConnection.send('text message');
```

For other demos, visit [here](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/).

## Explaining RTCMultiConnection

### initSession

This method starts/initializes a `new` session. Only **first user** should call it at once.

### direction

`direction` object allows you set the direction of your entire media session.

1.	Direction.OneToOne
2.	Direction.OneToMany
3.	Direction.ManyToMany
4.	Direction.OneWay


### session

`session` object allows you set kind of session you want to be established.

1.	Session.AudioVideoData		// audio + video + data
2.	Session.AudioVideo			// audio + video
3.	Session.AudioData			// only-audio + data
4.	Session.VideoData			// only-video + data
5.	Session.Audio				// only audio
6.	Session.Video				// only video
7.	Session.Data				// only data
8.	Session.ScreenData			// screen + data
9.	Session.Screen				// only screen

### openSignalingChannel

`openSignalingChannel` method allows you set the signaling method you want to use in your entire media session.

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    openSignalingChannel: function (config) {
        var socket = io.connect('http://your-site:8888');
        socket.channel = config.channel || 'WebRTC-RTCMultiConnection';
        socket.on('message', config.onmessage);

        socket.send = function (data) {
            socket.emit('message', data);
        };

        if (config.onopen) setTimeout(config.onopen, 1);
        return socket;
    }
});
```

You can use `firebase` too, for testing purpose only:

```html
<script src="https://cdn.firebase.com/v0/firebase.js"></script>
<script>
var rtcMultiConnection = new RTCMultiConnection({
    openSignalingChannel: function (config) {
        var channel = config.channel || 'WebRTC-RTCMultiConnection';
        var socket = new Firebase('https://chat.firebaseIO.com/' + channel);
        socket.channel = channel;
        socket.on("child_added", function (data) {
            config.onmessage && config.onmessage(data.val());
        });
        socket.send = function (data) {
            this.push(data);
        }
        config.onopen && setTimeout(config.onopen, 1);
        socket.onDisconnect().remove();
        return socket;
    }
});
</script>
```

### onRemoteStream

`onRemoteStream` allows you get each new remote stream.

```javascript
var media = {
    mediaElement: HTMLAudioElement || HTMLVideoElement,
    stream: MediaStream,
    blobURL: 'You can set Blob URL as [src] of video/audio element',
    session: '',
    direction: ''
};
```

Example:

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    onRemoteStream: function(media) {
        remoteMediaContainer.appendChild(media.mediaElement);
    }
});
```

1. mediaElement

You can directly append/prepend this DOM element.

2. stream

You can access remote media stream object.

3. blobURL

You can set `src` of audio or video element.

4. session

Using this object, you can understand what is being shared. Is it audio-only streaming or video conferencing?

To understand whether it is audio streaming:

```javascript
if (media.session.isAudio()) {
    // it is audio streaming
}
```

5. direction

This object allows you track the direction of the session.

```javascript
if (media.direction === Direction.OneWay) {
    largeVideoElement.src = media.blobURL;

    // or otherwise
    // largeVideoContainer.appendChild(media.mediaElement);
}
```

### onLocalStream

This method returns `local media stream`.

```javascript
var media = {
    mediaElement: HTMLAudioElement || HTMLVideoElement,
    stream: LocalMediaStream,
    blobURL: 'blob:\\'
};
```

For explanation, see previous section.

Example:

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    onLocalStream: function(media) {
        localMediaContainer.appendChild(media.mediaElement);
    }
});
```

### onopen

This method will be called as soon as RTCDataChannel ports `SCTP/RTP` get open.

Example:

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    onopen: function(channel) {
        channel.send('hi, who is there?');
        chatBox.disabled = false;
    }
});
```

### onmessage

This method will be called on each new message sent over RTCDataChannel ports.

Example:

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    onmessage: function(textMessage) {
        chatBox.innerHTML = textMessage;
    }
});
```

### send

This method allows you directly send file/data or text.

```javascript
// to send a file
rtcMultiConnection.send(file);

// to send data
rtcMultiConnection.send(data);

// to send text message
rtcMultiConnection.send('text message');
```

### onFileProgress

During file sharing, you can track number of items sent and how many remaining.

```javascript
var packets = {
    remaining: number,
    length: number,
    sent: number || NULL,		// it is for sender
    received: number || NULL	// it is for receiver
};
```

Use `onFileProgress` like this:

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    onFileProgress: function (packets) {
        if (packets.sent) console.log(packets.sent, ' packets sent.');
        if (packets.received) console.log(packets.received, ' packets received.');

        console.log(packets.remaining, ' packets remaining.');
        console.log(packets.length, ' total packets.');
    }
});
```

### onFileReceived

This method is called on successfully receiving the entire file.

```javascript
onFileReceived: function (fileName) {
    console.log(fileName, ' received successfully.');
}
```

### onFileSent

This method is called on successfully sending the entire file.

```javascript
onFileSent: function (file) {
    console.log(file.name, ' sent successfully.');
    // file.name<file.size>
}
```

### onChannelError

On WebRTC Data Channel error.

Example:

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    onChannelError: function(event) {
        console.error(event);
    }
});
```

### onChannelClosed

One one or more WebRTC Data Channel ports are dropped.

Example:

```javascript
var rtcMultiConnection = new RTCMultiConnection({
    onChannelClosed: function(event) {
        console.warn(event);
    }
});
```

### iceServers

```javascript
var STUN = {
    url: 'stun:23.21.150.121'
};
var TURN = {
    url: 'turn:webrtc%40live.com@numb.viagenie.ca',
    credential: 'muazkh'
};

var rtcMultiConnection = new RTCMultiConnection({
    iceServers: [STUN, TURN]
});

// Firefox currently not supports TURN server; so skip it!
var rtcMultiConnection = new RTCMultiConnection({
    iceServers: [STUN]
});
```

### onNewSession

It is a reality that current WebRTC implementation supports only bidirectional session establishment. You are unable to open peer connection between 3 or more users.

Behind the scene, RTCMultiConnection opens **Multi Peer Connections** to solve this issue. Though, it is not a preferred solution.

So, `onNewSession` method is called on each new session-participant because **a new peer connection** is going to be established.

To understand `onNewSession` better, consider it as `on new user` or `on new participant`.

```javascript
onNewSession: function (session) {
    // session.userid
    // session.sessionid
    // session.session
    // session.direction
}
```

#### How to manually open a session?

```javascript
onNewSession: function (session) {
    window.tempSession = session;
}

// whenever you want to open session on your friend's side, call "connectSession"
rtcMultiConnection.connectSession({
    userid: window.tempSession.userid,
    sessionid: window.tempSession.sessionid,
    session: window.tempSession.session,
    direction: window.tempSession.direction
});

// or simply
rtcMultiConnection.connectSession(window.tempSession);
```

## RTCMultiConnection [Demos](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/) / [All-in-One Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/)

1. [video conferencing](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/videoconferencing.html)
2. [audio conferencing](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/audioconferencing.html)
3. [video conferencing + file sharing + text chat](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/videoconferencing-plus-filesharing-plus-textchat.html)
4. [audio conferencing + file sharing + text chat](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/audioconferencing-plus-filesharing-plus-textchat.html)
5. [screen sharing](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/screen-sharing.html)
6. [screen sharing + file sharing + text chat](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/screensharing-plus-filesharing-plus-textchat.html)
7. [file sharing + text chat](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/filesharing-plus-textchat.html)
8. [one-to-one file sharing](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/one-to-one-filesharing.html)
9. [video broadcasting](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/video-broadcasting.html)
10. [video broadcasting + file sharing + text chat](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCMultiConnection/demos/video-broadcasting-plus-filesharing-plus-textchat.html)

# FAQ

### What about interoperability?

RTCMultiConnection auto-handles Firefox and Chrome interoperability.

In following sessions, chrome and firefox will be interoperable:

1. `Session.AudioVideo`				- audio + video
2. `Session.Audio`					- only audio
3. `Session.Video` 					- only video
4. `Session.Screen` 				- only screen

Because Firefox implemented SCTP streams and chrome opens `unreliable` RTP ports for data transmission, interoperability is not possible today.

Chrome's implementation of SCTP streams coming soon under a flag. Then RTCDataChannel will also interoperable.

Until chrome release `reliable` **SCTP** version of **RTCDataChannel**, following sessions are **non-interoperable**:

1. `Session.AudioVideoData` 		- audio + video + data
2. `Session.AudioData` 				- audio + data
3. `Session.VideoData` 				- video + data
4. `Session.ScreenData` 			- screen + data
5. `Session.Data` 					- only data

### Possible screen sharing issues?

1. You're running `non-HTTPS` server
2. Audio stream is not supported along with screen capturing stream
3. In old chrome; **Enable screen capture support in getUserMedia()** flag is not enabled via `chrome://flags`

### Have any question? Email at: muazkh@gmail.com