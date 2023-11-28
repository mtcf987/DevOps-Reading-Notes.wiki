## Why this topic matters:
#### Port Scanner
* If you need to identify vulnerable points in a network, a port scanner can help provide information regarding this security measure.
#### Common Ports
* An IT professional needs to know the various kinds of ports due to their functions and support the level of traffic the network encounters.
### Reading(s):
1. https://www.varonis.com/blog/port-scanning-techniques/
1. https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/

### Additional Resources:
1. https://www.youtube.com/watch?v=BHESuhyrGg4
1. https://www.youtube.com/watch?v=g2fT-g9PX9o

### Questions and Responses:
#### Port Scanner
1. What is a port? Describe it with an analogy that would help a family member understand.
* As per the reading, please refer to the following for a definition and example; "A port is a virtual location where networking communication starts and ends (in a nutshell). For a more in-depth explanation, we need to establish a little background information. There are two kinds of network ports on each computer (65,536 of each for a total of 131,082 network ports): TCP and UDP," (varonis.com" refer to the link listed above for the exact article).
2. What does a port scanner send to a port to check the current status?
* The port scanner send a network request to connect to a specified TCP or UDP port and records the response. A packet of network data is sent to check the current status of a the network.
3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
* The following are the 3 (three) possible responses listed in the article:
> * Open, Accepted: The computer responds and asks if there is anything it can do for you.
> * Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
> * Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.
4. What is the difference between TCP and UDP?
* The TCP CONNECT scan completes the entire TCP connect. The UDP is slower than the TCP scan. The UDP is great if you want to send something specific, like a DNS request, for instance.

#### Common Ports
1. List and describe the ports used for the following:
* Telnet: Used for remote access to computers; not the most secure if at all.
* SSH: This is a secure protocol and can be used for remote access; Secure Shell.
* DNS: Used for translating domain names into IP addresses and used with UDP and TCP; Domain Name System.
* SMTP: Referred as a Simple Mail Transfer Protocol, this is used for sending emails.
* HTTP: This is known as the foundation for data correspondence and communication world wide; Hypertext Transfer Protocol.
* HTTPS: This port is the *secure* version of aforementioned port and protects data transferred between server and client.
* RDP: Remote Desktop Protocol was developed by Microsoft which needs a network connection to interface with another computer.
* Ping: This port is used to as a means of testing how reachable a host is on an IP network.


## Things I would like to learn more about:

1. Port Forwarding
