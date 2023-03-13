# **Introduction**

# **What is a Windows Domain and How does it affect my PC?**

Windows domains are typically used on large networks - corporate networks, school networks, and government networks. They aren't something you'll encounter at home unless you have a laptop provided by your employer or school.

A typical home computer is an isolated entity. You control the settings and user accounts on the computer. A computer joined to a domain is different - these settings are controlled on a domain controller.

# **What is a Domain?**

Windows domains provide network administrators with a way to manage a large number of PCs and control them from one place. One or more servers - known as domain controllers - have control over the domain and the computers on it.

> **Domain Controllers**
are servers that manage authentication and authorization in a Windows domain. They are responsible for managing user accounts, groups, and computer accounts within the domain.
Here are some examples of domain comtrollers: **Active Directory Domain Services (AD DS)**, **Samba**, **FreeIPA**, **Novell eDirectory** and **Oracle Directory Server**.

Domains are generally made up of computers on the same local network. However, computers joined to a domain can continue communicating with their domain controller over VPN or internet connection. This allows businesses and schools to remotely manage laptops they provide to their employees and students.

> **Domain Controllers**
-> In fact, the question it is important that it is possible the existence of multiple Domain Controllers, but the question is "Why multiple Domain Controllers?". This existence provides fault tolerance and the critical data is replicated between the DCs.




# **References**

1 - https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/
