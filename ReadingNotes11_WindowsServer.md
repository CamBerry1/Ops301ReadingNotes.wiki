## Why this topic relates to the module
Running dedicated servers is a crucial role as a network administrator. Using servers allows an easier way to control the network from a single point, instead of configuring endpoints one by one. Windows Server comes with many useful tools to manage large networks.
***
## Questions / Prompts
1. What is a server, and how is it different from a regular computer? How would you describe this difference to a friend who doesn't know much about computers?
<br></br>
A server is a machine dedicated to usually a single task, designed to be accessed by mulitple endpoints in the network. Tasks like DHCP services or SMB file handling or database storage would be handled by the server, freeing up computing power in any desktop attached to it. It's like the brain of the network, and all of the computers attached to it are various body parts. The brain tells your legs to move when you walk for example.
<br></br>
2. How does the way Windows Server receives updates differ from Windows Home and Pro?
<br></br>
While you might see updates on a Windows Home computer a few times per week, Windows Server uses what Microsoft calls LTSC (Long-Term Servicing Channel). Updates are pushed annually. This makes sense for a server that is by its very nature designed to run 24/7. You wouldn't want a server used by an organization to be down for updates multiple times per weeek.<br> [Windows Server release information](https://learn.microsoft.com/en-us/windows-server/get-started/windows-server-release-info)
<br></br>
3. Does Windows Server have different hardware requirements than Windows Home or Pro?
<br></br>
Servers require much more RAM and processing power due to their use of managing multiple connections. A server is desgined to do what a single desktop doesn't have the power to.
<br></br>
***
## Things I want to know more about
* MIcrosoft Active Directory. From things I'm reading, it seems that this is an extremely popular use for Windows Server 2016.