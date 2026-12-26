**CISCO PACKET TRACER** · [NULLPHANTOM](https://github.com/nullphantom26)

# Network topologies

Follow a frame across the network. Each guide includes a wiring plan, a configuration you can reproduce and a question to investigate in Simulation mode.

| Topology | Build | Investigate |
|---|---|---|
| [01 · Logical bus](bus/) | Four PCs and one Ethernet hub | Why can a third PC receive a signal meant for another host? |
| [02 · Star](star/) | Four PCs and a Cisco 2960 | How does the switch choose a port for a known destination? |
| [03 · Ring](ring/) | Four switches and four PCs | How does STP restore connectivity after a link fails? |
| [04 · Tree](tree/) | Three switches and two branches | Which PCs can still communicate after an uplink fails? |
| [05 · Mesh](mesh/) | Four switches and six inter-switch links | How can PC2 stay reachable after two links fail? |
| [06 · Hybrid](hybrid/) | Four switches in a ring with eight PCs | Why does PC4 survive a ring break but lose connectivity when its own cable fails? |

[Start with the hub →](bus/)

## Learning path

[Bus](bus/) → [Star](star/) → [Ring](ring/) → [Tree](tree/) → [Mesh](mesh/) → [Hybrid](hybrid/)

Open any guide above to build the network and follow a frame in Simulation mode.

![Bus practical with four PCs connected to Hub0](bus/images/01-hub.png)
