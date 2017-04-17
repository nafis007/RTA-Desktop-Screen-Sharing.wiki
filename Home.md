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

# Program.cs : 
This just initializes the form application in the main function.

# Form1.cs : 
This is where the Windows Form Application is created. In the constructor, we give a linkLabel showing the  Environment Machine name. But this is not necessary since we can access the shared screen by giving the ip address of the server.

In **private void Form1_Load(object sender, EventArgs e)**, we create a server object which is an Image Streaming Server that is used from the library "rtaNetworking.Streaming".

**private void timer1_Tick(object sender, EventArgs e)** just keeps the client counts.

<br>

# rtaNetworking.Streaming

# ImageStreamingServer.cs : 
**Screen.Snapshots(640,480,true)** is used to set the resolution and showing the cursor. It Uses an overloaded function Snapshots from the static class Screen which is a little below on this cs file.

The Interval is the delay (in ms) between each images to send. So frame rate is basically = 1000ms / Interval.
For now we are keeping this at 15fps.

The Start() and Stop() functions are used for thread starting and stopping.

**private void ServerThread(object state)** is the main thread of the server that serves all the new connections from clients.

**private void ClientThread(object client) :**  Each client connection will be served by this thread. This is where we actually use the MjpegWriter object to write images as MJPEG from the ImageSource. We shall go the MjpegWriter very soon.

**Screen** static class deals with all the viewing functions and returning the images. 

<br>

# MjpegWriter.cs : 

Provides a stream writer that can be used to write images as MJPEG or (Motion JPEG) to any stream.

There are several overloaded write functions here, which are given below : 

````
        public void Write(Image image)
        {
            MemoryStream ms = BytesOf(image);
            this.Write(ms);
        }

        public void Write(MemoryStream imageStream)
        {

            StringBuilder sb = new StringBuilder();

            sb.AppendLine();
            sb.AppendLine(this.Boundary);
            sb.AppendLine("Content-Type: image/jpeg");
            sb.AppendLine("Content-Length: " + imageStream.Length.ToString());
            sb.AppendLine();
            System.Diagnostics.Debug.WriteLine("image stream size : " + imageStream.Length.ToString());
            Write(sb.ToString());
            imageStream.WriteTo(this.Stream);
            Write("\r\n");
            
            this.Stream.Flush();

        }

        private void Write(byte[] data)
        {
            this.Stream.Write(data, 0, data.Length);
        }

        private void Write(string text)
        {
            byte[] data = BytesOf(text);
            this.Stream.Write(data, 0, data.Length);
        }
````

<br>

# Running the project

First, we need to manually run the red5 server. It is just running the batch file in the red5-server directory.

Secondly, We have to run the solution of this project.

After that; pasting the server URL in any browser or client-player-textfield, and hitting enter or play button, we can see the server's screen.



