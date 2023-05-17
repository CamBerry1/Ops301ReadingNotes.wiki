## Why this topic relates to the module
Security is at the core of everything we're studying. RADIUS is a prevalent method of cybersecurity used by many many large online spaces.
***
## Questions / Prompts
### Computer Network - AAA (Authentication, Authorization, Accounting)
<br>
1. Explain each of the 3 A's as you would to a non-technical family member. Use an analogy or a story.
<br></br>
Authentication, Authorization, and Accounting. Say you're taking a plane trip somewhere. You show your ID to security to verify that it's you (authentication), you have a boarding pass that says which plane that you can board (authorization), and your trip is logged by the airline (acccounting).<br>The same steps happen when say, you log into your Google account. You put in your username and password, and are allowed only to access certain areas with that credential (eg. your email or your Google docs). Google then keeps a record of what you've done during that session.
<br></br>
2. What should the administrator do if the ACS server fails to authenticate a user during AAA inmplementation?
<br></br>
Add the user to the user database.
<br></br>
3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
<br></br>
The Network Access Server is accessed by the user first, which then sends an authentication request to the Access Control Server.<br></br>

[Diagram Link](https://drive.google.com/file/d/1obeHJyTg2ynLJRQ48n4SXUODj_iD5Uht/view?usp=sharing)
<br></br>
### RADIUS Concepts
<br>
1. What are the benefits of using RADIUS for authentication and authorization?
<br></br>
RADIUS secures a network by using a seperate server to authenticate users. By using this seperate server, a user can supply credentials from anywhere (the 'Remote Access' bit) and before conecting to the network, the RADIUS server is notified and authenticates access.
<br></br>
2. What is RADIUS and what does it stand for?
<br></br>
Remote Access Dial In User Service. It adds a layer of security by utilizing a RADIUS server to authenticate and authorize a user before allowing access to a network.
<br></br>
3. Research: What encryption algorithms does RADIUS use?
<br></br>
PAP (Password Authentication Protocol) and CHAP (Challenge Handshake Authentication Protocol). PAP is less secure because the user's credentials are passed along unencrypted, leaving them vulnerable to replay attacks, while CHAP utilizes the encrypted 'three-way handshake' to authenticate.

***

## Things I want to know more about
Literally everything. There's so much.