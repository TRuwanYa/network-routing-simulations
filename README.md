<div align="center">

# 🌐 Network Routing Simulations

**Network Architecture · Dynamic Routing · Resilience · Routing Security**

An experiment-driven investigation of computer network routing, path selection, redundancy, routing convergence and protocol-specific mechanisms using Cisco Packet Tracer.

[Objectives](#-project-objectives) · [Roadmap](#-project-roadmap) · [Campus Network](#02--multi-router-network) · [OSPF Experiments](#-ospf-experiments) · [EIGRP Experiments](#-eigrp-experiments) · [Getting Started](#-getting-started)

</div>

---

## 📖 Overview

This repository presents a progressive experimental investigation of computer network routing, beginning with fundamental static and dynamic routing configurations and extending to a redundant multi-router campus network.

Three dynamic routing protocols — RIPv2, OSPF and EIGRP — are implemented independently using a common network architecture. Controlled experiments investigate routing metrics, path selection, network resilience, hierarchical routing, authentication, composite metrics, loop-free alternative paths, DUAL convergence and unequal-cost multipath routing.

The project combines theoretical routing concepts with practical configuration, simulation, mathematical validation and experimental observations.

### Project highlights

| Campus infrastructure | Routing experiments | Protocol mechanisms |
| :---: | :---: | :---: |
| **5 routers · 4 departments** | **8 focused OSPF and EIGRP experiments** | **3 dynamic routing protocols** |
| Redundant backbone and VLSM | Metric manipulation, resilience and convergence | SPF, DUAL, ECMP and unequal-cost routing |
| Central administration services | Authentication and failure recovery | Feasibility condition and variance |
| Simulated external network | Theoretical metric validation | Default routing and NAT/PAT |

## 🎯 Project objectives

- Implement and verify static and dynamic IPv4 routing.
- Design redundant networks using subnetting and variable-length subnet masks (VLSM).
- Investigate route discovery, routing metrics and path selection.
- Examine equal-cost and unequal-cost multipath routing.
- Evaluate network behaviour during backbone link failures and restoration.
- Demonstrate default routing, NAT/PAT and simulated external access.
- Investigate hierarchical OSPF routing and routing authentication.
- Analyse EIGRP composite metrics and validate calculated routing metrics against simulation results.
- Investigate the EIGRP feasibility condition, feasible successors and DUAL recovery mechanisms.
- Establish a qualitative understanding of the architectural and operational differences between routing protocols.

## 🧭 Project roadmap

| Project | Scope | Status |
|---|---|---|
| [01 — Basic Routing](./01-basic-routing/) | Static routing, RIPv2 and inter-LAN connectivity | ![Completed](https://img.shields.io/badge/Completed-047857) |
| [02 — Multi-Router Network](./02-multi-router-network/) | Redundant campus architecture and IPv4 addressing | ![Completed](https://img.shields.io/badge/Completed-047857) |
| [RIPv2 Implementation](./02-multi-router-network/ripv2/) | Distance-vector routing, resilience and NAT/PAT | ![Completed](https://img.shields.io/badge/Completed-047857) |
| [OSPF Investigation](./02-multi-router-network/03-ospf-routing/) | Link-state routing, cost, resilience, hierarchy and authentication | ![Completed](https://img.shields.io/badge/Completed-047857) |
| [EIGRP Investigation](./02-multi-router-network/eigrp/) | Composite metrics, feasibility, DUAL and unequal-cost routing | ![Completed](https://img.shields.io/badge/Completed-047857) |

## 01 — Basic Routing

Introduces routing between two departmental LANs using independent static routing and RIPv2 simulations.

Routing tables and connectivity tests demonstrate the differences between manually configured routes and dynamically learned routes, establishing the foundation for the subsequent multi-router network.

**Key concepts:**

- IPv4 addressing and subnetting
- Default gateway configuration
- Static route configuration
- Dynamic route discovery using RIPv2
- Routing table interpretation
- End-to-end connectivity verification

**[Explore basic routing →](./01-basic-routing/)**

## 02 — Multi-Router Network

Extends the network into a redundant campus architecture with four departmental LANs, a central administration server, four internal routers and an edge router connected to a simulated external server.

### 🏛️ Campus architecture

![Campus network topology](./02-multi-router-network/network-topology.png)

The network contains four engineering departments:

- Computer Engineering (CO)
- Electrical Engineering (EE)
- Mechanical Engineering (ME)
- Civil Engineering (CE)

Four Cisco 2911 routers form a redundant serial backbone, while a Cisco ISR4331 edge router provides connectivity to the simulated external network.

### Router interface addressing

![Router interface addressing](./02-multi-router-network/router-interface-addressing.png)

The backbone follows the R1–R3–R4–R2–R1 ring, with an additional Ethernet connection between R1 and R5.

Departmental LANs use /24 subnets, while point-to-point backbone connections use /30 subnets, demonstrating variable-length subnet masking and efficient IPv4 address allocation.

Each dynamic routing protocol uses an independent copy of the same base topology and addressing scheme, providing a consistent architectural foundation for the experiments.

### Routing protocol implementations

| Protocol | Routing approach | Default metric | Status |
|---|---|---|---|
| [RIPv2](./02-multi-router-network/ripv2/) | Distance vector | Hop count | Completed |
| [OSPF](./02-multi-router-network/03-ospf-routing/) | Link state | Cumulative interface cost | Completed |
| [EIGRP](./02-multi-router-network/eigrp/) | Advanced distance vector | Composite bandwidth and delay | Completed |

### RIPv2 implementation

The RIPv2 implementation establishes dynamic routing across the campus network using hop count as its routing metric.

The investigation introduces dynamic route exchange, redundant path selection, network failure recovery and integration with simulated external network services.

| Investigation | Description |
|---|---|
| Dynamic route learning | Automatic exchange of internal network routes |
| Connectivity verification | Communication between departmental networks and administration services |
| Equal-cost routing | Alternative paths with identical hop counts |
| Backbone resilience | Route adaptation following a backbone link failure |
| Default routing | Propagation of external reachability information |
| NAT/PAT | Translation of internal private IPv4 addresses |
| External services | Simulated external server and HTTP connectivity |

**[Explore RIPv2 →](./02-multi-router-network/ripv2/)**

### 🔬 OSPF experiments

The OSPF implementation begins with a single-area Area 0 configuration, verifying neighbor adjacencies, link-state databases, routing tables and end-to-end connectivity.

Four subsequent experiments investigate protocol capabilities beyond fundamental route discovery.

| Experiment | Investigation | Key result |
|---|---|---|
| [Baseline OSPF](./02-multi-router-network/03-ospf-routing/) | Neighbor discovery, LSDB and SPF routing | FULL adjacencies and equal-cost routes observed |
| [01 — Cost-based routing](./02-multi-router-network/03-ospf-routing/01-cost-based-routing/) | Interface cost manipulation | Longer path selected when its cost was lower (193 versus 251) |
| [02 — Network resilience](./02-multi-router-network/03-ospf-routing/02-network-resilience/) | Backbone link failure and restoration | Automatic failover; 220 of 221 ping packets received during the continuous test |
| [03 — Multi-area OSPF](./02-multi-router-network/03-ospf-routing/03-multi-area-ospf/) | Hierarchical routing, ABRs and Type 3 LSAs | Inter-area routes (`O IA`) and area-specific LSDBs verified |
| [04 — Secure OSPF](./02-multi-router-network/03-ospf-routing/04-secure-ospf/) | MD5 authentication and key mismatch | Adjacency rejection, alternate path selection and recovery verified |

#### Principal findings

- OSPF selects paths according to cumulative interface cost rather than hop count alone.
- Redundant backbone links provide alternative forwarding paths during network failures.
- Multi-area routing introduces hierarchical organization and inter-area route exchange.
- Authentication mismatches prevent successful adjacency formation.
- Restoring matching authentication parameters allows adjacency recovery.

**[Explore the complete OSPF implementation →](./02-multi-router-network/03-ospf-routing/)**

### 🔬 EIGRP experiments

The EIGRP investigation uses classic IPv4 EIGRP with Autonomous System 100, default metric weights and disabled automatic summarization.

The baseline establishes neighbor relationships, topology table entries, equal-cost successors and internal network connectivity. Four subsequent experiments investigate the relationship between composite metrics, loop-free alternative paths, convergence and unequal-cost route installation.

| Experiment | Investigation | Key result |
|---|---|---|
| [Baseline EIGRP](./02-multi-router-network/eigrp/) | Neighbor relationships, topology tables and equal-cost routing | Two equal-cost successors with a metric of 2,682,112 verified |
| [02 — Composite metric analysis](./02-multi-router-network/eigrp/composite-metric-analysis/) | Independent and combined bandwidth and delay modifications | Theoretical composite metrics matched observed routing metrics |
| [03 — Feasibility condition](./02-multi-router-network/eigrp/feasibility-condition/) | Reported distance and feasible distance | A reachable alternative became ineligible as a feasible successor |
| [04 — DUAL convergence](./02-multi-router-network/eigrp/dual-convergence/) | Link failure with and without a feasible successor | Successful alternate route selection and recovered connectivity in both scenarios |
| [05 — Unequal-cost load balancing](./02-multi-router-network/eigrp/unequal-cost-load-balancing/) | Variance and loop-free route eligibility | Variance 2 installed eligible unequal-cost routes; variance 10 did not override the feasibility condition |

#### Composite metric validation

With default K-values, classic EIGRP calculates its routing metric using minimum path bandwidth and cumulative interface delay.

The composite metric experiment independently modifies these parameters and compares theoretical calculations with the observed topology table.

| Experimental condition | Calculated metric | Observed metric |
|---|---:|---:|
| Baseline | 2,682,112 | 2,682,112 |
| Delay modification | 2,938,112 | 2,938,112 |
| Bandwidth modification | 3,584,256 | 3,584,256 |
| Combined modification | 3,840,256 | 3,840,256 |

All four calculated metrics matched the observed values.

#### Feasibility and unequal-cost routing

EIGRP distinguishes between a preferred successor and an eligible loop-free alternative using the feasibility condition:

$$RD < FD$$

An alternative path must satisfy the feasibility condition before it can qualify as a feasible successor.

The variance experiments demonstrate that increasing the permitted metric range does not override this requirement.

| Experimental condition | Variance | Installed routes to the Civil LAN |
|---|---:|---:|
| Unequal-cost paths | 1 | 1 |
| Feasible unequal-cost alternative | 2 | 2 |
| Non-feasible alternative | 2 | 1 |
| Non-feasible alternative | 10 | 1 |

#### Principal findings

- EIGRP path selection depends on composite metrics rather than hop count alone.
- Configured bandwidth and delay independently influence routing decisions.
- A longer path can be preferred when its composite metric is lower.
- Not every reachable alternative qualifies as a feasible successor.
- DUAL can promote a feasible successor without initiating a diffusing computation for that destination.
- When no feasible successor is available, DUAL may require Query/Reply exchanges before selecting a replacement route.
- Both tested failure scenarios successfully recovered connectivity.
- Variance enables eligible unequal-cost route installation but does not override loop-free feasibility requirements.

**[Explore the complete EIGRP implementation →](./02-multi-router-network/eigrp/)**

## 📊 Routing protocol comparison

The three dynamic routing implementations demonstrate different approaches to route discovery, metric calculation, path selection and network recovery.

| Characteristic | RIPv2 | OSPFv2 | EIGRP |
|---|---|---|---|
| Routing approach | Distance vector | Link state | Advanced distance vector |
| Algorithm | Bellman-Ford-based | Dijkstra SPF | DUAL |
| Default metric | Hop count | Cumulative interface cost | Bandwidth and delay |
| Administrative distance | 120 | 110 | 90 internal, 170 external |
| Network organization | Flat | Hierarchical areas | Autonomous system with summarization capabilities |
| Routing information | Distance-vector updates | Link-state advertisements | Neighbor-based route information |
| Routing updates | Periodic and triggered | Event-driven flooding with periodic refresh | Partial, bounded and triggered updates |
| Neighbor discovery | No explicit adjacency mechanism | Hello packets | Hello packets |
| Topology information | Routing information from neighbors | Link-state database | EIGRP topology table |
| Loop prevention | Split horizon, route poisoning and other mechanisms | Consistent link-state information and SPF calculation | Feasibility condition and DUAL |
| Equal-cost multipath | Supported | Supported | Supported |
| Unequal-cost multipath | Not natively supported | Not natively supported | Supported through variance |
| Authentication | Supported | Supported | Supported |
| Maximum usable hop count | 15 | No equivalent 15-hop limit | Configurable |
| Recovery mechanism | Route updates and timers | SPF recalculation | Feasible successor promotion or diffusing computation |

### Experimental observations

| Capability | RIPv2 | OSPF | EIGRP |
|---|:---:|:---:|:---:|
| Dynamic route learning | Verified | Verified | Verified |
| Internal connectivity | Verified | Verified | Verified |
| Equal-cost routing | Verified | Verified | Verified |
| Backbone failure recovery | Verified | Verified | Verified |
| Metric manipulation | — | Verified | Verified |
| Hierarchical area routing | — | Verified | — |
| Routing authentication | — | Verified | — |
| Composite metric validation | — | — | Verified |
| Feasible successor analysis | — | — | Verified |
| Unequal-cost route installation | — | — | Verified |
| NAT/PAT and external access | Verified | — | — |

*Verified indicates that the capability was investigated in the corresponding simulation. A dash indicates that it was not investigated or is not applicable; it does not necessarily indicate a lack of protocol support.*

The comparison is qualitative. Although all three protocols use a common physical topology, the experiments do not establish a standardized numerical comparison of convergence time, routing overhead or packet loss across protocols.

## 🏗️ Practical architectural considerations

The independent protocol implementations provide an experimental environment for understanding different routing mechanisms. A production campus network, however, would typically adopt a consistent internal routing protocol rather than deploy multiple interior gateway protocols without a specific operational requirement.

For a network of this scale, OSPF would be a suitable internal routing solution because of its hierarchical architecture, flexible cost-based routing and multi-vendor interoperability. EIGRP would also be a viable alternative in an environment with compatible infrastructure.

External connectivity could be provided through static default routing or BGP, depending on the ISP connectivity model and routing requirements.

| Simulated architecture | Potential production implementation |
|---|---|
| Serial router backbone | High-speed fibre Ethernet |
| Departmental routers | Layer 3 distribution switches |
| Separate routed departmental LANs | VLAN-based network segmentation |
| Redundant serial ring | Redundant core and distribution architecture |
| Single edge router | Redundant edge routers and firewalls |
| Simulated external server | ISP connectivity and external services |
| Basic routing authentication | Stronger authentication and routing security policies |
| Manual configuration and verification | Centralized monitoring and network automation |

These considerations represent conceptual production design recommendations rather than additional implemented experiments.


## 🔧 Tools and technologies

| Category | Technologies |
|---|---|
| Simulation | Cisco Packet Tracer, Cisco IOS CLI |
| Network design | IPv4, VLSM, Ethernet, serial links |
| Routing | Static routing, RIPv2, OSPFv2, EIGRP |
| Routing algorithms | Distance vector, Dijkstra SPF, DUAL |
| Multipath routing | ECMP, EIGRP variance |
| Verification | ICMP, ping, traceroute, routing tables, LSDB and topology table inspection |
| Protocol analysis | Neighbor tables, EIGRP traffic statistics, simulation event inspection |
| Edge services | Default routing, NAT/PAT, TCP/HTTP |
| Routing security | OSPF message-digest authentication |
| Experimental analysis | Mathematical metric validation, controlled configuration changes and failure testing |
| Documentation | Git, GitHub, Markdown |

## 🚀 Getting started

1. Clone or download this repository.
2. Install Cisco Packet Tracer.
3. Open a completed `.pkt` simulation file.
4. Consult the corresponding project README for addressing, configuration and verification procedures.
5. Inspect the routing tables and protocol-specific information.
6. Verify connectivity using `ping` and `tracert`.
7. Reproduce experimental scenarios using separate copies of the simulation files to preserve baseline configurations.

### Useful verification commands

**General network verification**

```cisco
show ip interface brief
show interfaces
show ip route
show ip protocols
```

**RIPv2**

```cisco
show ip route rip
show ip rip database
```

**OSPF**

```cisco
show ip ospf neighbor
show ip ospf interface brief
show ip ospf database
show ip route ospf
```

**EIGRP**

```cisco
show ip eigrp neighbors
show ip eigrp interfaces
show ip eigrp topology
show ip eigrp topology all-links
show ip eigrp traffic
show ip route eigrp
```

**NAT/PAT**

```cisco
show ip nat translations
show ip nat statistics
```

## 📌 Scope and limitations

This repository is an educational and experimental simulation environment rather than a production network implementation.

- Packet Tracer timing and protocol behaviour may differ from physical Cisco equipment.
- The common topology provides a consistent architectural foundation but does not establish a standardized quantitative performance benchmark.
- External connectivity uses the documentation address range `203.0.113.0/24` and does not represent real Internet access.
- Internal backbone redundancy does not eliminate the single edge uplink as a point of failure.
- OSPF MD5 authentication is demonstrated for educational and simulator compatibility purposes. It does not encrypt network traffic or secure the entire routing domain.
- EIGRP bandwidth and delay modifications represent configured routing metric inputs rather than measured throughput or physical propagation latency.
- EIGRP traffic counters are process-wide and do not establish precise destination-specific convergence times.
- Unequal-cost route installation was verified, but actual packet distribution ratios were not measured.
- Simulator-specific differences in EIGRP topology table visibility were observed and documented.
- NAT/PAT and external connectivity were investigated within the RIPv2 implementation.
- Route redistribution, hybrid internal routing and BGP are outside the implemented scope of this project.

Theoretical protocol characteristics are distinguished from experimentally verified observations throughout the documentation.

## 🏁 Conclusion

This project establishes a progressive experimental understanding of computer network routing, beginning with fundamental static routing and extending to the implementation and investigation of three dynamic routing protocols within a redundant campus architecture.

The RIPv2 implementation demonstrates distance-vector routing, network resilience and integration with simulated external services. The OSPF experiments investigate link-state operation, cost-based path selection, hierarchical routing, failure recovery and authenticated adjacency management. The EIGRP experiments extend the investigation to composite metric calculation, loop-free alternative paths, DUAL recovery mechanisms and unequal-cost multipath routing.

Together, these implementations demonstrate that routing protocol selection involves more than establishing network connectivity. Metric design, convergence mechanisms, scalability, redundancy, security and operational complexity all influence the suitability of a routing architecture.

The completed repository provides a practical foundation for further exploration of network infrastructure, enterprise network architecture, network automation and software-defined networking.

---

## Author

Ruwanya Herath