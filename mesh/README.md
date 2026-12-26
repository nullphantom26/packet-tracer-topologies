[← All topologies](../README.md) · [Previous practical · Tree](../tree/)

# Full mesh topology · Six physical links, three forwarding links

**Can PC0 still reach PC2 after you remove two of Switch2’s three uplinks?** Build a four-switch Ethernet mesh, inspect Spanning Tree Protocol (STP), then test the links one at a time.

## 1 · Connect every pair of switches

![Four Cisco 2950-24 switches form a diamond with both diagonals connected and one PC per switch](images/01-full-mesh.webp)

Place four **2950-24** switches and four **PC-PT** devices in Cisco Packet Tracer. A full mesh of four switches needs **4 × 3 ÷ 2 = 6** inter-switch cables. The two diagonals cross without joining. Only the switches form the mesh. Each PC uses one access link.

Use the following example port plan with copper crossover cables or automatic cable selection.

| From | To | Position |
|---|---|---|
| Switch0 Fa0/1 | Switch1 Fa0/1 | Upper left |
| Switch0 Fa0/2 | Switch3 Fa0/1 | Vertical |
| Switch0 Fa0/3 | Switch2 Fa0/1 | Upper right |
| Switch1 Fa0/2 | Switch2 Fa0/2 | Horizontal |
| Switch1 Fa0/3 | Switch3 Fa0/2 | Lower left |
| Switch2 Fa0/3 | Switch3 Fa0/3 | Lower right |

Connect each PC’s FastEthernet0 to Fa0/4 on the matching switch with copper straight-through cable. Keep all ports in VLAN 1. Open **Desktop → IP Configuration → Static** on each PC.

| PC | Switch | IPv4 address |
|---|---|---|
| PC0 | Switch0 | 192.168.10.1 |
| PC1 | Switch1 | 192.168.10.2 |
| PC2 | Switch2 | 192.168.10.3 |
| PC3 | Switch3 | 192.168.10.4 |

Use mask `255.255.255.0` and leave the gateway blank for this local network. Save the intact project as `Mesh-Topology.pkt`.

## 2 · Establish a baseline

Wait for STP to settle. On **PC0 → Desktop → Command Prompt**, run all three commands. Repeat them after each change.

```text
ping 192.168.10.2
ping 192.168.10.3
ping 192.168.10.4
```

![PC0 receives replies from .2 and .3 while the full mesh is connected](images/02-baseline.webp)

The last line in this capture contains only the address. Include the word `ping` before `192.168.10.4` to complete the baseline.

## 3 · Find the standby port

Open **Switch0 → CLI** and run:

```text
enable
show spanning-tree
```

![Switch0 VLAN 1 output with Fa0/1 as the root port and Fa0/3 blocked](images/03-stp.webp)

| Switch0 interface | Captured state | Meaning |
|---|---|---|
| Fa0/1 | Root FWD | Best path toward the root bridge, cost 19 |
| Fa0/2 and Fa0/4 | Desg FWD | Forwarding on their respective segments |
| Fa0/3 | Altn BLK | Standby port that prevents a forwarding loop |

For a connected four-switch VLAN, STP keeps three inter-switch links forwarding end to end. The other three have a blocked end. Check all four switches to locate them. Port roles depend on bridge IDs and cabling, so your output may differ.

## 4 · Remove the horizontal link

Delete only **Switch1 ↔ Switch2**. Wait for STP to settle, repeat the pings and inspect Switch0 and Switch3 again.

![Five links remain. The horizontal link is gone and the amber indicator appears on Switch3 toward Switch2](images/04-first-link.webp)

The direct Switch0–Switch2 link now shows green at both ends. To check whether PC0 uses it, select **Simulation → Edit Filters → ICMP**. Ping .3 again and use **Capture/Forward** to follow the Echo Request. A reply confirms reachability but does not identify the intermediate switches.

## 5 · Remove the upper-right link

Keep the first cable disconnected. Remove **Switch0 ↔ Switch2** and repeat the checks after convergence.

![Four inter-switch links remain. Switch2 has only one inter-switch connection, through Switch3](images/05-second-link.webp)

Switch2 now connects to the rest of the network only through Switch3. Any frame that reaches PC2 from another switch must cross **Switch3 → Switch2**. Trace the frame to learn how it reaches Switch3.

| Stage | Physical links between switches | Switch2 neighbors |
|---|---:|---|
| Full mesh | 6 | Switch0, Switch1, Switch3 |
| First link removed | 5 | Switch0, Switch3 |
| Second link removed | 4 | Switch3 |

The last two captures show replies from .2, .3 and .4. They do not measure how long recovery took. Switch2 now has a single point of failure even though the other three switches still form a triangle.

**Restore the lab.** Reconnect both cables using the port plan, wait for STP to settle and compare the VLAN 1 roles with your baseline. For a final check, repeat all three pings.
