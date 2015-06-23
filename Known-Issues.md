* The UPNP multicast version does not work directly on the ReadyNAS sparc (NV/NV+) models, the following error is returned: `perl: relocation error: /usr/lib/perl5/auto/IO/Interface/Interface.so: undefined symbol: Perl_Gthr_key_ptr`

* The UPNP unicast version works on ReadyNAS sparc (NV/NV+) but broadcast (.255) addresses do not work as expected.

* The UPS, Operating System and Model fields are not reported on the SNMP version (unfortunately, they aren't included in the MIB).