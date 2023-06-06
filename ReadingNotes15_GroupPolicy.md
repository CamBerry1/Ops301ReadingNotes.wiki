## Why this topic relates to the module
Understanding how group policies work is a crucial piece of working with Active Directory for network administration control.
***
## Questions / Prompts
1. What role does Group Policy play in Windows Active Directory?
<br></br>
Group Policy allows an admin to make changes to many user's environments in one fell swoop, instead of going in and manually configuring each machine/account individually.
<br></br>
2. Name and describe different ways GPOs can benefit security.
<br></br>
* Group policies can prevent users from accessing crucial systems. You don't want Bob Jones in accounting to be able to reboot the domain server.
* Password control can also be set by group policies. A policy can be set to prompt all users in an OU or domain to reset their passwords at regular intervals.
* Updates and patches can be sent to individual machines via GP.
<br></br>
3. How can the acronym "LSDOU" help you figure out which policies are in effect?
<br></br>
The group policy at the uppermost layer will dicate the policies of each layer below it. For example, an OU group policy will override a local policy if there is a confliction.
<br></br>
***
## Things I want to know more about
* Nothing in particular right now. With more practice I'm sure I'll have more questions.