So why is unet called unet? Well, Universal Networking is one of the goals behind unet's development, but what does that mean?

Enter the concept of modules! using specially created files, called **Driver Constructor Files** we can load pretty much any kind of interface into unet! Currently only modems are supported, and in fact, linked cards actually piggy back off of the modem module. But the driving force of this part of unet is the ability to add support to any interface without modifiying the core driver file!

How? well, unet loads special files called **Driver Constructor Files** that take care of the spesific details of a device. Let's take a network card. If we were to put it into the computer case, then the unet driver thread would catch this (Yes, interfaces are hot swappable) and then figure out if a module file with the name of the interface (extension shaved off) exists, if so, it loads it, executes it, then continues onward.

For anyone looking to develop their own interface modules, the basic format is as follows, note: this is for an OpenOS build of the software, as in it will only work on OpenOS

`local tArgs = {...} --important to do this part, we need it later

local component = require("component") --technically not needed, but you need it anyway
local computer = require("computer") --signals NEED to be pushed from her, ABSOLUTELY necessary
local event = require("event") --I can't really think of a case where you would not need this, event listeners
local os = require("os") --timestamps are used to catch duplicate messages, and they are just nice to have
unet = require("unet") --yes, I already feel the rage at me "It's not local!, how dare you!" trust me it's intended and necessary

local version,osBuild = whatever version of unet this is created for,"OpenOS 1.5"

--this is here to stop errors later down the line

if version ~= unet.driver.info.version and not unet.driver.info.allowOutdated then 
  error("Version mismatch: refer to documentation",3)
elseif osBuild ~= unet.driver.info.osBuild then
  error("OS mismatch: refer to documentation",3)
end

if tArgs[1] == "init" then --this is where you handle the startup of your interface
  local id = unet.driver.getID(tArgs[2])

  unet.driver.inter[id].usend = function(dest,port,flag,data)

`