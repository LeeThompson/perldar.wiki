Running Scripts Directly on NETGEAR ReadyNAS is possible with some caveats.

If you wish to run the scripts *directly* on a NETGEAR ReadyNAS you may need to install a library with apt-get.    

The multicast version does *not* work properly on the sparc models (600/NV/NV+).   

The unicast version should work without any libraries needing to be installed and is probably your best bet although auto-detection is not available (at least on the sparc models).

## For Multicast on ReadyNAS x86 models: 
	# `apt-get install libio-socket-multicast-perl`

## For SNMP on ReadyNAS models:
        # `apt-get install libnet-snmp-perl`