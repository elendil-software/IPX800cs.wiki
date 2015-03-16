Welcome to the IPX800cs wiki!

This IPX800cs provides two factories that allow to get the implementation corresponding to the used IPX800 version and firmware version.

## IPX800M2MFactory

This one can be used if you want to transmit commands with M2M protocol. 
It provide two methods : 

> public static IIPX800 GetInstance(string ip, ushort port, IPX800Version ipx800Version, string pass = "")

and (if you know the firmware version)

> public static IIPX800 GetInstanceForVersion(string ip, ushort port, System.Version firmwareVersion, string pass = "")

## IPX800HttpFactory

This one can be used if you want to transmit commands with HTTP protocol. 
It provide two methods : 

> public static IIPX800 GetInstance(string ip, ushort port, IPX800Version ipx800Version, string user = "",
string pass = "")

and (if you know the firmware version)

> public static IIPX800 GetInstanceForVersion(string ip, ushort port, System.Version firmwareVersion, string user = "",
string pass = "")

## Usage examples 
TODO

