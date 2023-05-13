## Why this topic relates to the module
Now that I somewhat understand the purpose for NGINX, I have a slightly clearer view of the 'big picture' of how data can flow between a host and a client
***
## Questions / Prompts
1. What are some common cases for NGINX?
<br></br>
NGNIX is most commonly used for load balancing and as a reverse proxy. When using multiple servers running through a single domain but serperate ports, instead of asking users to sift through which port to use for a specific server, NGNIX listens on ports 80 and 443 and will grab the requested data to pass back off to the requesting host.
<br></br>
2. How does NGINX handle tasks that could slow down the web server?
<br></br>
NGINX can handle the SSL/TLS encryption or https encryption step of getting the data from your server to a requesting remote host. It can also serve as a cache, further lightering the load on your server. Using NGNIX for encryption/decryption lets your server merely handle the data passoff to the proxy.
<br></br>
3. Describe, as if to a non-technical friend how to actually pronounce "NGINX", and why an org might choose to use it.
<br></br>
Pronounced like a car engine, with an x on the end. Say a corporation owns a 10 story building, with different departments. When you walk in, you tell NGNIX where you want to go, and it directs you to the appropriate department. You as the user don't need to know which floor you're going to because NGINX does. In this case, the different departments are the various web servers that a domain holds, and the different floors are the port numbers that are used to get you there.
<br></br>
***
## Things I want to know more about
* More about different brands of reverse proxies and why NGINX stands above the rest