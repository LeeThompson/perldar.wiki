There is an optional loader you can use called 'readynas.pl'.  It has a
single function and that is to load one of the other library files.

The function is loadReadyNASLibrary and takes a string as an argument.
That string can be "SNMP", "MULTICAST" or "UNICAST".  
It is not case-sensitive.  

The function does return a value, if there was a match it returns a 1, 
otherwise it returns a 0.

Example:

`require 'readynas.pl';	`

`loadReadyNASLibrary("SNMP");`

Again, this particular library and function call are completely optional.