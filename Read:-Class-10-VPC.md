# **Introduction**

Here, in this **Read** it will be addressed the concepts of Virtual Private Cloud, Private Cloud and Public Cloud.

# **What is a virtual private cloud (VPC) ?**

A virtual private cloud (VPC) is a secure, isolated private cloud hosted within a public cloud. VPC customers can run code, store data, host websites, and do anything else they could do in an ordinary private cloud, but the private cloud is hosted remotely by a public cloud provider. VPCs combine the scalability and convenience of public cloud computing with the data isolation of private cloud computing.

# **What is a public cloud? What is a private cloud?**

A public cloud is a shared cloud infrastructure. Multiple customers of the cloud vendor access that same infrastructure, although their data is not shared - just like every person in a restaurant orders from the same kitchen, but they get different dishes. Public cloud service providers include AWS, Google Cloud Platform, and Microsoft Azure, among others.

A private cloud, however, is a single-tenant. A private cloud is a cloud service that is exclusively offered to one organization.

# **How is a VPC isolated within a public cloud ?**

A VPC isolates computing resources from other computing resources available in the public cloud. The key technologies for isolating a VPC from the rest of the public cloud are:

> **Subnets**

A subnet is a range of IP addresses within a network that are reserved so that they're not available to everyone within the network, essencialy dividing part of the network for private use. In a VPC these are private IP addresses that are not accessible via the public Internet, unlike typical IP addresses, which are publicity visible.

> **VLAN**

A LAN is a local area network, or a group of computing devices that are all connected to each other without the use of the Internet. A VLAN is a virtual LAN. Like subnet, a VLAN is a way of partitioning a network, but the partitioning takes place at a different layer within the OSI model.

> **VPN**

A virtual private network (VPN) uses encrytion to create a private network over the top of the public network. VPN traffic passes through publicly shared Internet infrastructure - routers, switches, etc.. - but the traffic is scrambled and not visible to anyone.

The VPC customer connects via VPN to their VPC, so that data passing into and out of the VPC is not visible to other public cloud users.


# **REFERENCES**

1 - https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/