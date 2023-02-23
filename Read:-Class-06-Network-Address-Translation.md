# **Introduction**
As we already know, every IP/capable device needs an IP address. With the proliferation of a small office, home office (SOHO) subnets, this would seem to imply that whenever a SOHO wants to install a LAN to connect multiple machins, a range of addresses would need to be allocated by the ISP to cover all the SOHO's IP devices (including phones, tablets, gaming devices, IP TVs, printers and more). If the subnet grew bigger, a larger block of addresses would have to be alocated. But what if the ISP had already allocated the contiguous portions of the SOHO network's current address range? And what typical homeowner wants to know how to manage IP addresses in the first place? Fortunately, there is a simpler approach to address allocation that has found increasingly widespread use in such scenarios: **Network Address Translation (NAT) [RFC 2663; RFC 3022]**.


# **How NAT works?**

![imagem](https://user-images.githubusercontent.com/110473841/220874319-057fff6e-6c8e-4b38-9546-e3965b041538.png)

The figure above shows the operation of a NAT -enabled router. The NAT -enabled router, residing in the home has an interface that is part of the home network on the right of that figure. Addressing within the home network is exactly as we have seen above. - all four interfaces in the home network have the same subnet address of 10.0.0.0/24. The address space 10.0.0.0/8 is one of the three portions of the IP address space that is reserved in **[RFC 1918]** for a **private network** or a **realm with private addresses**, such as the home network. A realm with private address refers to a network whose addresses only have meaning to devices within that network. To see why this is important, consider the fact that there are hundreds of thousands of home networks, many using the same space, 10.0.0.0/24. Devices within a given home network can send packets to each other using 10.0.0.0/24 addressing. However, packtes forwarded beyond the home network into the larger global internet clearly cannot use these addresses because there are hundreds of thousands of networks using this block of addresses. That is, the 10.0.0.0/24 addresses can only have meaning within the given home network. 

Here is when NAT enters.

The NAT -enabled router does not look like a router to the outside world. Instead the NAT router behaves to the ouside world as a single device with a single IP address. In the figure above, all traffic leaving the home router for the larger Internet has a source IP address of 138.76.29.7, and all the traffic entering the home router must have a destination address of 138.76.29.7. In essence, the NAT -enabled router is hiding the details of the home network from the outside world.

If all the datagrams arring at the NAT router from the WAN have the same destination IP address, then how does the router know the internal host to which it should forward a given datagram? The trick is to use a NAT translation table at the NAT router, and to include port numbers as well as IP addresses in the table entries.

Look to the figure above again. Suppose a user sitting in a home network behing host 10.0.0.1 requests a Web page on some Web server (port 80) with IP address 128.119.40.186. The host 10.0.0.1 assigns the (arbitrary) source port number 3345 and sends the datagram into the LAN. The NAT router receives the datagram, generates a new source port number 5001 gor the datagram, replaces the source IP address with its WAN-side IP address 138.76.29.7, and replaces the original source port number 3345 with the new source port number 5001. When generating a new source port number, the NAT router can select any source port number that is not currently in the NAT translation table. The Web server, blissfully unaware that the arriving datagram containing the HTTP request has benn manipulated by the NAT router, responds with a datagram  whose destination address is the IP address of the NAT router, and whose destination port number is 5001. When this datagram arrives at the NAT router, the router indexes the NAT translation table using the destination IP address and the destination port number to obtain the appropriate IP address (10.0.0.1) and the destination port number (3345) for the browser in the home network. The router then rewrites the datagram's destination address and the destination port number, and forwards the datagram into the home network.

Let's now see and understand the difference between different types of IP addresses based on the figure below.

![imagem](https://user-images.githubusercontent.com/110473841/220889779-38966697-c653-4917-b352-641e1c1afe54.png)

**NAT inside and outisde addresses** - Inside refers to the addresses which must be transalted. Outside refers to the addresses which are not incontrol of an organization.

**Inside local address** - An IP address that is assigned to a host on the inside (local) network. The address is probably not an IP address assigned by the service provider i.e, these are private IP addresses. This is the inside host seen from the inside network.

**Inside global address** - IP address that represents one or more inside local IP addresses to the outside world. This is the inside host as seen from the outside network.

**Outside local address** - This is the actual IP address of the destination host in the local network after translation.

**Outside global address** - This is the outside host as seen from the outside network. It is the IP address of the outside destination host before translation.

# **NAT Types**

> Static NAT

In this, a single unregistered (Private) IP address is mapped with a legally registered (public) IP address i.e, one-to-one mapping between local and global addresses. This is generally used for Web hosting. These are not used in organizations as there are many devices that will need Internet access and to provide Internet access, a public IP address is needed.

> Dynamic NAT

In this type of NAT, an unregistered IP address is translated into a registered (public) IP address from a pool of public addresses. If the IP address of the pool is not free, then the packet will be dropped as only a fixed number of private IP addresses can be translated to public addresses.

> Port Address Translation (PAT)

This is also known as NAT overload. In this, many local (private) IP addresses can be translated to a single registered IP address. Port numbers are used to distinguish the traffic i.e., which traffic belongs to which IP address.



