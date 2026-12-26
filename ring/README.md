[← All topologies](../README.md) · [Previous practical · Star](../star/)

# Ring topology and Spanning Tree Protocol

**Why does a working Ethernet ring have an amber port?** Build a ring of four Cisco 2960 switches, identify the path that Spanning Tree Protocol (STP) keeps in reserve, then disconnect an active link and watch the port change roles.

## 1 · Build the physical ring

![Four switches form a diamond, with one PC attached to each and an amber port near Switch2](images/01-ring.webp)

Place four **2960-24TT** switches and four **PC-PT** devices in Cisco Packet Tracer. Use copper straight-through cables from each PC’s FastEthernet0 to Fa0/1 on its switch. Use copper crossover cables for the four links below.

| From | To |
|---|---|
| Switch0 Fa0/2 | Switch1 Fa0/3 |
| Switch1 Fa0/2 | Switch2 Fa0/3 |
| Switch2 Fa0/2 | Switch3 Fa0/3 |
| Switch3 Fa0/2 | Switch0 Fa0/3 |

Keep the ports in VLAN 1. Under **Desktop → IP Configuration → Static**, use this example plan with mask `255.255.255.0`. Leave the gateway blank because all PCs share a subnet.

| Host | Connected to | IPv4 |
|---|---|---|
| PC0 | Switch0 | 192.168.10.1 |
| PC1 | Switch1 | 192.168.10.2 |
| PC2 | Switch2 | 192.168.10.3 |
| PC3 | Switch3 | 192.168.10.4 |

Wait for STP to settle. The cables form a ring, but the switches build a loop-free forwarding tree. An amber indicator can also appear during startup, so check the CLI before deciding what it means.

## 2 · Identify the blocked port

Open **Switch2 → CLI** and enter:

```text
enable
show spanning-tree
```

![Switch2 lists Fa0/3 as Root FWD and Fa0/2 as Altn BLK for VLAN 1](images/02-blocked.webp)

Read the VLAN 1 interface table from the capture.

| Switch2 port | Role and state | What it does |
|---|---|---|
| Fa0/3 | Root FWD | Forwards toward the root through Switch1 |
| Fa0/1 | Desg FWD | Connects PC2 to the network |
| Fa0/2 | Altn BLK | Keeps the path through Switch3 in reserve |

The amber port still receives STP control messages. Blocking ordinary frames here prevents broadcasts from circulating around the ring.

## 3 · Find the root bridge

Run the same commands on **Switch0**. Look for the line **This bridge is the root**.

![Switch0 identifies itself as the root bridge and lists three designated forwarding ports](images/03-root.webp)

Switch0’s bridge address, `0001.63A4.0D23`, matches the Root ID address on Switch2. The active path from Switch2 is **Switch2 → Switch1 → Switch0**.

> STP elects the switch with the lowest bridge ID. Your device addresses may differ. If another port blocks, trace your own root path and choose an active inter-switch link for the next step.

## 4 · Disconnect the active link

Save a copy as `Ring-Topology.pkt`. In the simulated network, check connectivity from PC0 to PC2, then remove only the cable between Switch1 and Switch2. Leave the PC cables connected. Wait for STP to recalculate and repeat the same command from PC0.

```text
ping 192.168.10.3
```

![The Switch1 to Switch2 cable is absent and the command prompt shows replies from 192.168.10.3](images/04-link-loss.webp)

The capture shows replies with the link removed. A single successful test after recovery cannot tell us how long the transition took.

## 5 · Verify the alternate path

On Switch2, run `show spanning-tree` again. Compare the root port with step 2.

![Switch2 now lists Fa0/2 as Root FWD and Fa0/3 is absent from the active table](images/05-recovery.webp)

| Switch2 observation | Ring intact | After link loss |
|---|---|---|
| Fa0/3 | Root FWD | Link removed |
| Fa0/2 | Altn BLK | Root FWD |
| Path to Switch0 | Via Switch1 | Via Switch3 |
| Root path cost | 38 | 38 |

**Why did the cost stay at 38?** Both paths cross two Fast Ethernet links, each with a cost of 19. The path changed while the root and total cost stayed the same.

Reconnect the removed cable, wait for STP to settle and check which port blocks again. Use the CLI to confirm that the restored ring still has a loop-free forwarding path.
