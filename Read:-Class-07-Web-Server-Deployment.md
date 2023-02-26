# **Introduction**

In recent years, Internet companies such as Google, Microsoft, Facebook, and Amazon (as well as their counterparts in Asia and Europe) have built massive data centers, each housing tens to hundreds of thousands of hosts, and concurrently supporting many distinct cloud applications (e.g., search, e-mail,
social networking, and e-commerce). Each data center has its own data center network that interconnects its hosts with each other and interconnects the data center with the Internet. 

In fact, there are many ways to design a network and in this **Read** it wil be discussed the three-tier architecture, software defined networking, spine and leaf configurations, the difference between north-sout traffic and network devices.

# **Three-Tier Architecture or Three-Layered Hierachical Model**

This architecture is used by large enterprises because it is scalable and resilient solution for them. 3 Tier Architecture consists of three layers. These layers are:

* **Core of the Network** - sometimes referred as the center of the network and this is usually where the major services are located (web servers, database servers, name servers, etc...).

* **Distribution** - manages the communication between all of the users and the core of the network; provides redundancy and control of traffic into and out of the core.

* **Access** - where users are located.


![imagem](https://user-images.githubusercontent.com/110473841/221405119-6d9fbc9e-c679-456e-9007-3a9998e9bffa.png)

> **Core of the Network**

**Core layer** is also known as **Backbone Network**. Core Layer connects distribution layer devices.

Routing protocols are used in this layer and the main duty of this layer is provifing routing between them and the distribution layer. Redundanct is also important fort his layer. So, redundant core devices are used to overcome single point of failure.



This hierarchical network is either important because it is easier to troubleshoot and easier to design.

> **Distribution Layer**

**Distribution layer** is the middle layer of 3 Tier Architecture. This layer works as the bridge of Access Layer and Core Layer. It is the aggregation layer of all Access switches. Instead of Access layer switches, multilayer switches are used in Distribution layer.

Redundancy us used in this layer to overcome single point of failure. 

> **Access Layer**

**Access Layer** is the lower layer of 3 Tier Architecture. It is the closest layer to the end users. In this Access Layer, Access switches resides and users are connected to these switches.

In Access Layer, Network Access Policies, Layer 2 Security Mechanisms like Port Security are used. Beside, Layer 2 Loop prevention mechanims like STP, RSTP, PVST, MST are used in this layer. Another important and most used technolog in this layer is VLANs. With VLANs, different parts of the company is divided.

# **SDN Architecture**

In recent years, we've taken this idea of physical networking components and we've tried to virtualize those systems, similar to what we've done with virtual servers. We've been able to take the different functions of these networking devices and separate them into separate functional planes of operation. There are three primary planes of operation:

* **Data Plane**
* **Control Plane**
* **Management Plane**


![imagem](https://user-images.githubusercontent.com/110473841/221406420-3a95b193-1629-48c0-b897-33575011a561.png)



> **Data Plane**

This is where the real work of the networking component is done.

All of the work to be able to forward traffic between locations is handled by the data plane.

> **Control Plane**

However, then has to be something to manage what the data plane is doing, and that's managed from this plane.

> **Management Plane**

Here, the network administrators need some way to control these devices.

This is the application layer of SDN architecture.

# **Spine and Leaf Architecture**

With the new requirements to become more scalable, fast and efficient, a new datacenter design is developed. This design is replaced with three tier design that is used mostly in networking World. This technology that is also a good solution for evolving datacenters is called Spine and Leaf Architecture.

Spine and Leaf Architecture is the network architecture with which all the devices are the same segments away. 

![imagem](https://user-images.githubusercontent.com/110473841/221405590-66bdfd57-53b7-4d7a-b368-d5a0a30fa840.png)

> **Spine Layer**

Is the core layer. Routing is the first duty of this layer. Spline switches don't connect directly to each other.

> **Leaf Layer**

Consists of access devices, switches, servers, edge routers, etc...

**ADVANTAGES**
1. Simple cabling
2. Redundancy
3. Fast

**DISAVANTAGES**
1. Additional switches may be costly

Futhermore, the leaf switches connect back to the spine, and then the spine determines where the traffic goes from there.

# **Traffic flows**

![imagem](https://user-images.githubusercontent.com/110473841/221407163-d2c6cbf3-46d1-48b1-9f4b-cc00b86fd8ef.png)

> **East-West Traffic**

Traffic between devices in the same data center.

Relatively fast response times.

> **North-South Traffic**

Ingress/egress to an outside device.

# **Network Locations**

There may be users in a branch office that need local devices. There might be a local switch, router, or firewall, or you may be installing client devices in that branch office. You might also isntall information in a on-premises data center. This is an in-house data center that you're responsible for. You manage the electrical systems, and you're responsible for the ongoing monitoring of those systems.

Your organization might also contract with a third-party to use their data center, or a portion of their data center, through something called co-location.


# **Network Devices**

To make a network, it is needed a number of devices. Networks are built using multiple devices, such us:

* **Routers**
* **Switches**
* **Access Points**
* **Cloud-based network controller**
* **Firewall**
* **Network interface card**
* **Repeater**
* **Hub**
* **Cable/DSL modem**
* **Bridge**
* **Patch panel**
* **Power over Ethernet (PoE)**
* **Ethernet over power**

> **Routers**

A router is used to connect LANs; you can even use a router to connect dissimilar toplogies that use the same protocol, because physical specifications don't apply. A router can be a dedicated hardware device or a computer system with more than one network interface and the appropriate routing software. All modern network operating systems include the functionality to act as a router.

> **Switches**

Like routers, switches are the connectivity points of an Ethernet network. Devices connect to switches via twisted-pair cabling, one cable for each device. The difference between hubs and switches is in how the devices deal with the data they receive. Whereas a hub forwards the data it receives to all the ports on the device, a switch forwards it to only the port that connects to the destination device. It does this by learning the Media Access Control(MAC) address of the devices attached to it and then matching the destination MAC address in the data it receives.

**Managed**:

Managed switches are those used in an enterprise netwrok. These switches can be configured with advanced features such as virtual LANs (VLANs). They are managed remotely, using either a command-line interface or in some cases a GUI management interface.

**Unmanaged**:

Unmanaged switches are those that cannot be managed remotely; and while they can provide basic switching devices (full duplex service), they cannot be configured with the more advanced services of a managed switch.

> **Access Points**

Access points (APs) are transmitter and receiver (transceiver) devices used to create a wireless LAN (WLAN). An AP is typically a separate network device with a built-in antenna, transmitter, and adapter. APs use the wireless infraestructure network mode to provide a connection between WLANs and a wired Ethernet LAN. APs also typically have several ports, giving you a way to expand the network to support additional clients.

Depending on the size of the network, one or more APs might be required. Additional APs are used to allow access to more wireless clients and to expand the range of the wireless network. Each AP is limited by a transmission range - the distance a client can be from an AP and still obtain a usable signal. The actual distance depends on the wireless standard being used and the obstructions and environmental conditions between the client and the AP.

> **Cloud-based network controller** 

The new paradigm in networking is to move the intelligence from the routers, switches, and access points to a cloud-based network controller. Software-defined networking uses a controller to manage all the routing switching and wireless control while the devices simply handle data forwarding.

> **Firewall**

A firewall is a server that sits between the internal network and the rest of the world (or between a public and private network) and filters what goes between the two. While the filtering can be done on programs, most firewalls are created on ports since applications and protocols use ports that are recognized. _Open_ ports are those that allow trafic, whereas _closed_ ports are those that block traffic. The firewall can be software- or hardware-based, and most incorporate both. The firewal may incorporate a proxy, a gateway, and a filter.

> **Network interface card**

Network interface cards (NICs) are expansion cards that are installed into slots in a desktop computer. These cards connect the computer to a network. In most cases today, devices large and small have integrated or built-in network interfaces.

> **Repeater**

A repeater or extender is a device that regenerates any signal that goes through it. It can be used to exted«nd a cable run that exceeds the maximmum allowable distance. For example, if you needed to run a cable with a maximum allowable legth of 100 meters for 150 meters, you could put a repeater between two 75-meter lenghts of cable, and the problem would be solved.

> **Hub**

_Hubs_ are used in networks that use twisted-pair cabling to connect devices, and they can be used to join segments into larger networks. A hub directs data packets to all devices connected to it, regardless of whether the data package is destined for the device. This makes them inneficient by nature and can create a performance bottleneck on busy networks. In its most basic form, a hub does nothing except provide a pathway for electrical signals to travel along. Such a device is called a _passive_ hub. Far more common nowadays is an _active_ hub, which, as well as providing a path for the data signals, regenerates the signal before it forwards it to all the connected devices. In addition, an active hub can buffer data before it forwarding it. However, a hub does not perform any processing on the data i forwards, nor does it perform any error checking.

> **Cable/DSL modem**

A modem, short for "modulator/demodulator", is a devices that converts the digital signals generated by a computer into analog signals that can travel over conventional phone lines. The modem at the receiving end converts the signal back into a format that the computer can understand. Modems can bu used to connect an ISP or as a mechanism for dialing up a LAN.

Cable and DSL modems, however, are not true modems in that they do not convert between analog and digital signal. These devices are really systems that take the information and place it on either the cable or DSL network so the SIP can transfer it to the internet and back.

> **Bridge**

_Bridges_ are used to divide larger networks into smaller sections. Bridges accomplish this by sitting between two physical network segments and managing the flow of data between the two. By looking at the MAC addressof the devices connected to each segment, bridges can elect to forward the data (if they believe thar the destination address is on another interface) or block it from crossing (if they can verify that it is on the interface from wich it came).

> **Patch Panel**




# 

# **REFERENCES**

1 - https://ipcisco.com/lesson/network-topology-architectures/

2 - https://www.ciscopress.com/articles/article.asp?p=2995354&seqNum=2

3 - https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-architectures-n10-008/

4 - https://www.google.com/search?q=traffic+flows+:+North-South+and+East-West+traffic&client=firefox-b-d&sxsrf=AJOqlzXziQcY-KEqsXZc6UAKh-yxKEzlXw:1677410050377&source=lnms&tbm=isch&sa=X&ved=2ahUKEwjq5Mexh7P9AhXrRKQEHYk6DCkQ_AUoAXoECAEQAw&biw=1280&bih=559&dpr=1.5#imgrc=HtzEjxqpZR2k5M
