# EIGRP Feasibility Condition Analysis

![EIGRP](https://img.shields.io/badge/EIGRP-AS%20100-047857) ![Platform](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9)

## Objective

Investigate how the EIGRP feasibility condition determines whether an alternative route can be retained as a loop-free backup, independently of the selection of the primary route. The experiment changes a downstream interface delay while keeping the physical topology and primary route unchanged.

## 1. Experimental setup

The observation router is R1 and the destination is the R4 departmental LAN `10.0.4.0/24`. The two paths are R1–R2–R4 (primary) and R1–R3–R4 (alternative).

```mermaid
graph TD
 R1 -->|Se0/3/0: 30000 us| R3
 R1 -->|Se0/3/1: 20000 us| R2
 R3 -->|Se0/3/1: A 20000 us / B 50000 us| R4
 R2 -->|20000 us| R4
 R4 --> LAN[10.0.4.0/24]
```

*Figure 1. Logical routing paths and configured outbound delays; other campus links omitted for clarity.*

| Parameter | Test A | Test B |
|---|---:|---:|
| R1 Se0/3/0 delay | 30,000 µs | 30,000 µs |
| R3 Se0/3/1 delay | 20,000 µs | 50,000 µs |
| Serial bandwidth | 1544 kbps | 1544 kbps |
| EIGRP AS | 100 | 100 |
| Variance | 1 | 1 |

Classic EIGRP uses bandwidth and delay with default K-values. The IOS `delay` command uses units of 10 microseconds; it changes the routing metric, not the physical propagation delay.

## 2. Theoretical background

- **Successor:** selected lowest-metric next hop.
- **Reported distance (RD):** the neighbour's advertised distance to the destination.
- **Feasible distance (FD):** the lowest distance recorded since the route last became passive; in the target R1 entry it remains 2,682,112 throughout the experiment.
- **Feasible successor:** an alternative satisfying the strict feasibility condition `RD < FD`. Failure of this sufficient loop-free condition does not itself prove a routing loop.

For default K-values, the classic metric is:

`M = 256 × (floor(10^7 / minimum bandwidth in kbps) + total delay in tens of microseconds)`

In topology entries `(total metric / reported distance)`, the two numbers must not be confused. A higher total metric can still qualify as a feasible successor if its RD is below FD.

## 3. Test A — Feasible successor available

On R1:

```cisco
configure terminal
interface Serial0/3/0
 bandwidth 1544
 delay 3000
end
```

R3 Se0/3/1 remains at `delay 2000`.

### 3.1 Topology verification

![R1 feasible successor all-links](screenshots/01-feasible-successor-all-links.png)

*Figure 2. R1 all-links topology table in Test A.*

Focus on these lines:

```text
P 10.0.4.0/24, 1 successors, FD is 2682112
    via 10.0.6.13 (2682112/2170112), Serial0/3/1
    via 10.0.6.2 (2938112/2170112), Serial0/3/0
```

- `P` means the route is passive (stable), not that the interface is passive.
- `1 successors` indicates one preferred next hop.
- `10.0.6.13` (R2) is the successor with total metric 2,682,112.
- `10.0.6.2` (R3) has a higher total metric of 2,938,112, but its RD of 2,170,112 is below FD of 2,682,112. It therefore qualifies as a feasible successor.

### 3.2 Routing table verification

![R1 routing table in Test A](screenshots/02-feasible-successor-routing-table.png)

*Figure 3. Installed EIGRP routes in Test A.*

```text
D 10.0.4.0/24 [90/2682112] via 10.0.6.13
```

`D` identifies EIGRP, `90` is the internal EIGRP administrative distance, and `2682112` is the installed metric. Only R2 is installed for this destination; the feasible successor is not an equal-cost route and variance remains 1.

## 4. Test B — Feasibility condition violated

### 4.1 Downstream interface modification

On R3:

```cisco
configure terminal
interface Serial0/3/1
 delay 5000
end
show interfaces Serial0/3/1
```

![R3 modified interface](screenshots/03-downstream-interface-modification.png)

*Figure 4. R3 interface parameters after modification.*

Inspect `Description: Connection to R4`, `Internet address is 10.0.6.5/30`, `BW 1544 Kbit, DLY 50000 usec`, and `Serial0/3/1 is up, line protocol is up`. These confirm the correct downstream link, unchanged bandwidth, increased delay and operational interface.

### 4.2 R3 topology verification

![R3 downstream topology](screenshots/04-downstream-topology-table.png)

*Figure 5. R3 topology after increasing the downstream delay.*

```text
P 10.0.4.0/24, 1 successors, FD is 2938112
    via 10.0.6.6 (2938112/2816), Serial0/3/1
    via 10.0.6.1 (3194112/2682112), Serial0/3/0
```

R3 still selects R4 directly: 2,938,112 is lower than 3,194,112 via R1. Its route metric increased from 2,170,112 to 2,938,112, which is the distance expected to be advertised to R1.

The theoretical increase is `256 × (50000 − 20000)/10 = 768000`. Thus `2170112 + 768000 = 2938112`, exactly matching R3's observed metric.

### 4.3 R1 standard topology table

![R1 non-feasible topology](screenshots/05-non-feasible-topology.png)

*Figure 6. R1 standard topology table in Test B.*

```text
P 10.0.4.0/24, 1 successors, FD is 2682112
    via 10.0.6.13 (2682112/2170112), Serial0/3/1
```

The R3 alternative is no longer displayed. Its inferred RD of 2,938,112 exceeds the unchanged FD of 2,682,112 by 256,000. It cannot qualify as a feasible successor. The primary route remains passive and unchanged.

### 4.4 R1 all-links topology table

![R1 all-links after modification](screenshots/06-non-feasible-all-links.png)

*Figure 7. R1 all-links output in Test B.*

The target `10.0.4.0/24` still lists only R2. Contrary to the expected display of known non-feasible alternatives, R3 is absent even in this output. The theoretical alternative metric is 3,706,112 (`2938112 + 256 × 3000`), but this value was **not observed on R1**.

A useful comparison is the separate destination `10.0.6.4/30`:

```text
P 10.0.6.4/30, 1 successors, FD is 3193856
    via 10.0.6.13 (3193856/2681856), Serial0/3/1
    via 10.0.6.2 (3705856/2937856), Serial0/3/0
```

Here R3 remains visible because its RD of 2,937,856 is below FD of 3,193,856. This is consistent with destination-specific feasibility filtering or retention, but does not establish the simulator's internal mechanism.

### 4.5 Routing table verification

![R1 routing table after modification](screenshots/07-non-feasible-routing-table.png)

*Figure 8. Installed EIGRP routes in Test B.*

```text
D 10.0.4.0/24 [90/2682112] via 10.0.6.13
```

The target route is unchanged from Test A. Removing backup eligibility does not necessarily change the current forwarding path. The separate route to `10.0.6.4/30` changes next hop to R2, an additional observed effect of the metric change.

## 5. Results and graphical analysis

| Measurement | Test A | Test B |
|---|---:|---:|
| R1 FD (observed) | 2,682,112 | 2,682,112 |
| R3 route metric (observed) | 2,170,112 | 2,938,112 |
| R3 RD at R1 | 2,170,112 (observed) | 2,938,112 (inferred) |
| Alternative total metric at R1 | 2,938,112 (observed) | 3,706,112 (predicted) |
| FD − RD | +512,000 | −256,000 |
| Feasibility condition | Satisfied | Violated |
| Successor | R2 | R2 |
| R3 alternative displayed in all-links | Yes | No |

![Feasibility threshold graph](graphs/feasibility-threshold.png)

*Figure 9. The R3 distance crosses the unchanged feasibility threshold after the downstream delay increase. Test B RD is inferred, not directly measured on R1.*

![Destination comparison graph](graphs/destination-comparison.png)

*Figure 10. Comparison of two destinations after modification. The alternative remains visible for the destination whose RD satisfies the feasibility condition.*

## 6. Unexpected behaviour and diagnostic analysis

The `all-links` command normally displays known paths including non-feasible alternatives on Cisco IOS. It cannot display a path that was not learned or retained. The missing alternative in this simulation may reflect topology retention, display filtering, route advertisement behaviour or the earlier adjacency reset. The exact cause is not established.

### 6.1 Neighbour verification

```text
R1#show ip eigrp neighbors
H   Address       Interface  Hold Uptime    SRTT RTO  Q  Seq
0   10.0.6.18     Gig0/1     11   00:47:32  40   1000 0  34
1   10.0.6.13     Se0/3/1    11   00:47:27  40   1000 0  26
2   10.0.6.2      Se0/3/0    10   00:43:54  40   1000 0  32
```

R3 remains a neighbour, with queue count zero and uptime over 43 minutes. This rules out an ongoing adjacency loss at the observation time, but not a previous reset or missing route advertisement.

### 6.2 Destination-specific topology

```text
R1#show ip eigrp topology 10.0.4.0 255.255.255.0
State is Passive, Query origin flag is 1, 1 Successor(s), FD is 2682112
Routing Descriptor Blocks:
  10.0.6.13 (Serial0/3/1), from 10.0.6.13, Send flag is 0x0
  Composite metric is (2682112/2170112), Route is Internal
  Vector metric:
    Minimum bandwidth is 1544 Kbit
    Total delay is 40010 microseconds
    Reliability is 255/255
    Load is 1/255
    Minimum MTU is 1500
    Hop count is 2
```

Only R2 is listed. The vector metric verifies the successor calculation: `256 × (6476 + 4001) = 2682112`. The detailed output independently confirms the absence of a displayed R3 descriptor.

During the R3 delay modification, a neighbour down/up event was observed for 10.0.6.6. The adjacency recovered. No packet capture was performed, so the actual update sent to R1 and internal topology retention cannot be independently verified. Repeating the experiment on a full Cisco IOS environment or inspecting EIGRP updates would help distinguish the possible causes.

## 7. Conclusion

The experiment demonstrates the distinction between successor selection and feasible successor eligibility. Increasing the downstream delay raised R3's route metric by 768,000, crossing R1's feasibility threshold without changing the primary route. The observed disappearance of the alternative is consistent with the feasibility condition. The unexpected absence from the all-links output remains a simulator-specific observation requiring further validation. Failover timing and DUAL query/reply behaviour are outside the scope of this experiment.

