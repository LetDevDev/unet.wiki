# Clients  
  
Clients with multiple active interfaces face the issue of what interface to use. In order to solve this issue, UNET Client software follows a rule set as follows.  
  
1. If an interface is directly connected to the destination's subnetwork then it is used to send the message. This is true even if multiple devices are on the same subnetwork; meaning that clients can cause duplicate messages, or send messages to the wrong network.  
  
1. Otherwise, The primary interface is used to transmit the message.  
  
The primary interface can be assigned by the user, or determined by what interface can reach the assigned DNS servers. If multiple interfaces can, the first one is selected. This behaviour is to allow a VPN interface to override others.