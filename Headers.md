Unet Version 2, uses headers (Often in multiple parts) on its packets, their current format is as follows, and until the release of Uv2 is subject to change.  
  
The first Integer is the sending address.
The second Integer is the destination address.

The third Integer is a composite header containing the following:

XXDD|DDSS|SSPP|PPHH

H is the hop count, Routing devices should Decrement this every time it is repeated
P is the protocol byte, The currently in use protocols are listed in the protocols section
S and D are the Source and Destination Ports, These have been defined in this header to allow for future router level Filtering of Ports. They are optional.
X is unused at this time.