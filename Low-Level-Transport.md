Tahrir's low level messaging operates over UDP.  It has the following features:

* Reliable sending of short (fits in a single UDP packet) and long (multiple UDP packets) is supported
* Packets look like random data, and are encrypted from the first byte to the last
* Packets may be padded to thwart deep-packet-analysis, although this must occur above the TrNet level
* Upstream bandwidth usage is strictly limited

And has the following possible disadvantages:

* Tahrir packets may still be identifiable through stateful analysis of packet lengths and transmission patterns
* Tahrir packets may still be identifiable on the grounds that they don't look like anything else (ie. no form of steganography has been attempted at this time)

Tahrir's low-level messaging is primarily implemented by [UdpRemoteConnection.java](https://github.com/sanity/tahrir/blob/master/src/main/java/tahrir/io/net/udpV1/UdpRemoteConnection.java), through a UDP socket managed by [UdpNetworkInterface.java](https://github.com/sanity/tahrir/blob/master/src/main/java/tahrir/io/net/udpV1/UdpNetworkInterface.java).

### Packet format

Packets are formatted as follows:

[Optional:Symmetric key encrypted with recipient's public key][Payload encrypted with symmetric key]

The optional encrypted symmetric key is only sent until a valid ACK message is received from the recipient, at which point it is assumed that the recipient is already aware of the symmetric key.

### Reliable transmission

Packets are resent several times if an ACK is not received.

### Long packets

Data which doesn't fit in a single UDP packet is broken up and sent in several packets, each of which uses the above reliable transmission mechanism.