* What is a Port Scanner and How Does it Work?
What is a port?
A port is a virtual location where networking communication starts and ends.

What does a port scanner send to a port to check the current status?
The port scanner sends a TCP or UDP network packet.
When a port scanner sends a request to connect, what are the three possible responses? Describe them.
Open, Accepted - the computer ask if there is anything it can do.
Closed, Not listening- the computer tells us that the port is in use and unavailable at this time. 
Filtered, Dropped, Blocked - the computer does not respond.

What is the difference between TCP and UDP?
UDP scans are slower than TCP scans.
UDP scans work best when you send a specific payload to the target. 
The advantages of the TCP connect scan is that a user does not need the same level of privileges to run as they do to run the Half-open scan.

*Common Ports
List and describe the ports used for the following:
Telnet TCp port 23
SSH uses TCP port 22
DNS uses UDP port 53
SMTP use TCP port 25 TLS encryption uses TCP 587
HTTP uses TCP port 80
HTTPS uses TCP port 443
RDP uses TCP port 3389
Ping does not use port