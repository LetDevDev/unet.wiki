# Reserved Addresses  
  
"0000" is a Class one range of addresses reserved for devices that have assigned their own addresses automatically. This address block should never be routed, and is used similarly to link-local addresses.

"0000.0000.0000.FFFF" is a link-local multicast address to All Network Devices on a node  
"0000.0000.0000.FFFE" is a link-local multicast address to All Routers on a node  
"0000.0000.0000.FFFD" is a link-local multicast address to All DHCP Servers on a node  

# Address Classes

Class 1 Address Blocks are massive ranges intended for use by Tier 1 Network Administration in block assignment situations. It contains 65536 blocks of ‭281,474,976,710,656‬‭‬ Addresses. As can be seen, a single Class 1 address is more then enough for an entire world. Four digits are used by this class of address (FFFF.0000.0000.0000). As noted above, the Class 1 Address Block 00 is reserved for link-local addresses, and is not routed.

Class 2 Address Blocks are Large Ranges intended for use by Tier 2 ISPs in block assignment situations. It contains 65,536 Address ranges of ‭4,294,967,296‬‭‬ addresses. These are intended for large scale networks, and are big enough to provide unique addresses to multiple citys in a single block. Four digits are used by this class of address (0000.FFFF.0000.0000).



Class 3 Type B addresses are Large ranges intended for use by Data Centers or large offices. It contains 65,536 Address ranges of ‭16,777,216‬ addresses. However, a single Type A address can be split into 256 Type B addresses. Six digits are used by this class of address (0000.0000.00FF.FFFF)

Class 3 Type C addresses are Medium ranges intended for use by small offices. The number is variable, for every Type A address block you get 256 Type B address blocks. Type B address blocks have ‭65,536‬ addresses each, And can be split into 256 blocks of 256 addresses. Two digits are used by this class of address(0000.0000.0000.FFFF)

Class 3 Type D addresses are Small ranges intended for use by home networks. The number is variable, for every Type B address block you get 256 Type C address blocks, for every Type A address block you get ‭65,536 blocks. Type C address blocks have 256‬ addresses each. Two digits are used by this class of address(0000.0000.0000.00FF)