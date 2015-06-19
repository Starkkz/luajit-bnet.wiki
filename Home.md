Welcome to the luajit-bnet wiki!

<b>Classes</b>
<br>TTCPStream: Base class for the TCP stream objects
<br>TUDPStream: Base class for the UDP stream objects

<b>Functions</b>
<br><b>CountHostIPs</b>(<i>number</i> Host)
<br><b>Returns:</b> <i>number</i> The number of hosts that this address owns
<br>
<br><b>HostIp</b>(<i>number Index</i>)
<br><b>Returns:</b> <i>number</i> The IP address for the specified host.
<br>
<br><b>IntIP</b>(<i>string</i> IP)
<br><b>Returns:</b> <i>number</i> The IP address for the specified string.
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