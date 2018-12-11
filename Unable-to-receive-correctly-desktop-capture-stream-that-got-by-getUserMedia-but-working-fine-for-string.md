### I want to send one desktop captured stream from one to another browser that are connected.
My established connection is fine.

The stream(desktop capture stream using chrome extension) is working fine in local (i.e.)

`let videoElement = document.querySelector('video#local');`

`videoElement.srcObject = stream;`



But when I send it via:

**dataChannel.send(stream);** 

Then stream receives at another browser via 

channel.onmessage = function onmessage(event) { 

      // problem in event.data   

      // unable to get passed stream

      // event.data is "[object MediaStream]"  in string
}


### Note: This working correctly while passing string in dataChannel.send("Hello")


