# Reserved Addresses  
  
"0000." is a range of addresses reserved for devices that have assigned their own addresses automatically. This address block should never be routed, and is used similarly to link-local addresses.

"0000.0000.0000.ffff" is a link-local multicast address to All Network Devices on a node

# Address Classes

Class 1 Address Blocks are massive ranges intended for use by Tier 1 Network Administration in block assignment situations. It contains 65,536 blocks of 281,474,976,710,656 Addresses. As can be seen, a single Class 1 address is more then enough for an entire world. The first four digits are used by this class of address (FFFF.0000.0000.0000). As noted above, the Class 1 Address Block 0000. is reserved for link-local addresses, and is not routed.

Class 2 Address Blocks are Large Ranges intended for use by Tier 2 ISPs in block assignment situations. It contains 65,536 Address ranges of ‭4,294,967,295‬ addresses. These are intended for large scale networks, and are big enough to provide unique addresses to multiple citys in a single block. The second four digits are used by this class of address (0000.FFFF.0000.0000).

Class 3 Type A addresses are Large ranges intended for use by Data Centers or large offices. 