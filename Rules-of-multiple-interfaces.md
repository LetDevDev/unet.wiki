# Clients  
  
Clients with multiple active interfaces face the issue of what interface to use. In order to solve this issue, Unet Client software follows a rule set as follows.  

1. If an interface with this address exists on the local system, the message is immediately looped back on behalf of the interface.

2. If an interface resides on the same subnet as this address,  it will be used to transmit the message

3. If a route entry is found in the local route table that points to the subnet in which this interface resides, the routing information will be used in transmission

4. If a default route is found, it will be used

5. If no route is found, a route not found message will be looped back.