# **Introduction**

You probably already know the difference versions of Windows like Home Edition, Pro, and even Enterprise. But there is another version of Windows for a very different kind of computer, which is called Windows Server. 

Turns out there are plenty of tools exclusive to Windows Server, like a Server Manager, an Admin Center to control almost every aspect of the server through a web interface.

# **Differences between Windows Server and Windows**

> **Installation Process**

In Windows Server, an ISO of the latest version Windows Server 2022. In the installation process, if you try to install you can see that there are two server editions possible, the standard Windows Server and the Datacenter edition.

**1. Windows Server 2022 Standard**
**2. Windows Server 2022 Standard (Desktop Experience)**
**3. Windows Server 2022 Datacenter**
**4. Windows Server 2022 Datacenter (Desktop Experience)**

![imagem](https://user-images.githubusercontent.com/110473841/223690923-2a7e4339-9098-47b6-bfba-c6da0d0df78b.png)

* **Windows Server 2022 Standard** - A minimal CLI edition that allows you to use PowerShell to manage the Windows Server
* **Windows Server 2022 Datacenter (Desktop Experience)** - A complete edition with all features and GUI for server management

The main difference from a regular Windows installation though is that you can actually choose to install either with a desktop experience, or not, which is the graphic user interface. So that means you could run the server totally "headless" and just use CLI to control it remotely. 

> **When you boot into Windows...**

The first thing you'd notice is the server manager windows, which basically is how you configure everything on the server and install different services. 

As for the interface, it's basically the same as the Windows 10 desktop and also with the Windows 10 start menu.

Another unexpected difference is if you go to shut down the server, it actually asks you the reason and whether it was planned or not. Indeed, I guess that could be recorded in the log files for reference since presumably the server shouldn't be shutting down or restarting very often.

A Windows Server, or any server really, can have one or multiple dedicated purposes, which in Windows Server are called "roles". So if you're at a big company, you might have one server that handles network routing stuff like DNS, another one that handles printing, and another one for file storage and backup. 

So, one of the first thing it is supposed to do is install the associated "services" they're called, for already particular roles you want for this server.

![imagem](https://user-images.githubusercontent.com/110473841/223694021-8d9bf48f-1135-4a9a-9799-642d4353bee5.png)

In fact there is a lot of other tools that in a regular Windows it does not exists.

![imagem](https://user-images.githubusercontent.com/110473841/223695413-34413b44-f585-41da-acc6-5fa7ee0f1b47.png)

> **Windows Admin Center**

This feature actually have to download from the Microsoft, but it allows you to remotely access and control the server via a web interface, from any regular computer. 

# **REFERENCES**

1 - https://www.youtube.com/watch?v=cP_h8DTiTFk
2 - https://www.howtogeek.com/404763/whats-the-difference-between-windows-and-windows-server/

