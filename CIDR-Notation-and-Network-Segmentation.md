**What is CIDR notation?**

    CIDR, known as Classless Interdomain Routing, generalizes the notion of subnet addressing. As with subnet addressing, the 32-bit IP address is divided into 4 octects + '/' + decimal number between 0 and 32, which represents the number of bits that are represent the network portion, and often referred to as the prefix (network prefix) of the address.
    An organization is typically assigned a block of contiguous addresses, that is, a range of addresses with a common prefix. In this case, the IP addresses of devices within the organization will share the common prefix.  That is, when a router outside the organization forwards a datagram whose
destination address is inside the organization, only the leading x bits of the address need be considered. This considerably reduces the size of the forwarding table in these routers, since a single entry of the form a.b.c.d/x will be sufficient to forward packets to any destination within the organization.
    The remaining 32-x bits of an address can be thought of as distinguishing among the devices within the organization, all of which have the same network prefix.  These are the bits that will be considered when forwarding packets at routers within the organization.
    Besides the assigned block, that block can be subnetted, for example, a.b.c.d/24.
    Before CIDR was adopted, the network portions of an IP address were constrained to be 8, 16, or 24 bits in length, an addressing scheme known as classful addressing, since subnets with 8-, 16-, and 24-bit subnet addresses were known as class A, b, and C networks, respectively. However, with the growth of the number of the organizations the classful addressing is not scalable.
    The example below shows a command that disable the default feature of Cisco IOS (Internetwork Operating System). 

![imagem](https://user-images.githubusercontent.com/110473841/219132632-768f62da-cc4a-475e-8f58-d3c16cd0247d.png)


**What is Network Segmentation?**





