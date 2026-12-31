# Experiment 1(b): Bus Topology using Cisco Packet Tracer

## Aim
To design and simulate a Bus Topology using hubs connected in a linear backbone with multiple PCs in Cisco Packet Tracer, and verify connectivity using ICMP (Ping/PDU).

## Components Used
* 3 × Hubs (`Hub0`, `Hub1`, `Hub2`)
* 6 × PCs (`PC0` to `PC5`)
* Copper Cross-Over Cables (between hubs)
* Copper Straight-Through Cables (between hubs and PCs)

## Output / Simulation
![Experiment 1(b) Output](experiment-1b-output.png)

## Observation
ICMP packet transmission was verified in Simulation Mode across the backbone:
* `PC1` → `PC4`: **Successful** (`Time: 0.000s`, Type: `ICMP`)

Because hubs operate at the Physical Layer (Layer 1) and broadcast incoming signals to all connected ports, packets sent from `PC1` are propagated across `Hub1`, `Hub0`, and `Hub2` to reach `PC4`.

## Files
* `experiment-1b.pkt` – Cisco Packet Tracer simulation file
