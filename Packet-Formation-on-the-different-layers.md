As to be expected in networkng, unet has many different layers, and with them, different packets for each layer. Following is a detailed explination of how packets are formed, what fields they have, and what is returned when the packet is recieved by the appropriate layer.

# Network Layer #

## Packet Layout ##

{  
dest = unet address  
source = unet address  
ttl = a number that determines how many hops the packet may have  
type = udp, tcp, icmp or other types  
data = the usual data
}

## Processing ##
  
  
### Destination ###

Device looks for dest address, if it matches then passes data to the stack matching type, or drops packet if no such stack exists

### Routers ###

Decrements ttl and then 

# IMCP #

## Packet Layout ##

{  
type = the type of this message  
data = well... data,     
}  

# TCP #

## Packet Layout ##

{  
type = the name of the next layer  
port = number between 0-65535  
data = what you care about  
}

# UDP #

## Packet Layout ##

{
type = the name of the next layer  
port = number between 0-65535  
data = the data  
}