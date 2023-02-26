# **Introduction**

In recent years, Internet companies such as Google, Microsoft, Facebook, and Amazon (as well as their counterparts in Asia and Europe) have built massive data centers, each housing tens to hundreds of thousands of hosts, and concurrently supporting many distinct cloud applications (e.g., search, e-mail,
social networking, and e-commerce). Each data center has its own data center network that interconnects its hosts with each other and interconnects the data center with the Internet. 

In fact, there are many ways to design a network and in this **Read** it wil be discussed the three-tier architecture, software defined networking, spine and leaf configurations, and the difference between north-sout traffic.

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
# **REFERENCES**

1 - https://ipcisco.com/lesson/network-topology-architectures/

2 - https://www.ciscopress.com/articles/article.asp?p=2995354&seqNum=2


