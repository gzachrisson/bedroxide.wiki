The Minecraft Bedrock edition is using the RakNet protocol with additional custom packet types.
Information about the protocol can be found in the resources below.

## Resources

- [Official (old) C++ RakNet reference implementation](https://github.com/facebookarchive/RakNet)
- [wiki.vg/Raknet_Protocol](https://wiki.vg/Raknet_Protocol)
- [wiki.vg/Bedrock_Protocol](https://wiki.vg/Bedrock_Protocol)
- [MiNET - C# Bedrock Server](https://github.com/NiclasOlofsson/MiNET/wiki)
- [NukkitX/Protocol - Bedrock Protocol library in Java](https://github.com/NukkitX/Protocol)
- [NukkitX/Network - RakNet library in Java](https://github.com/NukkitX/Network)
- [gophertunnel - Bedrock Protocol library in Go](https://github.com/Sandertv/gophertunnel)

## RakNet

### Datagram

<table>
  <tr>
    <th colspan="3">Field Name</th>
    <th>Field Type</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td rowspan="2">Datagram Header</td>
    <td colspan="2">Bitflags</td>
    <td>u8</td>
    <td>
      Bit 7: isValid (=1. Datagram, not offline data.)<br>
      Bit 6: isAck (=0)<br>
      Bit 5: isNack (=0)<br>
      Bit 4: isPacketPair (=0. Doesn't seem to be used anymore.)<br>
      Bit 3: isContinuousSend (=1 for the second datagram when sending multiple at a time. Used for sliding window congestion control.)<br>
      Bit 2: needsBAndAs (=1 if sliding window is in slow start. Receiver should add AS in ACKs after receiving needsBAndAs.)<br>
      Bit 1-0: Unused (=0)
    </td>
  </tr>
  <tr>
    <td colspan="2">Datagram number</td>
    <td>u24_le</td>
    <td>Used to lookup datagrams for ACKs</td>
  </tr>
  <tr>
    <td rowspan="10">Messages</td>
    <td colspan="2">Bitflags</td>
    <td>u8</td>
    <td>Bits 7-5: Reliability (see below)<br>Bit 4: hasSplitPacket (=1 if the message is part of a split packet)</td>
  </tr>
  <tr>
    <td colspan="2">Data bit length</td>
    <td>u16_be</td>
    <td></td>
  </tr>
  <tr>
    <td>Reliable</td>
    <td>Reliable message number</td>
    <td>u24_le</td>
    <td>Only if reliable. Used to prevent returning duplicated messages to the user.</td>
  </tr>
  <tr>
    <td>Sequence</td>
    <td>Sequencing Index</td>
    <td>u24_le</td>
    <td>Only if sequenced. Sequencing Index is reset to 0 when Ordering Index is incremented for the same channel.</td>
  </tr>
  <tr>
    <td rowspan="2">Order</td>
    <td>Ordering Index</td>
    <td>u24_le</td>
    <td rowspan="2">Only if ordered or sequenced. Used to reorder messages on the same channel. Ordering channel can be 0 to 31.</td>
  </tr>
  <tr>
    <td>Ordering channel</td>
    <td>u8</td>
  </tr>
  <tr>
    <td rowspan="3">Split packet</td>
    <td>Split packet count</td>
    <td>u32_be</td>
    <td rowspan="3">Only if hasSplitPacket=1 (message over MTU size).</td>
  </tr>
  <tr>
    <td>Split packet ID</td>
    <td>u16_be</td>
  </tr>
  <tr>
    <td>Split packet index</td>
    <td>u32_be</td>
  </tr>
  <tr>
    <td colspan="2">Data</td>
    <td>Ceil(Data bit length / 8) bytes</td>
    <td></td>
  </tr>
</table>

Reliability:
<table>
  <tr>
    <th>Number</th>
    <th>Meaning</th>
    <th>Comments</td>
  </tr>
  <tr>
    <td>0</td>
    <td>Unreliable</td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>Unreliable Sequenced</td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>Reliable</td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td>Reliable Ordered</td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td>Reliable Sequenced</td>
    <td></td>
  </tr>
  <tr>
    <td>5</td>
    <td>Unreliable (with ACK receipt)</td>
    <td>Not sent on the wire. 0 (Unreliable) is sent instead. See <code>ReliabilityLayer::WriteToBitStreamFromInternalPacket()</code> in <a href="https://github.com/facebookarchive/RakNet/blob/master/Source/ReliabilityLayer.cpp">ReliabilityLayer.cpp</a>.</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Reliable (with ACK receipt)</td>
    <td>Not sent on the wire. 2 (Reliable) sent instead.</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Reliable Ordered (with ACK receipt)</td>
    <td>Not sent on the wire. 3 (Reliable Ordered) sent instead.</td>
  </tr>
</table>

### Ack

<table>
  <tr>
    <th colspan="3">Field Name</th>
    <th>Field Type</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td rowspan="2">Datagram Header</td>
    <td colspan="2">Bitflags</td>
    <td>u8</td>
    <td>Bit 7: isValid (=1. Datagram, not offline data.)<br>Bit 6: isAck (=1)<br>Bit 5: hasBAndAS (=0/1. Set to 1 if the remote peer has sent a datagram with needsBAndAS.)<br>Bit 4-0: Unused (=0)</td>
  </tr>
  <tr>
    <td colspan="2">AS</td>
    <td>float_be</td>
    <td>Only if hasBAndAS=1. Data arrival rate.</td>
  </tr>
  <tr>
    <td colspan="3">Range count</td>
    <td>u16_be</td>
    <td>Number of ranges below.</td>
  </tr>
  <tr>
    <td rowspan="3">Range</td>
    <td colspan="2">Max equal to min?</td>
    <td>u8</td>
    <td>0=no, 1=yes</td>
  </tr>
  <tr>
    <td colspan="2">Min Index</td>
    <td>u24_le</td>
    <td>Datagram number.</td>
  </tr>
  <tr>
    <td colspan="2">Max Index</td>
    <td>u24_le</td>
    <td>Only if "Max equal to min"=no. Datagram number.</td>
  </tr>
</table>

### Nack

<table>
  <tr>
    <th colspan="3">Field Name</th>
    <th>Field Type</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>Datagram Header</td>
    <td colspan="2">Bitflags</td>
    <td>u8</td>
    <td>Bit 7: isValid (=1. Datagram, not offline data.)<br>Bit 6: isAck (=0)<br>Bit 5: isNack (=1)<br>Bit 4-0: Unused (=0)</td>
  </tr>
  <tr>
    <td colspan="3">Range count</td>
    <td>u16_be</td>
    <td>Number of ranges below.</td>
  </tr>
  <tr>
    <td rowspan="3">Range</td>
    <td colspan="2">Max equal to min?</td>
    <td>u8</td>
    <td>0=no, 1=yes</td>
  </tr>
  <tr>
    <td colspan="2">Min Index</td>
    <td>u24_le</td>
    <td>Datagram number.</td>
  </tr>
  <tr>
    <td colspan="2">Max Index</td>
    <td>u24_le</td>
    <td>Only if "Max equal to min"=no. Datagram number.</td>
  </tr>
</table>

## Bedrock protocol

### Data types

<table>
  <tr>
    <th>Data type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>Varint</td>
    <td>A variable sized integer encoded as a byte stream with 7-bits being used in each byte for the data. The highest bit in each byte is 1 if there are more bytes and 0 if it is the last byte. The lowest significant bits are sent first.</td>
    <td>Binary data bytes:<br>
      <b>1</b>0011011<br>
      <b>1</b>0110111<br>
      <b>0</b>1011101<br>
      <br>
      Resulting number:<br>
      1011101&nbsp;0110111&nbsp;0011011&nbsp;=<br>
      0001&nbsp;0111&nbsp;0101&nbsp;1011&nbsp;1001&nbsp;1011&nbsp;=<br>
      0x175B9B = 1530779 dec
  </tr>
</table>

### RakNet data
The data received from/sent to RakNet looks like this:

<table>
  <tr>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>Message ID</td>
    <td>u8</td>
    <td>Has the value 0xfe.</td>
  </tr>
  <tr>
    <td>Payload</td>
    <td>Deflate encoded byte stream</td>
    <td>The payload consists of one or more Bedrock packets.</td>
  </tr>
</table>

### Bedrock packet

<table>
  <tr>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>Length</td>
    <td>Varint</td>
    <td>The length in bytes of the packet including the ID below.</td>
  </tr>
  <tr>
    <td>Packet ID</td>
    <td>Varint</td>
    <td>The packet ID:<br>
      0x01: Login<br>
      ...
    </td>
  </tr>
  <tr>
    <td>Packet payload</td>
    <td>Packet specific</td>
    <td>Contains the actual data of the Bedrock packet. See information about the individual packets for more information.</td>
  </tr>
</table>

### Packets

In the sections below you find information about the Bedrock Packet payload for each packet type.

#### 0x01 - Login

<table>
  <tr>
    <th colspan="2">Field Name</th>
    <th>Field Type</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td colspan="2">Protocol version</td>
    <td>i32_be (signed?)</td>
    <td>The Bedrock protocol version. For example "503" dec.</td>
  </tr>
  <tr>
    <td colspan="2">Payload length</td>
    <td>VarInt (u32)</td>
    <td>The length of the Payload in bytes.</td>
  </tr>
  <tr>
    <td rowspan="4">Payload</td>
    <td>Certificate chain length</td>
    <td>i32_le (u32??)</td>
    <td>The length of the certificate chain data.</td>
  </tr>
  <tr>
    <td>Certificate chain</td>
    <td>JSON</td>
    <td>UTF8 encoded JSON object with array of JSON Web Tokens in the "chain" field:<br>
      <pre>{"chain":["eyJhbGciO...RxZU","eyJ.."]}</pre>
    </td>
  </tr>
  <tr>
    <td>Skin data length</td>
    <td>i32_le (u32??)</td>
    <td>The length of the skin data.</td>
  </tr>
  <tr>
    <td>Skin data</td>
    <td><a href="https://jwt.io/">JWT</a></td>
    <td>UTF8 encoded JWT (JSON Web Token).<br>
      <pre>eyJhbGciOiJFUzM4NCIsIng1dSI6Ik1I...</pre>
    </td>
  </tr>
</table>

### Cipher
In Bedrock 1.16.220 the cipher algorithm was changed to AESGCM256 for UDP stream.
See the [release notes](https://feedback.minecraft.net/hc/en-us/articles/360059426071-Minecraft-1-16-220-Bedrock-).