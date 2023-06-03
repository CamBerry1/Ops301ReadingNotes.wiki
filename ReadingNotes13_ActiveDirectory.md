## Why this topic relates to the module
Active Directory is a powerful tool able to manage all users and machines on a network from a single point of access
***
## Questions / Prompts
1. What exactly is "Active Directory" and what are the key services it provides?
<br></br>
Active Directory is essentially a database of resources and objects in a network environment. It's main purpose is to make it easy for admins to manaage and control those resources.<br>Key Services include:<br>* User authentication and authorization<br>* Central directory for information on network resources<br>* Group policy management<br> Just to name a few.
<br></br>
2. What are the differences between a domain, forest, and tree in Active Directory?
<br></br>
They are parts of a hierarchy. The domain is the fundamental building block. It is a logical grouping of network resources and objects (eg users or devices). Each domain can be administered independently. A group of parent and child domains make a tree. Ther root domain is at the top of the hierarchy. Domains in a tree share a name (eg X.mydomain.com) with each X operating as an independent domain. 1 or more trees make up the forest. Each tree in the forest share a trust relationship, meaning that users in each domain has access to every other domain in the forest.
<br></br>
3. How can objects (e.g. users, devices) within a domain be grouped?
<br></br>The main one is security groups. Security groups make it easier to assign permissions to multiple users at once. For example, the finance department needs access to all financial records that the warehouse team shouldn't.<br>
[Groups in Active Directory](https://learn.microsoft.com/en-us/microsoft-365/admin/create-groups/compare-groups?view=o365-worldwide)
<br></br>
4. Explain the benefits of Active Directory, as you would to a family member.
<br></br>
It's a tool for the IT team to be able to work on everyone's computers from 1 place, instead of running around and managing each machine one at a time.
<br></br>
***
## Things I want to know more about
* Domains, trees, and forests. More specifically, I want more hands-on practice to be able to see the bigger picture on how useful the hierarchy is.