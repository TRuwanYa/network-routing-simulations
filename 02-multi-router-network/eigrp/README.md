# EIGRP Routing — Experimental Investigation

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge) ![EIGRP](https://img.shields.io/badge/EIGRP-AS%20100-047857?style=for-the-badge) ![IPv4](https://img.shields.io/badge/IPv4-VLSM-334155?style=for-the-badge)

## Overview

This investigation extends the multi-router campus network to study Enhanced Interior Gateway Routing Protocol (EIGRP), focusing on composite metrics, loop-free alternative paths, DUAL convergence and unequal-cost multipath routing. The baseline establishes a common reference configuration from which four controlled experimental scenarios are developed. It is a configuration and connectivity verification stage, not a separate experiment.

## Network architecture

The campus backbone consists of four departmental routers connected in a redundant serial ring, with R5 acting as the edge router. Departmental LANs use /24 prefixes and backbone links use /30 prefixes. R1 is the primary observation point throughout the experiments.

## Baseline EIGRP configuration and verification

Classic IPv4 EIGRP uses AS 100 across the participating routers. Automatic summarization is disabled, and LAN-facing interfaces can be made passive to advertise their networks without forming unnecessary adjacencies with end hosts.

### R1 configuration

The following is a reproducible configuration consistent with the observed R1 protocol output, assuming interface addressing is already configured.

```cisco
configure terminal
router eigrp 100
 network 10.0.1.0 0.0.0.255
 network 10.0.6.0 0.0.0.3
 network 10.0.6.12 0.0.0.3
 network 10.0.6.16 0.0.0.3
 passive-interface GigabitEthernet0/0
 no auto-summary
 variance 1
 maximum-paths 4
end
```

Apply the same AS to the other routers, advertising their own connected internal networks and making appropriate host-facing interfaces passive. Do not make backbone interfaces passive.

| Router | Internal networks to advertise |
|---|---|
| R1 | 10.0.1.0/24, 10.0.6.0/30, 10.0.6.12/30, 10.0.6.16/30 |
| R2 | 10.0.2.0/24, 10.0.5.0/24, 10.0.6.8/30, 10.0.6.12/30 |
| R3 | 10.0.3.0/24, 10.0.6.0/30, 10.0.6.4/30 |
| R4 | 10.0.4.0/24, 10.0.6.4/30, 10.0.6.8/30 |
| R5 | 10.0.6.16/30 (internal-facing link) |

The table is an internal addressing guide, not a complete configuration dump from every router. External routing and NAT/PAT are outside this baseline verification.

### Protocol verification

`show ip protocols`

![R1 protocol configuration](baseline-configuration/01%20eigrp-protocol-configuration-R1.png)

Look for `eigrp 100`, `K1=1, K2=0, K3=1, K4=0, K5=0`, `Maximum metric variance 1`, `Maximum path: 4`, and disabled automatic summarization. Internal EIGRP administrative distance is 90; external EIGRP administrative distance is 170. Variance 1 permits equal-cost multipath, subject to the maximum-paths limit.

### Neighbor and interface verification

`show ip eigrp neighbors`

![R1 neighbors](baseline-configuration/02%20eigrp-neighbor-table-R1.png)

R1 forms adjacencies with R3 (10.0.6.2), R2 (10.0.6.13) and R5 (10.0.6.18). Examine the neighbor address, outgoing interface and queue count. A zero queue count indicates no queued EIGRP reliable packets at the captured instant.

`show ip eigrp interfaces`

![EIGRP interfaces](baseline-configuration/03%20eigrp-interfaces-R1.png)

Inspect the participating interfaces and peer counts. The passive LAN interface does not form EIGRP neighbor relationships.

### Topology and routing verification

`show ip eigrp topology`

![Topology table](baseline-configuration/04%20eigrp-topology-table-R1.png)

`show ip eigrp topology all-links`

![All-links topology](baseline-configuration/05%20eigrp-topology-all-links-R1.png)

Focus on the destination 10.0.4.0/24:

```text
P 10.0.4.0/24, 2 successors, FD is 2682112
    via 10.0.6.2 (2682112/2170112), Serial0/3/0
    via 10.0.6.13 (2682112/2170112), Serial0/3/1
```

`P` indicates Passive (stable), not a passive interface. Both paths have the same composite metric and are successors. The metric pair represents the local computed distance and the neighbor's reported distance.

`show ip route`

![Routing table](baseline-configuration/06%20eigrp-routing-table-R1.png)

Look for `D` routes and the two next hops for 10.0.4.0/24. The bracketed values represent administrative distance and routing metric, respectively.

### Connectivity verification

![Baseline connectivity](baseline-configuration/07%20connectivity.png)

Ping checks establish internal reachability; traceroute identifies a forwarding path through the backbone. A single traceroute does not establish the traffic distribution across equal-cost paths. Initial ping timeouts may be related to address resolution and should be distinguished from persistent routing failure.

### Baseline metric inputs

![Serial interface metrics](baseline-configuration/08%20serial-interface-metrics-R1.png)

![Gigabit interface metrics](baseline-configuration/09%20gigabit-interface-metrics-R1.png)

Inspect the `BW` and `DLY` fields. The baseline serial bandwidth is 1544 kbps and configured delay is 20,000 µs; the Gigabit interface has a configured bandwidth of 1,000,000 kbps and delay of 10 µs. These are routing metric inputs, not measurements of throughput or propagation latency.

With the default K-values, classic EIGRP computes:

$$M=256\left(\left\lfloor\frac{10^7}{BW_{min}}\right\rfloor+\frac{\sum D_{\mu s}}{10}\right)$$

For either baseline path to 10.0.4.0/24, the minimum bandwidth is 1544 kbps and the cumulative delay is 40,010 µs. Thus the metric is `256 × (6476 + 4001) = 2,682,112`, matching the topology output.

## Experimental investigations

| Experiment | Controlled change | Principal finding |
|---|---|---|
| [02 — Composite metric analysis](composite-metric-analysis/README.md) | Modify bandwidth and delay independently and together | Composite metric changes alter path preference; a longer path can be preferred |
| [03 — Feasibility condition](feasibility-condition/README.md) | Increase downstream delay | A reachable alternative can fail the loop-free feasibility test |
| [04 — DUAL convergence](dual-convergence/README.md) | Fail the primary link with and without a feasible successor | Both scenarios recover; the availability of a feasible successor changes the expected DUAL recovery mechanism |
| [05 — Unequal-cost load balancing](unequal-cost-load-balancing/README.md) | Change variance and downstream delay | Unequal-cost installation requires both metric eligibility and feasibility |

### 02 — Composite metric analysis

Starting with the equal-cost baseline, R1 Serial0/3/0 is modified while the other path is retained as a reference. The alternative metric changes from 2,682,112 to 2,938,112 (delay only), 3,584,256 (bandwidth only), and 3,840,256 (combined). This validates the different contributions of bottleneck bandwidth and cumulative delay.

### 03 — Feasibility condition

The delay-only configuration provides a primary path and a feasible successor. Increasing R3's downstream delay raises its distance from 2,170,112 to 2,938,112, above R1's FD of 2,682,112. The alternative is no longer eligible as a feasible successor. Packet Tracer also omits this alternative from the target's all-links output; the exact cause of that visibility behavior is not established.

### 04 — DUAL convergence

The R1–R2 link is shut down under two controlled conditions: with a feasible successor and without one. DUAL can promote a feasible successor locally for a destination; without one, a diffusing Query/Reply computation is expected. Both scenarios demonstrated recovered reachability via R3, with final metrics of 2,938,112 and 3,706,112 respectively. Traffic counters are process-wide and the event captures do not establish precise per-prefix convergence times.

### 05 — Unequal-cost load balancing

Variance 1 installs one route in the unequal-cost setup; variance 2 installs two eligible routes. Increasing the downstream delay removes the alternative for the target even with variance 2 or 10. The experiment verifies route installation, not the actual packet distribution ratio.

## Relationship between experiments

```mermaid
flowchart TD
 A[Baseline: equal-cost successors] --> B[02 Composite metric: unequal costs]
 B --> C[03 Feasibility: backup eligibility]
 C --> D[04 DUAL: recovery after failure]
 C --> E[05 Variance: unequal-cost installation]
```

Each experiment builds on the concepts established by its predecessors. Separate Packet Tracer copies should be used to preserve the baseline and avoid unintended carry-over of interface delays, failed links or variance settings.

## Reproduction and limitations

Open the original EIGRP-configured Packet Tracer topology, verify AS 100, interface states, neighbors, topology and connectivity, then follow the individual experiment READMEs using separate copies. All results are simulator observations; they do not constitute hardware performance benchmarks. The investigation does not claim precise convergence latency or measured unequal-cost traffic shares.

## Conclusion

The experiments demonstrate that EIGRP routing decisions depend on more than hop count: composite metrics determine path preference, the feasibility condition qualifies loop-free alternatives, DUAL manages recovery, and variance permits eligible unequal-cost routes. Together these experiments establish a foundation for subsequent comparative routing protocol analysis.
