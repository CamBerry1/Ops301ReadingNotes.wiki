## Why this topic relates to the module
Fundamental networking infrastructure
***
## Questions / Prompts
1. What is a port? Describe it with an analogy that would help a family member understand.
<br></br>
A network port is a specific number used to identify which protocol or service is being forwarded. It's akin to an apartment building. The building is the computer, and each apartment is a specific port. The tenants each have a port number (apartment) assigned to them based on need. Each tenant is only granted access to the port they are assigned to. (eg. FTP can only access apartment 20)
<br></br>
2. What does a port scanner send to a port to check the current status?
<br></br>
A TCP or USP packet
<br></br>
3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
<br></br>
* Open, Accepted : The port is open and the computer is actively accepting connections
* Closed, Not Listening: The port is closed or in use and unavailable; there is no service being used on that port
* Filtered, Dropped, Blocked: No response; the port is blocked/unavailable; packets did not reach their target destination; usually means they were filtered or blocked by a firewall<br></br>
https://www.avast.com/business/resources/what-is-port-scanning#mac
<br></br>
4. What is the difference between TCP and UDP?
<br></br>
TCP (Transmission Control Protocol) is the 3-way handshake. The host sends a request, the remote sees this request and sends an ASK back, and the host responds with another ACK to verify and establish a connection.
UDP (User Datagram Protocol) is a one way signal that does not require a connection. Faster, but less reliable because the host has no way to know if every packet has reached it's target.
<br></br>
### List and describe the ports used for the following:
* Telnet: Port 23: Allows for remote access to the command-line interface of a remote device
* SSH (Secure Shell): Port 22: Similar to Telnet, but with increased security by encrypting all data sent between the two devices
* DNS (Domain Name System): Port 53: Translates readable domain names (eg www.google.com) into IP addresses that can be read by the computer (eg 8.8.8.8)
* SMTP (Simple Mail Transfer Protocol): Port 25: Sends email between servers; vulnerable to spoofing and spam
* HTTP (Hypertext Transfer Protocol): Port 80: Transfers data over the internet; TCP, 'stateless' protocol (each request/response independent of previous requests/responses)
* HTTPS (Hypertext Transfer Protocol Secure): Port 443: Secure version of HTTP; uses SSL/TLS encryption to protect data being sent over the network
* RDP (Remote Desktop Protocol): Port 3389: Used for remote access to a Windows OS based computer
* Ping: No port used; ICMP (Internet Control Message Protocol) which sends a packet directly to an IP address and measures the response
***
## Things I want to know more about
FIN/URG/PSH flags<br>
SSL/TLS
***
## Notes
RST (reset) response from a syn req is an closed port on a live computer
