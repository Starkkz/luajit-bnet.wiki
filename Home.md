Welcome to the luajit-bnet wiki!

<b>Classes</b>
<br>TTCPStream: Base class for the TCP stream objects
<br>TUDPStream: Base class for the UDP stream objects

<b>Functions</b>
<br><b>CountHostIPs</b>(<i>number</i> Host)
<br><b>Returns:</b> <i>number</i> The number of hosts that this address owns
<br>
<br><b>HostIp</b>(<i>number Index</i>)
<br><b>Returns:</b> <i>[number]</i> The IP address for the specified host.
<br>
<br><b>IntIP</b>(<i>string</i> IP)
<br><b>Returns:</b> <i>[number]</i> The IP address for the specified string.
<br>
<br><b>StringIP</b>(<i>number</i> IP)
<br><b>Returns:</b> <i>[string]</i> The IP address for the specified number.
<br>
<br><b>ReadAvail</b>(<i>stream</i> Stream)
<br><b>Returns:</b> <i>[number]</i> How many bytes are available to be read from this stream
<br>
<br><b>CreateUDPStream</b>(<i>number</i> Port)
<br><b>Returns:</b> <i>[TUDPStream]</i> A new UDP stream socket
<br>
<br><b>CloseUDPStream</b>(<i>TUDPStream</i> Stream)
<br><b>Description:</b> Closes a UDP stream socket
<br>
<br><b>RecvUDPMsg</b>(<i>TUDPStream</i> Stream)
<br><b>Description:</b> Receives a UDP message from a UDP socket
<br><b>Returns:</b> <i>[boolean]</i> true/false if the socket received a message
<br>
<br><b>SendUDPMsg</b>(<i>TUDPStream</i> Stream, <i>string</i> IP, <i>number</i> Port)
<br><b>Description:</b> Sends a UDP message to another UDP socket
<br><b>Returns:</b> <i>[boolean]</i> true/false if the message was sent
<br>
<br><b>UDPMsgIP</b>(<i>TUDPStream</i> Stream)
<br><b>Returns:</b> <i>[string]</i> The source IP of the received message
<br>
<br><b>UDPMsgPort</b>(<i>TUDPStream</i> Stream)
<br><b>Returns:</b> <i>[number]</i> The source port of the received message
<br>
<br><b>UDPStreamIP</b>(<i>TUDPStream</i> Stream)
<br><b>Returns:</b> <i>[string]</i> The local IP of a UDP socket
<br>
<br><b>UDPStreamPort</b>(<i>TUDPStream</i> Stream)
<br><b>Returns:</b> <i>[number]</i> The local port of a UDP socket
<br>
<br><b>UDPTimeouts</b>(<i>number</i> Recv)
<br><b>Description:</b> Sets the UDP receive timeout
<br>
<br><b>TCPStreamConnected</b>(<i>TTCPStream</i> Stream)
<br><b>Returns:</b> <i>[boolean]</i> True/false if the TCP stream is connected or not
<br>
<br><b>OpenTCPStream</b>(<i>string</i> IP, <i>number</i> Port[, <i>number</i> LocalPort])
<br><b>Returns:</b> <i>[TTCPStream]</i> Connects a TCP socket to the specified address
<br>
<br><b>CloseTCPStream</b>(<i>TTCPStream</i> Stream)
<br><b>Description:</b> Closes a TCP socket
<br>
<br><b>AcceptTCPStream</b>(<i>TTCPStream</i> Stream)
<br><b>Returns:</b> <i>[TTCPStream]</i> The socket of a TCP client that connected to a TCP server.
<br>
<br><b>TCPStreamIP</b>(<i>TTCPStream</i> Stream)
<br><b>Returns:</b> <i>[string]</i> The IP address of the TCP stream
<br>
<br><b>TCPStreamPort</b>(<i>TTCPStream</i> Stream)
<br><b>Returns:</b> <i>[number]</i> The port of the TCP stream
<br>
<br><b>TCPTimeouts</b>(<i>number</i> Read, <i>number</i> Accept)
<br><b>Description:</b> Sets the read and accept timeout of all the TCP streams