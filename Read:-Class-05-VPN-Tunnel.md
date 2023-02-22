# **Introduction**

# ** Network-Layer Security: IPsec and Virtual Private Networks**

The IP security protocol, more commonly known as IPsec, provides security at the network layer. IPsec secures IP datagrams between any two network-layer entities, including hosts and routers. As it will soon describe, many institutions (corporations, government branches, non-profit organizations, and so
on) use IPsec to create virtual private networks (VPNs) that run over the public Internet.


Before getting into the specifics of IPsec, let’s step back and consider what it means to provide confidentiality at the network layer. With network-layer confidentiality between a pair of network entities (for example, between two routers, between two hosts, or between a router and a host), the sending
entity encrypts the payloads of all the datagrams it sends to the receiving entity. The encrypted payload could be a TCP segment, a UDP segment, an ICMP message, and so on. If such a network-layer service were in place, all data sent from one entity to the other—including e-mail, Web pages, TCP
handshake messages, and management messages (such as ICMP and SNMP)—would be hidden from any third party that might be sniffing the network. For this reason, network-layer security is said to provide “blanket coverage.”

In addition to confidentiality, a network-layer security protocol could potentially provide other security services. For example, it could provide source authentication, so that the receiving entity can verify the source of the secured datagram. A network-layer security protocol could provide data integrity, so that the receiving entity can check for any tampering of the datagram that may have occurred while the datagram was in transit. A network-layer security service could also provide replay-attack prevention, meaning that Bob could detect any duplicate datagrams that an attacker might insert. We will soon see
that IPsec indeed provides mechanisms for all these security services, that is, for confidentiality, source authentication, data integrity, and replay-attack prevention.


# **IPsec and Virtual Private Networks (VPNs)**

An institution that extends over multiple geographical regions often desires its own IP network, so that its hosts and servers can send data to each other in a secure and confidential manner. To achieve this goal, the institution could actually deploy a stand-alone physical network—including routers, links, and a DNS infrastructure—that is completely separate from the public Internet. Such a disjoint network, dedicated to a particular institution, is called a **private network**. Not surprisingly, a private network can be very costly, as the institution needs to purchase, install, and maintain its own physical network infrastructure.

Instead of deploying and maintaining a private network, many institutions today create VPNs over the existing public Internet. With a VPN, the institution’s inter-office traffic is sent over the public Internet rather than over a physically independent network. But to provide confidentiality, the inter-office traffic is encrypted before it enters the public Internet. A simple example of a VPN is shown in Figure 8.27. Here
the institution consists of a headquarters, a branch office, and traveling salespersons that typically access the Internet from their hotel rooms. (There is only one salesperson shown in the figure.) In this VPN, whenever two hosts within headquarters send IP datagrams to each other or whenever two hosts
within the branch office want to communicate, they use good-old vanilla IPv4 (that is, without IPsec services). However, when two of the institution’s hosts


![imagem](https://user-images.githubusercontent.com/110473841/220441637-8901c7d2-1abf-47c7-a7b4-18802b2d1233.png)


communicate over a path that traverses the public Internet, the traffic is encrypted before it enters the Internet. To get a feel for how a VPN works, let’s walk through a simple example in the context of the figure above. When a host in headquarters sends an IP datagram to a salesperson in a hotel, the gateway router in headquarters converts the vanilla IPv4 datagram into an IPsec datagram and then forwards this IPsec datagram into the Internet. This IPsec datagram actually has a traditional IPv4 header, so that the routers in the public Internet process the datagram as if it were an ordinary IPv4 datagram—to them, the datagram is a perfectly ordinary datagram. But, as shown the Figure above, the payload of the IPsec datagram includes an IPsec header, which is used for IPsec processing; furthermore, the payload of the IPsec datagram is encrypted. When the IPsec datagram arrives at the salesperson’s laptop, the OS in the laptop decrypts the payload (and provides other security services, such as verifying data integrity) and passes the unencrypted payload to the upper-layer protocol (for example, to TCP or UDP).

I have just give a high-level overview of how an institution can employ IPsec to create a VPN.

**From the next section I will base myself on the explanation and images I heard from Professor Messer in order to make a summary and focus on the points that I consider most important.**

# **VPNs**

Normally, you would be connecting to a VPN concentrator. This might be something integrated into a firewall, or might be a standalone device specifically designed for VPNs.

There are many ways to implement a VPN. You could use specialized hardware, or you could have a software-based VPN that's using an existing server. This is usually integrated with software that's running in the client device.

# **Client-site-VPN**

![imagem](https://user-images.githubusercontent.com/110473841/220609062-3b6f2625-df05-4e8a-a583-690d48cfa9c1.png)

If a host want to be able to sent and receive data to some of these devices on the corporate network, but he wants to be sure that all of this communication is encrypted.

The host would use software on his laptop to be able to create this VPN tunnel. This software is commonly configured as on demand, so he would turn it on or off as needed, or may be configured always on. When he stats this software it will encrypt all of the data that he needs to send between your in station and the vPN concentrator. The VPN concentrator receives the encrypted data, decrypts the information, and sends it into the corporate network. The process is reversed on the way back, and the laptop is responsable for decrypting the data when it's received on the other side.

# **Site-to-site VPN**

A site-to-site Virtual Private Network (VPN) refers to a connection set up between multiple networks. This could be a corporate network where multiple offices work in conjunction with each other or a branch office network with a central office and multiple branch locations.



![imagem](https://user-images.githubusercontent.com/110473841/220609935-76cf7018-abc4-4b4d-861f-2a4635771c15.png)










# **Client-site-VPN**



