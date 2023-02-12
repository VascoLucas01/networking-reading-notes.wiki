Date: 2023/02/13

    Initially, I will talk about the OSI model and its importance in understanding the Internet with a short description and demonstration of how the encapsulation works based on a documentation that I consider very good and which I used to study in my first days when I touched computer networks.
    Finally, I will talk about what Wireshark consists of, what purpose it is used for and some of its limitations.


**OSI vs TCP/IP models** 

    The Open Systems Interconnection model, known as OSI model, proposed by the International Organization for Standardization (ISO), shows that the Internet can be organized in seven layers through which computer systems, such us, personal computers, servers and, so forth, use to communicate. 
    The main reason or goal in defining the OSI model was to create a reference to all systems so that it enables the communication between different systems and different devices.
    The seven layers refered above are:
        1. Application Layer  (application oriented)
        2. Presentation Layer (application oriented)
        3. Session Layer      (application oriented)
        4. Transport Layer    (transport oriented)
        5. Network Layer      (transport oriented) 
        6. Data Link Layer    (transport oriented)
        7. Physical Layer
    
    Application Layer : controls the input and output of data and provides the application functions.
    Presentation Layer: transfer the system-dependent presentation of data into a form independent of the application.
    Session Layer     : controls the logical connection between two systems and prevents, for example, connection breakdowns or other problems.
    Transport Layer   : is used for end-to-end control of the transfered data. The transport layer can detect and avoid congestion situations and segment data streams.
    Network Layer     : connections are established in circuit-switched networks, and data packets are forwarded in packet-switched networks. Data is transmitted over the entire network from the sender to the receiver.
    Data Link Layer   : enable reliable and error-free transmissions on the respective medium. For this purpose, the bitstreams from layer 1 are divided into blocks or frames.
    Physical Layer    : the transmission techniques used are, for example, electrical signals, optical signals, or eletromagnetic waves. Through layer 1, the transmission takes place on wired or wireless transmission lines.


    When one system device communicates with another system device, all seven layers of the OSI model are run through at least twice which it will be seen further with an image that illustrates what I am talking about.
    Contrary to what happens with the OSI model, TCP/IP (Transmission Control Protocol/Internet Protocol) is a model that the Internet is entirely based on. Instead of having seven layers, it just has four layers:
        1. Application Layer
        2. Transport Layer
        3. Internet Layer
        4. Link Layer

    This way, TCP/IP is a communication protocol that allows hosts to connect to the Internet. OSI, on the other hand, is a communication gateway between the network and end-users. The OSI model is usually referred to as the reference model because of its strict protocol and limitations.


**Encapsulation** 

    Indeed, the purpose of encapsulation is to ensure that the data being transmitted is well-structured. Each layer performs encapsulation, adding its own header information to the data being transmitted.
    For example, the application layer message and the transport layer header information together constitute the transport layer segment (if it is using TCP, datagram if it is using UDP). The transport layer then passes the segment to the network layer, which adds its header information, creating a network layer packet and so forth until reaches the physical layer.



![imagem](https://user-images.githubusercontent.com/110473841/218322319-897b4f2d-a30e-4ce2-a605-b997f17e5a8c.png)

    This image shows exactly how this process of encapsulation works.
    Whenever a system device sends a packet it performs the encapsulation process and when it receives a packet it does exactly the reverse process. That is why, in the OSI vs TCP/IP models section says "all seven layers of the OSI model are run through at least twice". Pay atention, this image shows TCP/IP protocol.


**Wireshark**

    After understanding the network protocols can be greatly deepened by seeing them in action and it is possible by many tools, such as Wireshark.
    Wireshark is an open-source network protocol analyzer. It allows us to analyse each packet sent and received by our personal computer in detail. 
    With this tool is also possible to filter and drill down into it, zooming in on the root cause of problems, assisting with the network analysis and ultimately security. 
    Wireshark does three important things:
        1. Packet Capture
        2. Filtering
        3. Visualization

    Then, I will show through a sequence of two images of one of my networking projects at my university that runs OSPF protocol how it works:

    1.  Network Topology

![imagem](https://user-images.githubusercontent.com/110473841/218323442-14a8161e-2631-41b6-a2d1-8dc049ea49a6.png)

    It does not matter how complex or not it is the topology. The aim of this is to show how Wireshark works and I am going to capture the traffic on the connection between R4 and R3.


    2. OSPF filtering 

![imagem](https://user-images.githubusercontent.com/110473841/218323989-0b7b5fef-6927-48c3-93b0-6580afbfbf59.png)

    Here it is possible to see hello packets from OSPF protocol between R4 and R3 sending by multicast (224.0.0.5). It is not importante for now, but hello packets are sent in a way that routers discover their neighbors and establish and maintain relationships with them.

    Of course that I just explain one of multiples tools that Wireshark is capable of but I am sure that I will come back for more in the nearly future. Before concluding it is important to mention some limitations:
        1.  It can't help a user who has little understanding of network protocols
        2.  It can't grab traffic from all of the other systems on the network under normal circumstances
        3.  It is not an intrusion detection system
        4.  It can't help with decrytion with regards to encrypted traffic.


**REFERENCES**



1 - https://www.comptia.org/blog/layers-2-and-3-osi-model

2 - https://academy.hackthebox.com/module/details/34

3 - Computer Networking, "A Top-Down Approach", KUROSE ROSS, SEVENTH EDITION

4 - https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it

    The first three references announced above were used to synthesize and explain in the best way what the OSI and TCP/IP model consists of with the definition and explanation of the encapsulation process.
    The last point to help me in a way that it should be easy to transmit in what wireshark consists of.




