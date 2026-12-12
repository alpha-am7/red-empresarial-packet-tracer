# Simulated Enterprise Network in Cisco Packet Tracer

🇪🇸 [Leer en español](README.es.md)

A two-site network (headquarters and branch) with simulated internet access. I built it to practice and demonstrate CCNA topics: VLAN segmentation, routing, basic security and network services.

![Network topology](img/topologia.png)

## What it includes

- **VLANs and 802.1Q trunks** to separate Sales, IT and Servers.
- **Router-on-a-stick** to route between VLANs over a single link.
- **DHCP** at both sites.
- **OSPF** between headquarters and branch.
- **Extended ACL** that prevents Sales from initiating traffic to IT.
- **Port security** (sticky MAC) on the switches.
- **SSH** to manage the routers.
- **Web and DNS server** in its own VLAN.
- **NAT with PAT** toward a simulated ISP router.

## Equipment

3 Cisco 2911 routers, 3 Cisco 2960 switches, 6 PCs and 1 server.

## Addressing

| Network | Subnet | Gateway | Notes |
| --- | --- | --- | --- |
| VLAN 10 Sales | 192.168.10.0/24 | 192.168.10.1 | DHCP |
| VLAN 20 IT | 192.168.20.0/24 | 192.168.20.1 | DHCP |
| VLAN 40 Servers | 192.168.40.0/24 | 192.168.40.1 | Server with static IP 192.168.40.10 |
| Branch | 192.168.30.0/24 | 192.168.30.1 | DHCP from R-SUCURSAL |
| HQ to branch | 10.0.0.0/30 | n/a | Router-to-router link (OSPF) |
| HQ to ISP | 203.0.113.0/30 | n/a | Link to the simulated ISP |
| Simulated internet | 8.8.8.8/32 | n/a | R-ISP loopback |

## How it is configured

### VLANs and router-on-a-stick

PC ports are access ports and links between network devices are trunks. R-MATRIZ has one subinterface per VLAN, and its IP address is each network's gateway.

```
interface gigabitethernet0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
```

![VLANs on SW-A](img/vlans.png)

### OSPF

The two routers advertise their networks to each other. The link between them is declared point-to-point, and R-MATRIZ distributes the default route toward the ISP.

```
router ospf 1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface gigabitethernet0/0.10
```

![OSPF neighbor and learned route](img/ospf.png)

### ACL between VLANs

Sales cannot reach IT. The list is applied inbound on the Sales subinterface, as close to the source as possible.

```
ip access-list extended VENTAS-A-TI
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
interface gigabitethernet0/0.10
 ip access-group VENTAS-A-TI in
```

![ACL in action](img/acl.png)

### Port security

Each access port accepts a single MAC address, learned automatically. If a different one appears, the port is shut down.

```
interface range fastethernet0/1 - 2
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

![Port security](img/port-security.png)

### SSH

Encrypted remote management of the routers, with a local user and SSH-only remote lines. The lab passwords are for practice only and are not published.

![SSH connection](img/ssh.png)

### Web and DNS server

The server sits in VLAN 40 with a static IP. It serves a web page and a DNS record that resolves `www.alphasolutions.local` to its IP. Both DHCP pools hand out that IP as the DNS server.

![Web page by name](img/web-dns.png)

### NAT with PAT

Private addresses reach the internet through a single public IP, and each connection is told apart by its port. The ISP does not know about the private networks.

```
ip nat inside source list 1 interface gigabitethernet0/2 overload
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

![NAT and internet access](img/nat.png)

## Tests performed

| Test | Result |
| --- | --- |
| Ping between VLANs (IT to Sales) | Replies; a TTL of 127 indicates one router in the path |
| Ping from headquarters to branch | Replies with TTL 126 (two routers) |
| Sales to IT | Blocked by the ACL |
| `show ip ospf neighbor` | Neighbor in FULL state |
| `show port-security address` | One SecureSticky MAC per port |
| SSH to both routers | Connects successfully |
| Web page by IP and by name | Loads correctly |
| Ping to 8.8.8.8 from both sites | Replies, with NAT translation |

## How to open it

1. Install [Cisco Packet Tracer](https://www.netacad.com/) (requires a free Cisco Networking Academy account).
2. Open `red-empresarial-simulada.pkt`.

## What I learned

Building the network in phases (VLANs, routing, security and services) and verifying each one with tests before moving on. I also debugged several real problems: a stuck OSPF state, RSA keys for SSH, and a switch connected to the wrong place.

## Planned improvements

- Switch redundancy with EtherChannel or spanning tree.
- SSH on the switches with a management VLAN.
- An ACL limiting access to the servers VLAN to HTTP and DNS.
- Automation with Python.

---

Author: Alan Moisés Alfaro Muñoz · [GitHub](https://github.com/alpha-am7)
