*This project has been created as part of the 42 curriculum by yhamada.*

# NetPractice

## Description

NetPractice is a set of 10 networking exercises run in a browser-based training interface.
In each level, you fix a small network that does not work by setting IP addresses, subnet masks and routes, until every device can reach the right destinations.
The goal is to learn the basics of TCP/IP addressing and routing.

## Instructions

### Launching the training interface

1. Download `net_practice.1.10.tgz` from the project page.
2. Extract it into any folder: `tar -xzf net_practice.1.10.tgz`
3. Run `./run.sh` in the extracted folder. It starts a local web server and opens the training page in your browser.

### Exporting the configurations

1. Enter your 42 login in the interface before you start (this matters: the exported file is tied to it).
2. Solve a level, then click **Get my config** to download its configuration file.
3. Do this for all 10 levels.

### Submission

- The 10 exported files (`level1.json` ... `level10.json`, one per level) must be placed at the **root of the repository**.
- During the evaluation, 3 random levels must be solved within a time limit. No external tools are allowed except a simple calculator such as `bc`.

## Resources

### Networking concepts covered

- **TCP/IP addressing**: an IPv4 address is 32 bits, written as 4 octets (e.g. `192.168.10.77`). It has a network part and a host part.
- **Subnet mask / CIDR**: the mask marks the network part with leading 1s. `255.255.255.0` is the same as `/24`. The block size is `256 - mask` (in the last non-255 octet), and the usable hosts are `block size - 2`, because the network address (first) and the broadcast address (last) cannot be assigned. Two hosts are on the same network if `IP AND mask` gives the same result for both.
- **Special addresses**: private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) are not routed on the Internet. `127.0.0.0/8` is loopback and cannot be assigned to a device.
- **Default gateway and routing**: when the destination is not on the local network, packets go to the next hop in the routing table. `default` (`0.0.0.0/0`) matches every destination, and the most specific route (longest prefix) wins. The next hop must be on a network you are directly connected to.
- **Switch**: forwards frames inside one network using MAC addresses. It has no IP address, so all devices connected to it belong to the same network.
- **Router**: connects different networks. Each interface has its own IP address in the network it is connected to, and the networks of its interfaces must not overlap. Router-to-router links often use `/30` (only 2 usable addresses).
- **OSI model layers**: networking split into 7 layers. In this project, switches work at layer 2 (data link, MAC addresses) and routers at layer 3 (network, IP addresses).

### References

- [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 1918 – Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 – Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [Wikipedia – Subnetwork](https://en.wikipedia.org/wiki/Subnetwork)
- [Wikipedia – OSI model](https://en.wikipedia.org/wiki/OSI_model)

### Use of AI

AI (Claude) was used to:

- translate the subject into Japanese and explain concepts I did not understand (subnet masks, block sizes, routing),
- help review my notes and write this README.

All levels were solved by me, and the answers were checked in the training interface.
