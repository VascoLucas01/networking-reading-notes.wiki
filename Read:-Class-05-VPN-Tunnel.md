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


communicate over a path that traverses the public Internet, the traffic is encrypted before it enters the
Internet.
To get a feel for how a VPN works, let’s walk through a simple example in the context of Figure 8.27.
When a host in headquarters sends an IP datagram to a salesperson in a hotel, the gateway router in
headquarters converts the vanilla IPv4 datagram into an IPsec datagram and then forwards this IPsec
datagram into the Internet. This IPsec datagram actually has a traditional IPv4 header, so that the
routers in the public Internet process the datagram as if it were an ordinary IPv4 datagram—to them, the
datagram is a perfectly ordinary datagram. But, as shown Figure 8.27, the payload of the IPsec
datagram includes an IPsec header, which is used for IPsec processing; furthermore, the payload of the






































VPN stands for "Virtual Private Network" and describes the opportunity to establish a protected network connection when using public networks. VPNs encrypt your internet traffic and disguise your online identity. This makes it more difficult for third parties to track your activities online and steal data. The encryption takes place in real time.