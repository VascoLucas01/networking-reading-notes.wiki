# **Introduction**

In this **Read** it will be addressed what is the AAA framework and its functionality and the RADIUS authentication.

# **AAA framework**

AAA stands for Authentication, Authorization and Accounting. It is a fundamental security framework for controlling a user's access to a network, determining access levels or users privileges based on policies and user identity, and keeping track of the user's activities.

![imagem](https://user-images.githubusercontent.com/110473841/222731958-18b80a58-d8ed-4775-82e1-a947f9fc7e95.png)

The figure below shows the "Big Picture" of how the AAA framework works.

![imagem](https://user-images.githubusercontent.com/110473841/222741707-b6c8e5c0-57be-43d1-b58f-f28c301999c9.png)

# **RADIUS**

RADIUS (Remote Authentication Dial-In User Service) is a network protocol that provides centralized authentication, authorization, and accounting (AAA) services for network devices. It is a client/server protocol and system that enables a server to authenticate dial-in users, authorize their access to the network, and keeps track of their activities.

![imagem](https://user-images.githubusercontent.com/110473841/222757359-5d6b1e6b-60a8-4619-b6e2-ae02b7eff190.png)

The figure above shows the "Big Picture" of the architecture of how the RADIUS protocol works.

The word "Remote" in RADIUS is misleading:

* RADIUS is not just for remote users as its name suggests, but it can be used for local users;
* For local users it can be through wireless or wired connection.

Let's see the figure below:

![imagem](https://user-images.githubusercontent.com/110473841/222759903-0344b592-2e47-421b-b3fd-4304bd958ec0.png)

1. **UserID**: Vasco; **Password**: egnsduv
2. Authentication Request
3. Compares with the user database
4. Authentication ACK
5. Records in Accounting Database
6. Approval to laptop


# **REFERENCES**

1 - https://www.youtube.com/watch?v=feHpDc1cLXM

2 - https://www.youtube.com/watch?v=JynPMcC4XmI

3 - https://www.youtube.com/watch?v=i0l6UCiybRI

4 - https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/








