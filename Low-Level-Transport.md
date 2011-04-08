Tahrir's connection protocol is as follows.

Where nodes A and B are mutually trying to establish a connection, each is aware of the other's public key:

1. Both nodes send a packet containing a symmetric key encrypted with the other node's public key repeatedly.
1. When a node receives this packet, it is decrypted, and the symmetric key is used to encrypted an Introduce packet, this is then sent to the other node.  That node notes that inbound connectivity has been established.
1. When a node receives an introduce packet, it stops sending the symmetric key and determines that outbound connectivity has been established
1. When both inbound and outbound connectivity are established the node determines that the connection is established
1. All further packets are encrypted using the respective node's symmetric keys which have now been exchanged.

