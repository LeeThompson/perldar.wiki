**External Option Calls**

Call|Description
:----|:----
`addUnit(IP Address)`|Scan this specific ReadyNAS unit.*1
`setOptionRequireUniqueHosts(0..1)`|Require HOSTNAMEs to be unique (in addition to IP and MAC addresses)
`setOptionVerbose(0..1)`|Show VERBOSE messages
`setOptionDebug(0..1)`|Show DEBUG messages.
`setOptionDebugFile("console" or pathname)`|Output to console or file.  Default is `console`.
`setOptionDumpBadPacketsOnly(0..1)`|Dump bad packets ONLY*2
`setOptionDumpPackets(0..1)`|Dump network packets*2
`setDumpPath(pathname)`|Set path for dump files.  Defaults to current directory.*3
`setBroadcastAddress(IP Address)`|Set broadcast address.  Default is `255.255.255.255`.*3
`setDestinationAddress(IP Address)`|Depreciated.  Replaced with addUnit
`setSocketBufferSize(bytes)`|Set socket buffer size (bytes).  Default is `16384`*3
`setInfrantCID(DWORD)`|Set client ID for request.*3
`setInfrantSID(DWORD)`|Set server ID for request.*3 WARNING: Changing this will result in the ReadyNAS ignoring you!
`setSrcPort(WORD)`|Set source port for request.  `31000` is the default.*3
`setDstPort(WORD)`|Set destination port for request.  `22081` is the default for MULTICAST and UNICAST.  `161` is the default for SNMP.
`setDstSNMPPort(WORD)`|Set destination port for SNMP request. `161` is the default.
`setSocketTimeout(Seconds)`|Set socket error timeout (seconds) (Multicast Only).  Default is `2`.*3
`setCommunity(string)`|Set the SNMP Community (SNMP Only).  Default is `public`.


**Notes**

*1 Please note that adding an IP directly will effectively shut off any discovery/auto-detection.

*2 UPNP Only

*3 Has no effect when using SNMP.
