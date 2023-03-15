# **Introduction**

# **What is Group Policy (GPO) and What role does it play in Data Security?**

A Group Policy is a feature of Windows that facilitates a wide variety of advanced settings that network administrators can use to control the working environment of users and computer accounts in AD. It essencially provides a centralized place for administrators to manage and configure OS, applications and user's settings. When used correctly, can enable you to increase the security of user's computers and help defend against both insider threats and external attacks.

# **What is a Group Policy Object (GPO)?**

A Group Policy Object is a group of settings that are created using the Microsoft Management Control (MMC) Group Policy Editor. GPOs can be associated with single or numerous Active Directory containers, including sites, domains, or organizational units (OUs). The MMC allows users to create GPOs that define registry-based policies, security options, software installation, and much more.

# **How are Group Policy Objects processed?**

The order in which GPOs are processed affects what settings are applied to the computer and user. The order that GPOs are processed is known as LSDOU, which stands for local, site, domains, and organizational unit.

# **Should you use Group Policy?**

GPOs, for example, can help you implement a policy of least privilege where your users only have the permissions they require to do their job. They can do this through disabling Local Administrator rights globally in your network and grating admin privilieges to individuals or groups based on their roles.

Group Policies can be used in numerous ways to bolster security, including disabling outdated protocols, preventing users from making certain changes and more.

# **The benefits of Group Policy for data security**

* **Password Policy.** Many organizations are operating with relaxed password policies, with many users often having passwords set to never expire. Passwords that aren't regularly rotated, are too simple or use common passphrases are at risk of being hacked through brute force. GPOs can be used to establish password lenght, complexity and other requirements.

* **Systems Management.** GPOs can be used to simplify tasks that are at best mundane and at worst critically time-consuming. You can save yourself hours and hours of time configuring the environment of new users and computers joining your domain by using GPOs to apply a standardized, universal one.

* **Health Checking.** GPOs can be used to deploy software updates and system patches to ensure your environment is healthy and up-to-date against the latest security threats.

# **Wireless Standards**

When we talk about a wireless network, we're often talking about one that is the IEEE LAN/MAN Standard from the 802.11 Standard Commitee. This commitee is in charge of maintaining all of the standards for wireless communication on our local area networks, and they create new versions of these all the time. If you see the trademark that says Wi-Fi, we are referring specifically to these 802.11 standards, and the Wi-Fi Alliance is a group that handles the interoperability testing for all of the devices that need to connect to an 802.11 network.

> **History of 802.11**
> * In 802.11 (1997) supported 1Mbps and 2Mbps data range; limited output power of 1 Watt in USA; used the 2.4GHz radio frequency 
> * In 802.11b (1999) additional rates of 5.5 and 11 Mbps; compatible with old standards

# **References**

1 - https://www.professormesser.com/network-plus/n10-008/n10-008-video/wireless-standards-n10-008/

