# **Introduction**

Before there were network switches we all worked with ethernet hubs and ethernet hubs were unique because you could plug into an ethernet hub and you could hear every bit of traffic and see every packet that was flowing through that hub. A hub is nothing more than a multi-port repeater so it became very easy if you ever needed to do network analysis or you ever needed to capture packets from the network. You simply plug into the hub, no extra configuration needed and you could see everything, but of course in the world of switches that is not the same thing. 

If we plug into a switch port the things we're able to see are our broadcasts, multicasts or anything that might be directed to your specific workstation. If two other devices were communicating through the switch we have no way to see that simply by plugging into a switch connection and that's why most switch manufacturers design a capability built into the switch called a **port mirror**. It may be called something else on your switch. It may be called a span and may be called a port redirection but it is exactly the same thing.

We're taking the traffic that's going through the switch and we're taking a copy of that traffic and sending it off to another port somewhere else on that switch. There are many different reasons you might want to do this, such as:

For doing protocol analysis, examining what's happening with the way that applications are communicating if you're in the case of using a security device like an intrusion detection system (IDS) you may want to get a copy of the packets so you can see if there's any security issues happening on the network and these days you have things like stream to disk technologies that capture every packet coming through the network and saves them on these massive hard-drive arrays so that you can effectively rewind what was happening on the network to see what might have occurred in the past and a packet by packet level.

It is important to note that not all switches allow you to do a port mirror. Sometimes it may allow you to do one or two port mirrors simultaneously or sometimes there's no option at all. You may have no way to plug in and do a port mirror on your switch, so you'll have to look at your switch's manufacturers and extra specific instructions for that model to determine if it is possible to do a port mirror on the switch and if it is, what are the limitations associated with that.  







