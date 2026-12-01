EIGRP Unequal-Cost Load Balancing

![EIGRP](https://img.shields.io/badge/EIGRP-AS%20100-047857?style=for-the-badge) ![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge) 

## Overview

This experiment investigates how EIGRP variance enables the installation of unequal-cost routes and how DUAL's feasibility condition constrains their eligibility. Four controlled scenarios are evaluated on the campus network, using R1 as the observing router and the CE departmental LAN (10.0.4.0/24) as the target.

## Objectives

- Establish a single installed route despite the presence of a feasible successor.
- Enable unequal-cost route installation using variance 2.
- Violate the feasibility condition while retaining variance 2.
- Verify that variance 10 cannot override the feasibility condition.

## Experimental setup

| Parameter | Value |
|---|---|
| EIGRP AS | 100 |
| Observing router | R1 |
| Destination | 10.0.4.0/24 |
| Primary path | R1 → R2 → R4 (10.0.6.13, Serial0/3/1) |
| Alternative path | R1 → R3 → R4 (10.0.6.2, Serial0/3/0) |
| Serial bandwidth | 1544 kbps |
| Maximum paths | 4 |
| Metric weights | K1=1, K3=1; others zero |

## Theoretical background

With default classic EIGRP metric weights:

$$M=256\left(\left\lfloor\frac{10^7}{BW_{min}}\right\rfloor+\frac{\sum Delay_{\mu s}}{10}\right)$$

Reported distance (RD) is the neighbor's advertised distance to the destination. Feasible distance (FD) is the lowest known distance since the last transition from Active to Passive. A feasible successor must satisfy $RD < FD$. For unequal-cost installation, the feasible alternative must also fall within the variance multiplier of the best current metric, subject to the maximum-paths limit. In these stable scenarios the best metric equals the displayed FD.

## Test A — Variance 1

On R1, configure the alternative outgoing interface and default variance:

```cisco
configure terminal
interface Serial0/3/0
 bandwidth 1544
 delay 3000
exit
router eigrp 100
 variance 1
end
```

The delay command uses units of ten microseconds. This changes the routing metric, not the physical transmission delay.

### Interface configuration

![Interface configuration](screenshots/01-unequal-cost-interface-configuration.png)

**Lines to examine:** Look for `BW 1544 Kbit, DLY 30000 usec` on Serial0/3/0.

### Initial topology

![Initial topology](screenshots/02-test-a-initial-topology.png)

**Lines to examine:** Under `10.0.4.0/24`, look for one successor, FD 2682112, and the two metric pairs `(2682112/2170112)` and `(2938112/2170112)`.

### Single installed path

![Single installed path](screenshots/03-test-a-single-path-routing.png)

**Lines to examine:** The `D 10.0.4.0/24` entry lists only 10.0.6.13, metric 2682112.

### Default variance

![Default variance](screenshots/04-test-a-default-variance.png)

**Lines to examine:** Look for `Maximum metric variance 1` and `Maximum path: 4`.

**Result:** 2,170,112 < 2,682,112, so the alternative is feasible, but 2,938,112 > 1 × 2,682,112. Only one route is installed.

## Test B — Variance 2

```cisco
configure terminal
router eigrp 100
 variance 2
end
```

### Variance configuration

![Variance configuration](screenshots/05-test-b-variance-configuration.png)

**Lines to examine:** Look for `Maximum metric variance 2`.

### Unequal-cost routing

![Unequal-cost routing](screenshots/06-test-b-unequal-cost-routing.png)

**Lines to examine:** The target prefix now has two next hops with metrics 2682112 and 2938112.

### Topology verification

![Topology verification](screenshots/07-test-b-topology.png)

**Lines to examine:** Look for `2 successors` under the target prefix and both metric pairs.

### Detailed routing entry

![Detailed routing entry](screenshots/08-test-b-detailed-routing-entry.png)

**Lines to examine:** Both routing descriptor blocks are present. Total delays are 40010 and 50010 microseconds; both traffic share counts are 1. This is not a measured packet distribution.

**Result:** 2,938,112 < 2 × 2,682,112 = 5,364,224. The alternative satisfies both conditions and two unequal-cost routes are installed.

## Test C — Feasibility violation with variance 2

On R3, increase the downstream interface delay while leaving R1 variance unchanged:

```cisco
configure terminal
interface Serial0/3/1
 delay 5000
end
```

### Downstream delay

![Downstream delay](screenshots/09-test-c-downstream-delay.png)

**Lines to examine:** R3 Serial0/3/1 is up/up with `DLY 50000 usec` and address 10.0.6.5/30.

### R3 topology

![R3 topology](screenshots/10-test-c-r3-topology.png)

**Lines to examine:** For 10.0.4.0/24, R3 now uses 10.0.6.6 with metric 2938112; its alternative via R1 has metric 3194112.

### R1 topology

![R1 topology](screenshots/11-test-c-r1-topology.png)

**Lines to examine:** The target prefix shows one successor and FD 2682112. The R3 alternative is absent even in all-links output.

### Single-path routing

![Single-path routing](screenshots/12-test-c-single-path-routing.png)

**Lines to examine:** Only 10.0.6.13 is installed for the target; the separate prefix 10.0.6.4/30 retains two routes.

### Variance verification

![Variance verification](screenshots/13-test-c-variance-verification.png)

**Lines to examine:** Maximum metric variance remains 2, isolating the downstream metric change.

**Result:** RD increases to 2,938,112, exceeding FD 2,682,112. The theoretical alternative metric is 3,706,112, within the variance threshold, but the path is not eligible.

## Test D — Variance 10

On R1, retain the interface settings and increase variance:

```cisco
configure terminal
router eigrp 100
 variance 10
end
```

### Variance 10

![Variance 10](screenshots/14-test-d-variance-configuration.png)

**Lines to examine:** Look for `Maximum metric variance 10`.

### Topology verification

![Topology verification](screenshots/15-test-d-topology.png)

**Lines to examine:** The target still has one successor; the separate 10.0.6.4/30 prefix still has two.

### Routing table

![Routing table](screenshots/16-test-d-routing-table.png)

**Lines to examine:** The target remains installed only via 10.0.6.13 with metric 2682112.

### Connectivity

![Connectivity](screenshots/17-test-d-connectivity.png)

**Lines to examine:** Ping reports 4 sent, 4 received, 0% loss, minimum 2 ms, maximum 12 ms and average 7 ms. Traceroute lists 10.0.1.254, 10.0.6.13, 10.0.6.9 and 10.0.4.3, consistent with R1 → R2 → R4.

**Result:** The alternative remains ineligible despite a threshold of 26,821,120. Connectivity is verified through the primary route.

![Variance and feasibility constraint](variance-feasibility-constraint.png)

## Results and mathematical analysis

| Parameter | Test A | Test B | Test C | Test D |
|---|---:|---:|---:|---:|
| Variance | 1 | 2 | 2 | 10 |
| FD | 2,682,112 | 2,682,112 | 2,682,112 | 2,682,112 |
| Alternative RD | 2,170,112 | 2,170,112 | 2,938,112 | 2,938,112 |
| Alternative metric | 2,938,112 | 2,938,112 | 3,706,112* | 3,706,112* |
| Variance threshold | 2,682,112 | 5,364,224 | 5,364,224 | 26,821,120 |
| Feasibility condition | Pass | Pass | Fail | Fail |
| Variance condition | Fail | Pass | Pass | Pass |
| Installed routes | 1 | 2 | 1 | 1 |

*Alternative metrics in C/D are theoretical, not directly displayed at R1. RD in D is inferred from the unchanged downstream configuration verified in C.*

The primary metric is $256(6476+4001)=2,682,112$. The alternative metric before the downstream modification is $256(6476+5001)=2,938,112$. Increasing downstream delay by 30,000 microseconds adds $256(3000)=768,000$, giving the theoretical metric 3,706,112. The minimum integer variance for the feasible alternative in Test B is 2 (metric ratio approximately 1.095).

![Variance thresholds](graphs/variance-threshold.png)

The alternative falls within the variance threshold in B, C and D, but this alone does not guarantee installation.

![Feasibility comparison](graphs/feasibility-comparison.png)

The alternative RD exceeds FD in C and D, preventing unequal-cost installation for the target.

![Installed route counts](graphs/installed-routes.png)

Only Test B installs both routes to the target network.

## Additional observation — Destination-specific eligibility

| Parameter | 10.0.4.0/24 | 10.0.6.4/30 |
|---|---:|---:|
| FD | 2,682,112 | 3,193,856 |
| Alternative RD | 2,938,112 | 2,937,856 |
| Alternative metric | 3,706,112 (calculated) | 3,705,856 (observed) |
| Feasibility condition | Fail | Pass |
| Installed routes in C/D | 1 | 2 |

The simultaneous presence of two routes for 10.0.6.4/30 and one for 10.0.4.0/24 demonstrates that eligibility is evaluated per destination, despite variance being configured for the entire EIGRP process.

## Limitations

- Packet Tracer omits the non-feasible target alternative even from `show ip eigrp topology all-links`. The precise cause is not established; the experiment does not prove whether this is a simulator display limitation or another route-processing behavior.
- The theoretical metric for the omitted route is derived from the verified interface settings and R3's advertised distance, rather than measured at R1.
- Route installation was verified, but actual traffic proportions were not measured. The reported traffic share counts of 1 and 1 in Test B do not establish a measured 50/50 split.
- Ping RTT is a connectivity observation, not a measurement of configured EIGRP delay or comparative throughput.

## Conclusion

The four scenarios demonstrate that EIGRP can install unequal-cost routes when the alternative satisfies both the feasibility and variance conditions. Increasing variance from 1 to 2 enabled the feasible alternative, while increasing downstream delay subsequently made it ineligible. Raising variance to 10 did not restore that route. These results illustrate the distinction between metric-based route eligibility and DUAL's loop-free feasibility constraint.
