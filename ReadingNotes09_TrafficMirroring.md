## Why this topic relates to the module
Traffic monitoring seems pretty important in the context of cybersecurity. It's pretty nice to know what's going on and be able to interpret the data.
***
## Questions / Prompts
1. What are the differences between SPAN and TAP?
<br></br>
A SPAN (Switch Port Analyzer) is an embedded function within a switch. It can be configured to copy all packet data and send it out through an unused port to be captured by a monitoring device such as an IDS (Intrusion Detection System).<br>A TAP (Terminal Access Point (also called Test Access Point, Test Access Port. Seems like no one can agree on the name)) is a secondary physical device that captures and copies ALL packets sent through it.
<br></br>
2. What types of network devices can support network traffic mirroring?
<br></br>
A TAP can be used between any and all network devices. The only thing it can't see is intraswitch communications. But anywhere a network cable is used, physically or logically, a TAP can be inserted to mirror packets moving through it for analysis.
<br></br>
3. How can network traffic mirroring be used for network security?
<br></br>
On any given day we can use packet traffic information to create a baseline of traffic flowing through a network. It may be helpful to do this multiple time in order to put together a truer baseline. Any deviation from this baseline could indicate a malicious entity. Sudden broadcast storms or DDoS attacks would be ore obvious and (as far as my understanding so far) easier to trace back to their source.
<br></br>
4. Are there any legal or ethical considerations when using network traffic mirroring?
<br></br>
It depends on the intent. A lack of physical security to a system could lead to a malicious player installing a TAP onto a network and gaining access to the network activity. On the other hand, mirroring is an extremely valuable tool for a systems admin to see what is happening on a network real-time in order to watch for threats and technological issues.
<br></br>
***
## Things I want to know more about
* What is the most accepted nomenclature for TAP. I see Terminal Access Point, Test Access Port, Traffic Access Point. Took a minute to sort through.