# libworker.so
Evidence of malware dropper via PHP web shell - UNSAFE, DO NOT EXECUTE!

## Description

This is a **malware dropper**, the loader stage of a Linux/FreeBSD bot agent, written to run as a PHP script on a compromised web server

It contains **embedded binary** and **environment detection** for an entire compiled ELF executable as a raw byte string. Then it opens `/usr/bin/host` (a standard binary present on most Unix systems), reads the 8th byte of *its* ELF header (the OS/ABI field), and copies that byte into its own payload, a trick to make the dropped binary declare the correct ABI for the host (value 9 means FreeBSD, otherwise treated as Linux).

Then, it **drop** and **execute** a binary file (`./libworker.so`), and it's launched in the background as `./libworker.so <id> 93.174.93.136 80` to connect to the attacker's C2.

This binary is the classic structure of a DDoS/botnet agent. 

## Warning

If you found this on a server, treat the host as compromised, not just infected.

## Read More

- https://www.virusbulletin.com/virusbulletin/2014/07/mayhem-hidden-threat-nix-web-servers
- https://blog.malwaremustdie.org/2014/05/elf-shared-so-dynamic-library-malware.html
- https://support.cpanel.net/hc/en-us/community/posts/19625137135383

