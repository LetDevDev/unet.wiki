Unet Version 1, as to be expected, uses headers on its packets, their current format is as follows, and until the release of UV1, is subject to change.  
  
Currently the header is 36 bytes long, and appear's raw as follows.  
  
VLLLHHSSSSSSSSSSSSSSSSDDDDDDDDDDDDDDDD  
  
Where  
  
V = Version byte, for UV1 will always be 1  
  
L = Length bytes, 3 of them that contain a hexadecimal number, padded if needed, any higher then 800 is discarded  
  
H = Hoplimit, is decremented everytime a router changes its route, a decimal number that is 2 digits long  
  
S = Sender's address, 16 bit hexadecimal number  
  
D = Destination address, 16 bit hexadecimal number  