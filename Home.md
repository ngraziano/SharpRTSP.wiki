Welcome to the SharpRTSP wiki!

This project was initially made as a proof of concept to test transformation of Unicast to Multicast RTSP Stream for interconnection of Closed-circuit television in 2011. The "Real" project was remade in JAVA + C++ on Linux.

I release this project with the MIT license because I think it can be useful to someone. I try some tool with it (Unit test, Contract...). But I do not have time to maintain it.

It can be used for private networks to forward commands from one source to another.

It has a RtspServer but it does not support adding authorization to streams which did not already have it, additionally if the source has authorization then the RtspServer will not be able to use a single stream for each different username and password because of the design of the Forwarder / Multiplexer.

It has a RtspClient which can connect to IP cameras and a sample to save H264 video (NAL units) to a file



To see a maintained RTSP C# project :
https://net7mma.codeplex.com/

For a more complete implementation (with Rtp and Rtcp) which can do everything this library can do plus more and is not bound by the aforementioned restrictions.

