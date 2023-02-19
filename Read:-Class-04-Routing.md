**Introduction**
***

In this **Read** it will me discussed four points:
* Network Topologies
* Routing Technologies
* Dynamic Routing
* Network Switching Overview

**Network Topology**
***
A network topology is the physical and logical arrangement of nodes (host or router) and connections in a network.

Aboout Network Topology it will be discussed 7 topologies:
* Star Topology
* Ring Topology
* Bus Topology
* Mesh Topology
* Hybrid Topology
* Wireless Topology

> Star Topology

![imagem](https://user-images.githubusercontent.com/110473841/219952439-ad398843-88ce-4750-a093-54b584ed3a97.png)

Also known as a spoke and hub configuration, in this setup devices are connected not to one another but rather to a central master/controller or hub. So messages can't be passed from one devide to another directly but must go through the central master/controller.

The most benefit of star topologies is that the failure of one node doesn't impact the rest of the network. It's also simpler to add devices on the network as the only connection is to the central master. On the other hand, the central master is the main point of failure, so if it fails the entire network stops working. Plus, adding devices to the network requires additional cabling, which can get expensive as the device count rises.

Each "spoke" runs a (separate) Ethernet protocol (nodes do not collide with each other).

> Ring Topology

![imagem](https://user-images.githubusercontent.com/110473841/219952472-46151494-4e9a-43c3-8b8a-fc63d82baa9a.png)

Each node in a ring topology connects to exactly two other nodes. This forms a single pathway for signals through each node of the network, which resembles a ring. Messages or frames travel through the entire ring and can theorically be picked up and/or read by any device on the ring.

Among the benefits of ring topologies are the lack of any central controller to manage the messaging between devices. It's also easy to find and isolate a fault on the network and reconfiguring or adding devices is relatively simple. On the downside, more devices on the network can slow transmission speeds and cause delays. It's also more difficult to configure than other network topologies such as a star network.

> Bus Topology

![imagem](https://user-images.githubusercontent.com/110473841/219952500-85865590-b901-4906-bbde-5ea465cfd92e.png)

In a bus topology, all devices (or nodes) are connected together through a commom link called the bus. Each node on the bus receives all the network traffic.

One of the benefits of bus networks is the ease of connecting devices onto the network, which generally requires less cabling that a star topology, for instance. Also, failure of a node does not impact the rest of the network. On the downside, a network cable failure shuts down the entire network. Also, adding nodes can slow down the network.

Popular through mid 90s. All nodes in same collision domain (can collide with each other).

> Mesh Topology

![imagem](https://user-images.githubusercontent.com/110473841/219952536-9df6b617-1e4b-4fdc-a5f3-8cfcb580d5c1.png)


It is another popular topology, especially in larger networks.

Mesh topology is a type of network topology in which all devices in the network are interconnected.
The two types of mesh topology are:





**REFERENCES**
***

1 - https://www.techtarget.com/searchnetworking/definition/network-topology

2 - https://www.motioncontroltips.com/whats-the-difference-between-ring-star-and-bus-network-configurations/

3 - https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/

4 - https://www.geeksforgeeks.org/advantage-and-disadvantage-of-mesh-topology/

5 - https://www.sunbirddcim.com/glossary/mesh-topology




