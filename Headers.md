Unet Version 1, as to be expected, uses headers on its packets, their current format is as follows, and until the release of UV1, is subject to change.  
  
#Fixed Header  
  
Currently the fixed header is 41 bytes long, and appear's raw as follows.  
  
VLLLLPHHNNSSSSSSSSSSSSSSSSDDDDDDDDDDDDDDDD  
  
Where  
  
V = Version byte, for UV1 will always be 1  
  
L = Length bytes, 4 of them that contain a hexadecimal number, padded if needed.  
  
P = Priority byte, Decimal number between 0 and 9, 0 being highest priority  
  
H = Hoplimit, is decremented everytime a router changes its route, a decimal number that is 2 digits long  
  
N = Next Header, See Extension Headers  
  
S = Sender's address, 16 bit hexadecimal number  
  
D = Destination address, 16 bit hexadecimal number  
  
#Extension Headers  
  
There are many types of extension headers, 256 are available, and the current valid headers are presented below. However, keep in mind that an invalid header field will result in the packet being dropped: The header has to be understood by all devices involved in the packets transmission; sender, routers, and recievers alike.  
  
00 = ICMP header: See ICMP  
  
01 = UDP header: See UDP  
  
02 = TCP header: See TCP  
  
03 = Routing header: See Routing Header  