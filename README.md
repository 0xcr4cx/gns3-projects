# GNS3 networking labs

Seven labs that start with two PCs on a switch and end with an eight-router network running EIGRP, OSPF and BGP, with a firewall rule between its two halves. I built them in GNS3 with emulated Cisco routers for the F29-DC module at Heriot-Watt University.

Each worksheet has my configuration, screenshots and notes on what worked and why.

## The final network

```mermaid
flowchart LR
    subgraph A["Topology A: EIGRP, AS 100"]
        R1 --- R2 --- R3 --- R4
    end
    subgraph B["Topology B: OSPF, AS 200"]
        R5 --- R6
        R5 --- R7
        R6 --- R8
        R7 --- R8
    end
    R4 -- "BGP" --- R5
```

Each router also has its own switch and three or four PCs: 30 PCs in total. Topology A is a chain, so one broken link splits it. Topology B is a ring, so traffic has a second way round.

## Labs

| Lab | What I did | Files |
|---|---|---|
| 1 | Subnets and VLANs, then compared what Wireshark sees on a switch and on a hub | [Worksheet](./worksheet/F29-DC%20LAB%201%20Worksheet.pdf) · [switch](./labOne-a.gns3) · [hub](./labOne-b.gns3) |
| 2 | Connected two networks through a Cisco router and fixed a missing default gateway | [Worksheet](./worksheet/F29-DC%20LAB%202%20Worksheet.pdf) · [project](./labTwo-a.gns3) |
| 3 | Static routes across three routers, then RIP | [Worksheet](./worksheet/F29-DC%20LAB%203%20Worksheet.pdf) · [project a](./labThree-a.gns3) · [project b](./labThree-b.gns3) |
| 4 | DHCP and NAT, with captures from both sides of the router to see the source address change | [Worksheet](./worksheet/F29-DC%20LAB%204%20Worksheet.pdf) · [project](./labFour-a.gns3) |
| 5 | Built the chain and the ring, then broke a link in each to compare them | [Worksheet](./worksheet/F29-DC%20LAB%205%20Worksheet.pdf) · [project](./labFive-a.gns3) |
| 6 | EIGRP, OSPF and BGP, with routes redistributed between them | [Worksheet](./worksheet/F29-DC%20LAB%206%20Worksheet.pdf) · [project](./labsix-a.gns3) |
| 7 | ACL firewall, IPv6 static routes and BGP route filtering, on the Lab 6 network | [Worksheet](./worksheet/F29-DC%20LAB%207%20Worksheet.pdf) |

## Start here: the firewall rule in Lab 7

The goal was to stop one network pinging another without blocking anything else. This access list is applied to traffic coming into R4:

```text
Extended IP access list 100
    10 deny icmp 192.168.1.0 0.0.0.255 172.16.4.0 0.0.0.255
    20 permit ip any any
```

I checked it three ways:

- **The ping failed for the right reason.** PC1 got "Communication administratively prohibited" from R4, which means a filter blocked it, not a missing route.
- **The rule's counter showed matches,** so packets were reaching the deny line.
- **A traceroute still reached the destination,** so routing was working and only the ping was blocked.

## Why this matters for SOC work

- **Where you capture matters.** On a switch, PC3 couldn't see traffic between PC1 and PC2. On a hub, it could.
- **NAT changes who traffic seems to come from.** The same ping showed a private source address on one side of the router and a public one on the other.
- **A failed connection has more than one cause.** A missing gateway, a missing return route and a firewall rule each needed a different fix.

## Opening the projects

You need [GNS3](https://www.gns3.com) and your own Cisco 2691 IOS image, which I can't share. I used GNS3 2.2.61 and `c2691-adventerprisek9-mz.124-25d`.

The `.gns3` files contain the topologies only. The router configurations aren't included, so use the worksheets to set them up.
