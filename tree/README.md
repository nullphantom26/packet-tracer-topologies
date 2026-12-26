[← All topologies](../README.md) · [Previous practical · Ring](../ring/)

# Tree topology · What survives an uplink failure?

PC0 can reach PC1 but loses contact with PC3. Both destinations are in the same subnet. To explain the difference, trace the cables each conversation needs.

## 1 · Build two branches

![Switch0 connects two 2950-24 access switches, each serving two PCs](images/01-tree.webp)

Place three **Cisco 2950-24** switches and four **PC-PT** devices in Packet Tracer. Switch0 connects the branches. Switch1 serves PC0 and PC1, while Switch2 serves PC2 and PC3.

Use this example wiring plan. Keep all ports in VLAN 1.

| From | To | Copper cable |
|---|---|---|
| Switch0 Fa0/1 | Switch1 Fa0/24 | Crossover |
| Switch0 Fa0/2 | Switch2 Fa0/24 | Crossover |
| PC0 and PC1 FastEthernet0 | Switch1 Fa0/1 and Fa0/2 respectively | Straight-through |
| PC2 and PC3 FastEthernet0 | Switch2 Fa0/1 and Fa0/2 respectively | Straight-through |

On each PC, open **Desktop → IP Configuration → Static**. Assign PC0 through PC3 the addresses `192.168.10.1` through `192.168.10.4` in order. Use mask `255.255.255.0` and leave the gateway blank. Wait for green links.

## 2 · Compare local and cross-branch traffic

Open **PC0 → Desktop → Command Prompt**. Test all three peers before removing a cable.

```text
ping 192.168.10.2
ping 192.168.10.3
ping 192.168.10.4
```

![PC0 reaches .2 and .3 after correcting an incomplete address](images/02-connectivity.webp)

The short address `168.10.3` in the capture is missing the first octet. Use `192.168.10.3` to test PC2.

| Destination | Path for a known unicast frame |
|---|---|
| PC1 | PC0 → Switch1 → PC1 |
| PC3 | PC0 → Switch1 → Switch0 → Switch2 → PC3 |

In Simulation mode, follow an ICMP Echo Request after the switches have learned the addresses. An initial ARP broadcast can travel farther than the unicast request.

## 3 · Read the MAC table on Switch0

Open **Switch0 → CLI** and run:

```text
enable
show mac-address-table
```

![Switch0 shows five dynamic VLAN 1 entries across two ports](images/03-mac-table.webp)

The table shows two addresses on Fa0/1 and three on Fa0/2. Each uplink carries frames from multiple sources. Switch0 learns each source MAC on the port where its frame arrived. To identify a specific PC, compare its `ipconfig /all` physical address with the table. Five entries alone do not establish that five PCs are connected.

## 4 · Disconnect the right branch

Save the intact project as `Tree-Topology.pkt`. Remove only the cable between Switch0 and Switch2. From PC0, repeat the pings to .2 and .4.

![Switch2 has lost its uplink while its two local PC links remain active](images/04-uplink.webp)

Read the newest .4 test at the bottom. It is still running here. The earlier replies higher in the window belong to the baseline. PC0 and PC1 still share Switch1, but there is no alternate path to Switch2.

## 5 · Disable the remaining uplink

In this Packet Tracer project, open Switch0’s privileged prompt (`Switch#`) and disable both branch ports. The right cable is still disconnected.

```text
configure terminal
interface range fa0/1 - 2
shutdown
end
```

![Switch0 reports both ports administratively down. PC0 shows a timeout to .4 and replies from .2](images/05-shutdown.webp)

The terminal history shows that .4 timed out while .2 replied. Repeat both checks after shutdown to verify the final state. Then try PC2 to PC3 on the isolated right branch. These are the expected paths while the access switches remain powered.

| Test | Expected result | Reason |
|---|---|---|
| PC0 → PC1 | Reachable | Both use Switch1 |
| PC0 → PC3 | Unreachable | The only path between branches is broken |
| PC2 → PC3 | Reachable | Both use Switch2 |

## Restore the tree

Reconnect Switch0 Fa0/2 to Switch2 Fa0/24. From Switch0’s privileged prompt, re-enable both ports.

```text
configure terminal
interface range fa0/1 - 2
no shutdown
end
```

Wait for both uplinks to turn green. From PC0, repeat the test to .4. If it still fails, check both the cable and the administrative state of each uplink.

**Compare with the [ring](../ring/).** The ring had another path available when one link failed. In this tree, each branch has only one uplink. A local conversation can continue even when the branches lose contact.
