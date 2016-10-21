Welcome to the SharpRTSP wiki!

This project was initially made as a proof of concept to test transformation of Unicast to Multicast RTSP Stream for interconnection of Closed-circuit television in 2011. The "Real" project was remade in JAVA + C++ on Linux.

I release this project with the MIT license because I think it can be useful to someone. I try some tool with it (Unit test, Contract...). I do not have time to work on the project but contributions are welcome.

* It can be used for private networks to forward commands from one source to another.

* It has a RtspServer but it does not support adding authorization to streams which did not already have it, additionally if the source has authorization then the RtspServer will not be able to use a single stream for each different username and password because of the design of the Forwarder / Multiplexer.

* It has a RtspClient which can connect to IP cameras and a sample application which can connect with RTP over UTP (UDP mode) or RTP over RTSP (TCP mode), receive H264 video and save it to a .264 file



There is also another open source RTSP C# project :
https://net7mma.codeplex.com/
This has a more complete implementation (with Rtcp) and classes to read/write different file formats and to process RTP payloads. It may be of use to developers.
