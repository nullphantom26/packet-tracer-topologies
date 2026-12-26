[← All topologies](../README.md) · [Previous practical · Logical bus](../bus/)

# Star topology with a Cisco 2960

**When PC0 sends a frame to PC1, how does Switch0 know which cable to use?** Build a four-PC star, watch the switch learn MAC addresses, then trace a request and reply.

## 1 · Build the star

![Four PCs connected individually to a central 2960-24TT switch](images/01-star.webp)

Place one **2960-24TT** switch and four **PC-PT** devices in Cisco Packet Tracer. Use four **Copper Straight-Through** cables. Connect each PC’s FastEthernet0 interface to its own switch port and wait for the links to turn green.

Use this example plan under **Desktop → IP Configuration → Static**. Set every subnet mask to `255.255.255.0`. Leave the gateway blank for this local test. Keep the switch ports in the default VLAN 1.

| PC | Switch0 port | IPv4 address |
|---|---|---|
| PC0 | Fa0/1 | 192.168.10.1 |
| PC1 | Fa0/2 | 192.168.10.2 |
| PC2 | Fa0/3 | 192.168.10.3 |
| PC3 | Fa0/4 | 192.168.10.4 |

## 2 · Watch the MAC table fill up

In this Packet Tracer project, open **Switch0 → CLI**. Start with an empty dynamic table.

```text
enable
clear mac-address-table dynamic
show mac-address-table
```

In Realtime mode, open **PC0 → Desktop → Command Prompt**. Generate traffic with all three peers so the switch can learn from their replies.

```text
ping 192.168.10.2
ping 192.168.10.3
ping 192.168.10.4
```

Run `show mac-address-table` again on Switch0.

![Switch0 CLI showing an empty table followed by four dynamic VLAN 1 entries](images/02-mac-table.webp)

The lower table shows four **DYNAMIC** entries, one on each port from Fa0/1 to Fa0/4. Switch0 learns the **source MAC** of each incoming frame on the port where it arrived. To identify PC1’s entry, compare its physical address from `ipconfig /all` with the table. Your MAC addresses may differ.

## 3 · Follow the frame to PC1

Switch to **Simulation** mode. In **Edit Filters**, select ARP and ICMP. Choose **Add Simple PDU**, click PC0 first and PC1 second, then use **Capture/Forward**.

![Packet Tracer simulation with an envelope at PC1](images/03-pc1.webp)

Open the event at PC1. Check **Inbound PDU Details** for an ICMP Echo Request (type 8). With PC1’s MAC already learned, Switch0 looks up the **destination MAC** in VLAN 1 and forwards the frame only to PC1’s port. If an ARP request appears first, follow it separately. Broadcasts also reach PC2 and PC3.

## 4 · Trace the return path to PC0

![Packet Tracer simulation with an envelope at PC0](images/04-pc0.webp)

Advance to PC0 and inspect the inbound event. Look for an ICMP Echo Reply (type 0) with source IP `192.168.10.2` and destination IP `192.168.10.1`. The envelope marks the event location. Use the packet details to confirm its type.

## Compare with the hub

Both layouts have a central device. The hub repeats signals on every other port. The switch forwards a known unicast frame to the learned port. If the destination is unknown, the switch floods the frame to the other forwarding ports in that VLAN.

**Try one change.** Disconnect PC3’s cable and repeat the PC0-to-PC1 test. Their path still goes through Switch0, so it should keep working. What would happen if Switch0 lost power?

Save your project as `Star-Topology.pkt`.
