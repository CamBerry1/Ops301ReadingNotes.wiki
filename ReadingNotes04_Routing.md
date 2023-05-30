## Why this topic relates to the module
We are working with VirtualBox a lot, which has the capability to mimic many different types of network settings, depending on intended use. Beyond that, it's a learning tool to see how different routing technologies work (NAT, port forwarding, etc.). Using these different adapters along with visual topologies strengthens understand of network concepts.
***
## Questions / Prompts
1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
<br></br>
"Not Attached"
<br></br>
2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from you physical local area network?
<br></br>
A "Bridged Adapter" uses the host machine's NIC for network connectivity. There is no additional routing or NAT between the VM and the external network, so the VM is fully accessible by the rest of the network as if it were another physical machine. VirtualBox has a built in driver to filter data sent through the host NIC in order to keep it seperate from data intended for the host machine.
<br></br>
3. What are the three options of promiscuous mode and what does each do?
<br></br>
* Deny : Traffic not intended for the VM's virtual network adapter is blocked (As read by the MAC address in the frame header)<br>
* Allow VMs : All traffic is hidden EXCEPT for that flowing to or from VMs<br>
* Allow All : No restrictions. All traffic is visible by the virtual network adapter.
<br></br>
4. What is Port Forwarding?
<br></br>
When traffic flows back through a router's NAT, the port number specifies which machine on a network that traffic is intended for, since all traffic coming to that router has a header with that router's public IP address. The traffic is able to be directed to it's intended destination behind the router according to port number.
<br></br>
***
## Things I want to know more about
* This whole thing. I'm leaving this tab open as a constant referral while working with VirtualBox.## Why this topic relates to the module

***
## Questions / Prompts
1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
<br></br>
"Not Attached"
<br></br>
2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from you physical local area network?
<br></br>
A "Bridged Adapter" uses the host machine's NIC for network connectivity. There is no additional routing or NAT between the VM and the external network, so the VM is fully accessible by the rest of the network as if it were another physical machine. VirtualBox has a built in driver to filter data sent through the host NIC in order to keep it seperate from data intended for the host machine.
<br></br>
3. What are the three options of promiscuous mode and what does each do?
<br></br>
* Deny : Traffic not intended for the VM's virtual network adapter is blocked (As read by the MAC address in the frame header)<br>
* Allow VMs : All traffic is hidden EXCEPT for that flowing to or from VMs<br>
* Allow All : No restrictions. All traffic is visible by the virtual network adapter.
<br></br>
4. What is Port Forwarding?
<br></br>
When traffic flows back through a router's NAT, the port number specifies which machine on a network that traffic is intended for, since all traffic coming to that router has a header with that router's public IP address. The traffic is able to be directed to it's intended destination behind the router according to port number.
<br></br>
***
## Things I want to know more about
* This whole thing. I'm leaving this tab open as a constant referral while working with VirtualBox.