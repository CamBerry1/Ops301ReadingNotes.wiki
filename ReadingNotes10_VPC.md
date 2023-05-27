## Why this topic relates to the module
Using a VPC brings all of the concepts that we have been learning in 301 together. There's no way I would have understood half of the terminology and concepts 2 months ago.
***
## Questions / Prompts
1. How can one host within a VPC any services that need to be public?
<br></br>
My first instinct is set up a subnet within the VPC with a public gateway. 
<br></br>
2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
<br></br>
A small business may have a publicaly available website, hosted on the VPC in a small subnet. Anyone can visit that website. On the private end could be data that users are sending to the business through the website (eg signup forms, inquiries, personal data for purchasing/shipping). The business could also host all of their records on the private end of the VPC. The public subnet is essentially a DMZ.
<br></br>
3. What are the trade-offs of using a VPC vs traditional infrastructure?
<br></br>
A VPC offers less control over the infrastructure. While trusted VPS providers have their own security and IT teams in place to handle problems, your data is still going to a third party. A bigger corporation with stricter security standards may not even have the legal capability to use a third party for thier infrastructure. In that kind of case, spending the money for an on-site private cloud still offers the same scalability (albeit at a much higher price tag, both for inital setup and ongoing maintenance).
<br></br>
***
## Things I want to know more about
* How often VPCs are used in the real world vs traditional cloud hosting or private clouds