**RTCDataConnection** is a library sits top of **RTCPeerConnection** and **RTCDataChannel** to bring easiest file and data sharing experience. **RTCDataConnection** auto-handles multi-user data connectivity like [file broadcasting](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/p2p-share) or [group file sharing](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/file-hangout).

***

### Demos ---- First of all, try [RTCDataConnection Demos](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCDataConnection/)!!


***


### `RTCDataConnection` allows you:

1. **Implement** file or data sharing feature in your **own site**, in **maximum 2 minutes**!
2. Share data or file over `one-one-one`, `one-to-many`, or `many-to-many`, in **maximum two minutes**!

`RTCDataConnection` makes it very easy to use **RTCDataChannel API**s to share whatever you want (on both chrome and firefox):

1. You can share **unlimited files of any size**
2. You can share **pre-recorded media buffers**
3. You can share **part of screen, or the entire webpage (in realtime!)**
4. You can share **text message over one or unlimited peers**
5. You can manage whether you want to share **one-to-one, one-to-many or many-to-many**


Though, **chrome-to-firefox** data sharing is not implemented yet. However, you can share data among same browsers.

### First Step: Link the library

```html
<script src="https://bit.ly/RTCDataConnection-v1-0"></script>
```

### Second Step: Understand the structure of the library

Here is the entire structure of **RTCDataConnection** object:

```javascript
var rtcDataConnection = new RTCDataConnection({
    // onopen is optional
    onopen: function (channel) {},

    // onmessage is optional
    onmessage: function (message) {},

    // onclose is optional
    onclose: function (event) {},

    // onerror is optional
    onerror: function (event) {},

    // openSignalingChannel is mandatory
    openSignalingChannel: function (config) {},

    // direction is optional
    direction: 'one-to-one || one-to-many || many-to-many',

    // onNewConnection is optional
    onNewConnection: function (user) {
        // user.id --- user.session
        // window.tempUser = user; --- storing in memory
    },

    // onFileReceived is optional
    onFileReceived: function (fileName) {},

    // getFileStats is optional
    getFileStats: function (data) {},

    // onFileSent is optional
    onFileSent: function (file) {}
});

// initDataConnection is mandatory --- initializing the data connection
// call it once; on the session initiator's side....participants don't need to call it
rtcDataConnection.initDataConnection();

// send is optional ..... are you sure?...!!!
rtcDataConnection.send('------- file/data/text -------');

// connect is optional
rtcDataConnection.connect({
    id: user.id,
    session: user.session
});
```

Only `initDataConnection` and `openSignalingChannel` are mandatory.

`openSignalingChannel` allows you [use your own socket.io implementation](https://github.com/muaz-khan/WebRTC-Experiment#use-your-own-socketio-implementation).

If you want to chat or share files with your friend; you need to **initiate the session**. Other users don't need to **reinitiate** the session. 

`initDataConnection` is just for **offerer** or **session initiator** or **room owner** only:

```javascript
rtcDataConnection.initDataConnection();                                      
```

Data channels between you and all your friends will **auto-open**. If you want to manually open data connections on your friends' side:

```javascript
onNewConnection: function (user) {
    // user.id
    // user.session
    // store user's ID and user's session ID in an "array", "object" or database
    // window.tempUser = user;
}

// whenever you want to open data channels in your friends side, call this:
rtcDataConnection.connect({
    id: user.id,
    session: user.session
});
```

You can share files like this:

```html
<input type=file>
```

```javascript
document.querySelector('file').onchange = function () {
    var file = this.files[0];
    rtcDataConnection.send(file);
};
```

You can send text messages or data like this:

```javascript
document.querySelector('input').onclick = function () {
     rtcDataConnection.send(this.value);
};

// send any kind of data
rtcDataConnection.send({
    number: 4534543,
    string: 'safsafdasfas',
    boolean: true,
    data: {}
});
```

### File Sharing Helpers

1. `onFileReceived`
2. `getFileStats`
3. `onFileSent`

`RTCDataConnection` object will invoke `onFileReceived` method as soon as the entire file is successfully received.

`onFileStats` will be fired during file distribution. It will tell you how many items are remaining.

`onFileSent` will be fired after sending the entire file.

### Manage data connection styles or directions

You can manage whether you want to share as:

1. **one-to-one**
2. **one-to-many**
3. **many-to-many**

Only above **three directions** are supported in the moment. You can set these directions like this:

```javascript
rtcDataConnection.direction = ‘one-to-one';
```

You must set above line before calling: `rtcDataConnection.initDataConnection()`

### Example 1: Simplest Usage of RTCDataConnection / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCDataConnection/RTCDataConnection-Simple-Test.html)

```javascript
var rtcDataConnection = new RTCDataConnection({
    onmessage: function (message) {}
});
rtcDataConnection.initDataConnection();
```

### Example 2: Manually opening data connection on the participant's side / [Demo](https://googledrive.com/host/0B6GWd_dUUTT8RzVSRVU2MlIxcm8/RTCDataConnection/RTCDataConnection-Manual-Test.html)

```javascript
var rtcDataConnection = new RTCDataConnection({
    onNewConnection: function (user) {
        /* storing in memory; you can store in database! */
        window.user_info_in_memory = user;
    },
});

ManuallyJoinButton.onclick = function () {
    /* accessing window.user_info_in_memory object from memory or database */
    rtcDataConnection.connect({
        id: window.user_info_in_memory.id,
        session: window.user_info_in_memory.session
    });
}
```

### Explaining RTCDataConnection in details

This section is under construction.