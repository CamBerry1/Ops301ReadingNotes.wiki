## Why this topic relates to the module
The number is IPv4 addresses is mathematically limited. Using and understanding how NAT works allows us to take our private IPs and configure a network to send out a global IP. This also helps in securing our local hosts by hiding the local (private) IP addresses on our networks.
***
## Questions / Prompts
1. What is the main purpose for implementing NAT on a network?
<br></br>
NAT will take a private IP address from a local host, and translate it into a public IP address that can access outside of the network. Devices on different networks can have the same IP addresses, and NAT converts those into distinct Global IP addresses in order for the devices (which are on different LANs) to be able to communicate with each other. This preserves the limited amount of IPv4 addresses mathematically available.
<br></br>
2. At what layer of the OSI does NAT happen?
<br></br>
Layer 3 (Network) because it is modifying the IP address in the packet's header.
<br></br>
3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
<br></br>
They are dropped and an ICMP host unreachable packet is sent to the destination.
<br></br>
4. What disadvantage does using NAT pose for routers?
<br></br>
Translation slows the data stream.
<br></br>
***
## Things I want to know more about
* PAT (port address translation
* Masking port numbers. Masking in general. I'm shaky on the topic.
* Who exactly is selling these global IP addresses