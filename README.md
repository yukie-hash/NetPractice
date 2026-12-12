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

### Submission details 

- The 10 exported files (`level1.json` ... `level10.json`, one per level) must be placed at the **root of the repository**.
- During the evaluation, 3 random levels must be solved within a time limit. No external tools are allowed except a simple calculator such as `bc`.

## Resources

### Networking concepts covered

#### TCP/IP addressing

Every network interface needs an IP address to communicate with IP.
An IPv4 address is a 32-bit number, written in dotted decimal: 4 octets from 0 to 255 (e.g. `10.1.2.3`).
The address has two parts:

- **Network part**: identifies the network. All devices on the same network share it.
- **Host part**: identifies one interface inside that network. It must be unique in the network.

#### Subnet mask and CIDR

The subnet mask says where the network part ends. It is a run of 1 bits followed by 0 bits.
CIDR notation writes the number of 1 bits after a slash: `255.255.255.128` is `/25`.

```
IP    172.16.5.130    = 10101100.00010000.00000101.10000010
Mask  255.255.255.128 = 11111111.11111111.11111111.10000000
                        <------- network (25 bits) -------><host 7>
```

| CIDR | Mask | Addresses per network | Usable hosts |
|------|------|----------------------:|-------------:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

In every network, two addresses are reserved:

- **Network address**: all host bits set to 0. It names the network itself (used in routing tables).
- **Broadcast address**: all host bits set to 1. It sends to every device on the network.

Example with `172.16.5.130/25`:

| | Address |
|---|---|
| Network address | 172.16.5.128 |
| First usable host | 172.16.5.129 |
| Last usable host | 172.16.5.254 |
| Broadcast address | 172.16.5.255 |

To get the network address, apply a bitwise AND between the IP and the mask.
Two interfaces can talk directly only if they get the same network address with the same mask.

#### Special addresses

| Range | Use |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private addresses (RFC 1918). Used inside LANs, not routed on the Internet. |
| `127.0.0.0/8` | Loopback: the device itself. Never assigned to a network interface. |
| `0.0.0.0/0` | Means "any destination". Used as the default route. |

#### Default gateway and routing

Routing decides where a packet goes next. Each host and router keeps a **routing table**: a list of destinations and the next hop to use.

```
Destination        Next hop
10.0.5.0/24        192.168.1.2
10.0.0.0/8         192.168.1.3
0.0.0.0/0          192.168.1.1   <- default route
```

- Networks the device is directly connected to are reached without a router.
- For any other destination, the packet is sent to a **next hop**: a router that is on one of the device's own networks.
- If several routes match, the one with the **longest prefix** wins. For `10.0.5.9`, both `10.0.5.0/24` and `10.0.0.0/8` match, so `/24` is used.
- The **default route** (`0.0.0.0/0`, or `default`) matches everything that no other route matches. Its next hop is the **default gateway**.
- Communication needs a route in **both directions**: the reply must also find its way back.

##### Default gateway

The default gateway is the router a host sends packets to when the destination is not on its own network.
A host usually knows only its own network, so it needs one "exit" for everything else.

```
        192.168.1.0/24                          10.0.0.0/24
[Host A] ------------- [Switch] ------------- (R1) ------------- [Host B]
192.168.1.10                          192.168.1.1   10.0.0.1     10.0.0.20
                                       (gateway of A) (gateway of B)
```

- Host A sends to `10.0.0.20`. That address is not in `192.168.1.0/24`, so A sends the packet to its default gateway `192.168.1.1` (R1).
- R1 is directly connected to `10.0.0.0/24`, so it delivers the packet to Host B.
- Host B replies through its own default gateway, `10.0.0.1`.

Rules for a valid gateway:

- It must be the address of a **router interface**, not of another host.
- It must be in the **same network as the host's interface** (same network address with the host's mask). The host must be able to reach it directly, without another router.
- It is the router's interface on the host's side. In the example, A's gateway is `192.168.1.1`, not `10.0.0.1`.

In NetPractice, a host's routing table usually has a single route, `default` → gateway. Many failing levels come from a gateway in the wrong network, or from pointing to the router's far interface.

#### Switch and router

| | Switch | Router |
|---|---|---|
| Purpose | Connects devices of the **same network** | Connects **different networks** |
| Forwards using | MAC addresses (frames) | IP addresses (packets) |
| IP address | Not needed to forward traffic | One per interface |
| OSI layer | Layer 2 | Layer 3 |

- A switch learns which MAC address is behind which port, and sends each frame only to the right port.
- A router has one interface per network. Each interface takes an address from the network it is connected to, and two interfaces cannot be in overlapping networks.
- A link between two routers needs only 2 addresses, so `/30` is common there.

#### OSI model layers

A conceptual model ("blueprint") that organizes how network communication works into 7 layers, each with its own role.

| Layer | Name | Role | Unit of data | Examples |
|---|---|---|---|---|
| 7 | Application | Network services for applications | Data | HTTP, DNS, SSH |
| 6 | Presentation | Data format, encoding, encryption | Data | TLS, UTF-8 |
| 5 | Session | Opening, keeping and closing sessions | Data | RPC |
| 4 | Transport | End-to-end delivery between programs (ports) | Segment / Datagram | TCP, UDP |
| 3 | Network | Logical addressing and routing between networks | Packet | IP, ICMP, **router** |
| 2 | Data link | Delivery between devices on the same network | Frame | Ethernet, MAC, **switch** |
| 1 | Physical | Sending bits as signals | Bit | Cables, radio waves |

The TCP/IP model, used on the real Internet, groups these into 4 layers: Application (5-7), Transport (4), Internet (3) and Link (1-2).

### References

- [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 1918 – Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 – Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
### Use of AI

AI (Claude) was used to:

- translate the subject into Japanese and explain concepts I did not understand (subnet masks, block sizes, routing),
- write this README.

All levels were solved by me, and the answers were checked in the training interface.
