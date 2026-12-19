# OSPF Configuration and Header Analysis

Course project for **COS372 Network Simulation**, King Saud University, Fall 2026 (Project 5: OSPF header).

Four Cisco routers in GNS3 run **OSPF in area 0** over `/20` subnets with configured interface costs. OSPF traffic on the **R1–R2 link** was captured in **Wireshark**, and the Hello and Link State Update messages were decoded field by field. The captured values were then checked against the routers' own OSPF output and compared with the textbook header formats (Forouzan, chapter 11).

![Topology – captured link in red](images/topology.png)

## Setup

| Item | Details |
|---|---|
| Routers | R1–R4, OSPF process 1, area 0 |
| Router IDs | R1 `189.9.112.1`, R2 `189.9.144.1`, R3 `189.9.160.1`, R4 `189.9.160.2` |
| Captured link | R1 f0/1 `189.9.80.1` ↔ R2 f0/1 `189.9.80.2` (`189.9.80.0/20`, cost 1) |
| Capture file | [`capture/ospf_r1_r2_hello_lsu.pcapng`](capture/ospf_r1_r2_hello_lsu.pcapng) – open it in Wireshark |

## What the capture shows

| Packet type | Frames |
|---|---|
| Hello | 7–27, then every 10 s (e.g. 85, 88) |
| Database Description | 28–33 |
| LS Request | 32, 35 |
| LS Update | 34–58 (frame 52 = R1's Router-LSA) |
| LS Acknowledge | 44, 49, 60, 62 |

## Frame 52 – Link State Update from R1

`189.9.80.1 → 224.0.0.6` (AllDRouters), 134 bytes.

| Part | Field | Value |
|---|---|---|
| OSPF common header (24 B) | Version / Type / Length | 2 / 4 (LS Update) / 100 |
| | Router ID / Area | 189.9.112.1 / 0.0.0.0 |
| | Checksum / Auth type | 0x3d1e / 0 (Null) |
| LS Update | Number of LSAs | 1 |
| LSA header (20 B) | Type / Link State ID / Advertising router | 1 (Router-LSA) / 189.9.112.1 / 189.9.112.1 |
| | Sequence / Checksum / Length | 0x80000004 / 0x12ae / 72 |
| Router-LSA | Number of links | 4 |

The four links inside the LSA:

| # | R1 interface | Link type | Link ID | Link data | Metric |
|---|---|---|---|---|---|
| 1 | f2/0 | 2 – Transit | 189.9.112.2 (DR, R4) | 189.9.112.1 | 2 |
| 2 | f1/0 | 2 – Transit | 189.9.96.2 (DR, R3) | 189.9.96.1 | 2 |
| 3 | f0/1 | 2 – Transit | 189.9.80.2 (DR, R2) | 189.9.80.1 | 1 |
| 4 | f0/0 | 3 – Stub | 189.9.32.0 (LAN) | 255.255.240.0 | 1 |

LSA length check: 72 = 20 (header) + 4 (flags + number of links) + 4 × 12 (links).

## Hello messages – frames 85 (R1) and 88 (R2)

| Field | Frame 85 (R1) | Frame 88 (R2) |
|---|---|---|
| Source → destination | 189.9.80.1 → 224.0.0.5 | 189.9.80.2 → 224.0.0.5 |
| Router ID | 189.9.112.1 | 189.9.144.1 |
| Network mask | 255.255.240.0 | 255.255.240.0 |
| Hello / dead interval | 10 s / 40 s | 10 s / 40 s |
| Options / priority | 0x12 (E, L) / 1 | 0x12 (E, L) / 1 |
| DR / BDR | 189.9.80.2 (R2) / 189.9.80.1 (R1) | 189.9.80.2 (R2) / 189.9.80.1 (R1) |
| Neighbor | 189.9.144.1 (R2) | 189.9.112.1 (R1) |

## Theory vs. capture (selected rows)

| Field | Textbook | Capture | Result |
|---|---|---|---|
| Common header size | 24 bytes | 24 bytes | Same |
| Authentication field | Drawn as 32 bits on the slide | 8 bytes of zeros, auth type 0 | Different (slide drawing) |
| Link type | Point-to-point in the example | 3 × Transit + 1 × Stub | Different (Ethernet, not serial) |
| Link ID (transit) | Address of the DR | DR interface IPs | Same |
| Metric | Cost of the link | 2, 2, 1, 1 = configured `ip ospf cost` | Same idea |

## Checked on the routers

`show ip ospf database router 189.9.112.1` on R1 shows the same LSA as frame 52: sequence `80000004`, checksum `0x12AE`, length 72 and the same four links and metrics.
`show ip ospf neighbor` and `show ip ospf interface FastEthernet0/1` confirm R2 as DR and R1 as BDR on the captured link, with Hello 10 / Dead 40.

## Repository contents

| Path | Contents |
|---|---|
| [`capture/`](capture) | Wireshark capture of the R1–R2 link |
| [`docs/OSPF_Header_Analysis.pdf`](docs/OSPF_Header_Analysis.pdf) | Full analysis: topology, router configurations, LSU and Hello breakdowns, theory vs. capture table, packet list and router output |
| [`images/topology.png`](images/topology.png) | Topology with the captured link marked |

## Tools

GNS3 · Cisco IOS · OSPF · Wireshark
