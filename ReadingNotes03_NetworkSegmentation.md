## Why this topic relates to the module

***
## Questions / Prompts
### CIDR Block Notation<br></br>
1. What is CIDR notation? a CIDR block?
<br></br>
CIDR notation quickly lets the reader know the range of IP addresses available. Ex. 10.0.0.0/8 means that only the first 8 bits do not change (the first octet; the 10 in the example above). This means that the 2nd 3rd and 4th octet have ranges from 0-255, giving us a total of 2^24 IP addresses to choose from. In this example the 'CIDR block' is 10.0.0.0/8
<br></br>
2. How many octets are found in an IPv4 address?
<br></br>
4; 255.255.255.255 <- each number represents 8 bits, 8 bits is an octet
<br></br>
3. Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
<br></br>
0-255
<br></br>
4. What does the final digit after the "/" represent in an IPv4 addres?
<br></br>
The number of bits masked and static
<br></br>
5. How many IP addresses are in the CIDR block 10.0.0.0/24
<br></br>
255
<br></br>
### Network Segmentation<br></br>
1. In your own words, describe network segmentation.
<br></br>
Network segmentation means to take a lerger network and break it down into smaller pieces. For example, in a large corporation (or maybe even in a small business), the accounting department doesn't need access to all of the same information as the shipping department. Both departments could be set up on their own networks, each connecting upwards to the larger net.
<br></br>
2. Network Segmentation isn't important as long as the network is using a well configured firewall. Do you agree? Why or why not?
<br></br>
Disagree. As per the article, and common sense, firewalls can become outdated. Segmenting a large network increases communication effiiency within each subnet. Keeping everything seperate ensures that if one piece fails, the others will continue functioning. Separation also means that attacks to a subnet won't necessarily expose the entire system. Beyond firewalls, communication speeds, failsafes, and attack mitigation, segementing a network also declutters the network topology, making easier the life of a network administrator.
<br></br>
3. What is a screened subnet?
<br></br>
External facing subnets are routed between 2 routers to a LAN. Starting from the host, the information is passed through the LAN router (internal router; 'choke' router), to a 'perimeter' network (border network; DMZ), and then through an external facing router (out into internet land). Setting up this type of security adds another layer for attackers to deal with to get to the LAN.
<br></br>
4. Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
<br></br>
Traditional physical security
<br></br>
***
## Things I want to know more about
* What does it mean when an octet is 'masked'?
