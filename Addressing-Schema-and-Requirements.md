# Basic Addressing

Addresses are defined by a 64-bit integer. For ease of use, addresses should be displayed in a Hexadecimal form.

0x01234567890ABCDEF

Further formatting could be applied, such as 0123.4567.89AB.CDEF but as an address formatted as such is not fit for transit, formatting can be left to the interpreter.

In addition, a 64-bit subnet mask should be stored and used when any device makes a routing decision. The mask must be formatted in such a way that all the Most Significant Bits are one. There must not be any gaps.

# Reserved Addresses  

Address 0000.0000.0000.0000 in subnet 0000.0000.0000.0000 is reserved for definition of a default route.

Address 0000.0000.0000.0001 in subnet FFFF.FFFF.FFFF.FFFE is reserved for local loopback interfaces.

Address ranges 0000.0000.0001.0000 to 0000.0000.000F.0000 in subnet FFFF.FFFF.FFFF.0000 is reserved for link-local Modem, Wireless, and Tunnel networks respectively, with additional space for other media.