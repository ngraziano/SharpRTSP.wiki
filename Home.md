Welcome to the SharpRTSP wiki!

It is a good project which can be used for private networks to forward commands from one source to another.

It has a RtspServer but it does not support adding authorization to streams which did not already have it, additionally if the source has authorization then the RtspServer will not be able to use a single stream for each different username and password because of the design of the Forwarder / Multiplexer.

See
https://net7mma.codeplex.com/

For a more complete implementation (with Rtp and Rtcp) which can do everything this library can do plus more and is not bound by the aforementioned restrictions.

