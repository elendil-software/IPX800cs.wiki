Welcome to the IPX800cs wiki!

This IPX800cs provides two factories that allow to get the implementation corresponding to the used IPX800 version and firmware version.

## IPX800M2MFactory

This one can be used if you want to transmit commands with M2M protocol. 
It provide two methods : 

    public static IIPX800 GetInstance(string ip, ushort port, IPX800Version ipx800Version, string pass = "")

and (if you know the firmware version)

    public static IIPX800 GetInstanceForVersion(string ip, ushort port, System.Version firmwareVersion, string pass = "")

## IPX800HttpFactory

This one can be used if you want to transmit commands with HTTP protocol. 
It provide two methods : 

    public static IIPX800 GetInstance(string ip, ushort port, IPX800Version ipx800Version, string user = "", string pass = "")

and (if you know the firmware version)

    public static IIPX800 GetInstanceForVersion(string ip, ushort port, System.Version firmwareVersion, string user = "",
string pass = "")

## Usage examples 

    IIPX800 ipx800 = IPX800M2MFactory.GetInstance("192.168.1.2", 9870, IPX800Version.V3, "12345");
    
    // read the state of output 1
    var outputState = ipx800.GetOut(1);
    
    // set the output state
    ipx800.SetOut(1, OutputState.Active, false)
    
    // set the output state (fugitive mode)
    ipx800.SetOut(1, OutputState.Active, true)
    
    // read the state of the numeric input 1
    var inputState = ipx800.GetIn(1)
    
    // read the value of the analog input 1
    var analogValue = ipx800.GetAn(1)

