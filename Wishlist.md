1. direct ncat interface:
a. ability to work with sockets at a lower level for CTF tasks; 
Example: say we would like to write a simple script to solve this:

`~ 501 > nc 92.222.90.84 5003
2016 2767 5275 9298 9869
What is the sum of these numbers:`

2. Ability to build and manipulate binary buffers, supporting typecasts.  To develop the idea further i want to provide an example of a potential use case. I want to take a know structure of a packet, and assign values to them.  

ip_header{
 version:4:bits;
 ihl:3:bits;
-----
 source:1:32_U_INT
 dst:1:32_U_INT
}
header.source = parse_ip("192.168.1.1");
header.source = parse_ip("192.168.1.2");
buf = header.pack();

Now some things that dont make sense with this example but make sense in general:
header.source.asBytesLe[3] ^ 0xD;
header.source.asBytesBe[3] ^ 0xD;
header.source.asBytesLe &= 0xDEADBEEF;
header.source.asBytesL[3] = 0xFF;
buf = header.pack()



