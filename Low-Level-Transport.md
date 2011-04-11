Tahrir's low level messaging operates over UDP.  It has the following features:

* Reliable sending of short (fits in a single UDP packet) and long (multiple UDP packets) is supported
* Packets look like random data
* Packets may be padded to thwart deep-packet-analysis, although this must occur above the TrNet level
* Upstream bandwidth usage is strictly limited

And has the following possible disadvantages:

* Tahrir packets may still be identifiable through stateful analysis of packet lengths and transmission patterns
* Tahrir packets may still be identifiable on the grounds that they don't look like anything else (ie. no form of steganography has been attempted at this time)

Tahrir's low-level messaging is primarily implemented by [UdpRemoteConnection.java](https://github.com/sanity/tahrir/blob/master/src/main/java/tahrir/io/net/udpV1/UdpRemoteConnection.java), through a UDP socket managed by [UdpNetworkInterface.java](https://github.com/sanity/tahrir/blob/master/src/main/java/tahrir/io/net/udpV1/UdpNetworkInterface.java).

