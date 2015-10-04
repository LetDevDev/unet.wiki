For applications where both devices can see each other and not need to use routing infrastructure, we have Unet Direct. Udirect for short, it's purpose is to act sort of like bluetooth, and is being developed in such a way that it will fit onto an EEPROM (more on this later)

The Structure of it is as follows:
`unet.direct --where all of Udirect's information is stored

unet.direct.info = {
os_build = "OpenOS 1.5",
build = "0.0.2 ALPHA",
version = "0.0.4 ALPHA",
config = "/unet/direct/config.cfg",
pairs = "/unet/direct/pairs.cfg",
mods = "/unet/direct/mods",
}

unet.direct.loadConfig() --this exists as a starting point for loading or creating the config files
unet.direct.saveConfig() --this exists for the system to save new pairings, but also to allow users to change settings

unet.direct.scan([fAddr],[id]) --scans for devices, optionally scans for a device with faddr as a hardware address, or a device on the interface id within the driver. defaults to the lowest id avalible and scans for everyone

unet.direct.pair(name,addr,[id]) --sends a pairing request to the device with name and addr as the device name and hardware address, optionally can choose what driver interface to use with [id], defaults to the lowest id avalible

`