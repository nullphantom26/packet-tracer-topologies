[← All topologies](../README.md) · [Previous practical · Mesh](../mesh/)

# Hybrid topology · A ring of stars

**Which cable can you unplug without isolating PC4?** Build a switched Ethernet ring with two PCs on each switch. Compare a broken link between switches with a broken cable to a single PC.

## 1 · Build the network

![Four 2950-24 switches form a diamond with two PCs on each switch](images/01-hybrid.webp)

Place four **Cisco 2950-24** switches and eight **PC-PT** devices in Packet Tracer. Each switch sits at the center of a small star. Four links join the switches in a physical ring.

Use this example port and address plan. Connect each PC’s FastEthernet0 to its switch with a copper straight-through cable. Under **Desktop → IP Configuration → Static**, set the mask to `255.255.255.0`. Leave the gateway blank and keep all ports in VLAN 1.

| Switch | Fa0/1 | Fa0/2 |
|---|---|---|
| Switch0 · top | PC0 · 192.168.10.1 | PC1 · 192.168.10.2 |
| Switch1 · left | PC2 · 192.168.10.3 | PC3 · 192.168.10.4 |
| Switch2 · right | PC4 · 192.168.10.5 | PC5 · 192.168.10.6 |
| Switch3 · bottom | PC6 · 192.168.10.7 | PC7 · 192.168.10.8 |

Complete the ring with four copper crossover cables.

| From | To |
|---|---|
| Switch0 Fa0/3 | Switch1 Fa0/3 |
| Switch1 Fa0/4 | Switch3 Fa0/3 |
| Switch3 Fa0/4 | Switch2 Fa0/4 |
| Switch2 Fa0/3 | Switch0 Fa0/4 |

Wait for Spanning Tree Protocol (STP) to settle. Save the intact project as `Hybrid-Topology.pkt` so you can repeat each experiment from the same starting point.

## 2 · Establish a baseline

On **PC0 → Desktop → Command Prompt**, test a local peer and a host on each of the other three switches.

```text
ping 192.168.10.2
ping 192.168.10.3
ping 192.168.10.5
ping 192.168.10.7
```

![PC0 receives replies from PC1 and PC2 before starting the PC4 test](images/02-baseline.webp)

Confirm that all four destinations reply before changing any cables. The image shows the first two results and the start of the third test.

## 3 · Locate the standby link

Open **Switch1 → CLI** and run:

```text
enable
show spanning-tree
```

![Switch1 VLAN 1 table showing Fa0/3 blocked and Fa0/4 forwarding toward the root](images/03-switch1.webp)

| Switch1 port | Captured role and state | Meaning |
|---|---|---|
| Fa0/3 | Altn BLK | The link toward Switch0 is on standby for VLAN 1. |
| Fa0/4 | Root FWD | The active path toward the root runs through Switch3. |
| Fa0/1 and Fa0/2 | Desg FWD | Both PC links forward traffic. |

STP keeps the physical ring loop-free by blocking ordinary traffic at one end of a redundant link. Bridge IDs can vary, so check the CLI in your own project. If the link you remove is already blocked, you may see no change in the active path.

## 4 · Break the ring

Remove only the **Switch0–Switch2** cable. Wait for STP to settle. Repeat the baseline tests and run `show spanning-tree` on Switch1 again. With the original roles above, check that Fa0/3 now forwards traffic.

![The upper-right link is missing and PC0 receives replies from .3, .5 and .7](images/04-ring-break.webp)

PC4 still has a path to PC0. With the direct link gone, the only remaining route through the switches is **PC0 → Switch0 → Switch1 → Switch3 → Switch2 → PC4**. Use Simulation mode and follow an ICMP Echo Request to verify it. The replies show reachability after the break. They do not measure recovery time.

## 5 · Restore the ring, then isolate PC4

**Reconnect Switch0 to Switch2 first.** Wait for STP to settle and verify that PC4 answers again. Now remove only the cable between PC4 and Switch2. From PC0, run:

```text
ping 192.168.10.5
ping 192.168.10.6
ping 192.168.10.7
```

![PC4 is disconnected while PC5 remains on Switch2. PC0 sees timeouts for .5 and replies from .6 and .7](images/05-pc4.webp)

PC5 is the most useful comparison because it shares Switch2 with PC4. Its replies show that PC0 can still reach that switch’s branch. PC4 has only one cable, so STP cannot provide another path to it.

| Cable removed | PC4 from PC0 | Explanation |
|---|---|---|
| Switch0–Switch2 | Reachable after convergence | The other side of the ring connects the switches. |
| Switch2–PC4 | Unreachable | The PC has lost its only connection. |

Reconnect PC4 to Switch2 Fa0/1, wait for forwarding and repeat the .5 test. Compare the result with the [Star](../star/) and [Ring](../ring/) practicals to see how each part of the hybrid behaves.
