[← Network topologies](../README.md) / **Bus**

# Logical bus topology with an Ethernet hub

Send a ping from PC0 to PC1 and watch PC2. Can a device receive a signal without being the destination?

## 1 · Wire the network

![Hub0 connected to four PCs in Packet Tracer Simulation mode](images/01-hub.png)

In Cisco Packet Tracer, place **one Hub-PT** from Network Devices → Hubs and **four PC-PTs** from End Devices. Select Copper Straight-Through. Connect each PC's FastEthernet0 to a different free Ethernet port on Hub0. Wait for green link indicators.

The cables form a **physical star**. The hub repeats incoming signals on every other port, so the four PCs share one collision domain. This models a **logical bus** without a coaxial backbone.

## 2 · Assign IPv4 addresses

On each PC open **Desktop → IP Configuration → Static**. Use this example plan. Leave gateway and DNS blank because all four PCs communicate by IP on the same subnet.

| Device | IPv4 | Subnet mask |
|---|---|---|
| PC0 | 192.168.10.1 | 255.255.255.0 |
| PC1 | 192.168.10.2 | 255.255.255.0 |
| PC2 | 192.168.10.3 | 255.255.255.0 |
| PC3 | 192.168.10.4 | 255.255.255.0 |

## 3 · Read an ARP request

Select **Simulation → Edit Filters** and keep ARP and ICMP visible. On PC0 open **Desktop → Command Prompt** and run:

```text
arp -d
ping 192.168.10.2
```

Use **Capture/Forward** to advance one event at a time. Open an ARP event at PC1 and select **Inbound PDU Details**.

![PC1 receives a broadcast ARP request with matching sender and target IP addresses](images/02-arp.png)

| Field in this capture | Meaning |
|---|---|
| Ethernet destination FFFF.FFFF.FFFF | Broadcast to the local segment |
| ARP opcode 0x0001 | Request |
| Sender and target IP both 192.168.10.1 | The sender is asking about its own address |

For the lookup triggered by the example ping, look for **target IP 192.168.10.2**. The screenshot shows a different ARP event. A switch also forwards broadcasts within a VLAN, so this event alone cannot distinguish a hub from a switch.

## 4 · Verify connectivity

Advance until the command finishes. Check for replies from the intended address, then run `arp -a` on PC0 and find the MAC address associated with .2.

![PC0 command prompt showing the repeat test to 192.168.10.2](images/03-ping.png)

The displayed test confirms reachability to .2. To check the other two PCs, repeat the test with .3 and .4.

## 5 · Follow a unicast frame

Ping .2 again while its ARP entry is present. Follow the ICMP Echo Request through Hub0 to PC2. Compare the Ethernet destination with PC2's MAC address. The hub repeats the signal, but PC2 normally discards the frame because the address belongs to PC1. The frame remains unicast.

**Try a switch next.** Replace Hub0 with a 2960, keep the addresses and repeat the ping after the switch learns PC1's MAC address. Check whether the Echo Request still appears at PC2.

Save the original project as `Bus-Topology.pkt` before changing devices.
