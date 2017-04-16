Welcome to the RTA-Desktop-Screen-Sharing wiki!

Protocol Used : RTA

CODEC         : MJPEG Processor

Server        : red5

<br>
We have two projects here : 
1. rtaNetworking.Streaming
2. rtaVideoStreamer

rtaNetworking.Streaming is basically used as a library for rtaVideoStreamer.

<br>

# rtaVideoStreamer

Program.cs : 
This just initializes the form application in the main function.

Form1.cs : 
This is where the Windows Form Application is created. In the constructor, we give a linkLabel showing the  Environment Machine name. But this is not necessary since we can access the shared screen by giving the ip address of the server.

In **private void Form1_Load(object sender, EventArgs e)**, we create a server object which is an Image Streaming Server that is used from the library "rtaNetworking.Streaming".

**private void timer1_Tick(object sender, EventArgs e)** just keeps the client counts.

<br>

# rtaNetworking.Streaming

ImageStreamingServer.cs : 
**Screen.Snapshots(640,480,true)** is used to set the resolution and showing the cursor. It Uses an overloaded function Snapshots from the static class Screen which is a little below on this cs file.

The Interval is the delay (in ms) between each images to send. So frame rate is basically = 1000ms / Interval.
For now we are keeping this at 15fps.

The Start() and Stop() functions are used for thread starting and stopping.

**private void ServerThread(object state)** is the main thread of the server that serves all the new connections from clients.

**private void ClientThread(object client) : **  Each client connection will be served by this thread.







