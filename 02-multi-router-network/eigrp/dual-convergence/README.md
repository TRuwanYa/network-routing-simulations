# EIGRP DUAL Convergence Analysis

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9) ![EIGRP](https://img.shields.io/badge/EIGRP-AS%20100-047857) ![Status](https://img.shields.io/badge/Test%20A-Completed-047857) ![Status](https://img.shields.io/badge/Test%20B-Completed-047857)

## Objective

Investigate how the availability of a feasible successor affects EIGRP recovery after the loss of a primary route. Compare local successor replacement with the expected diffusing computation when no feasible successor exists.

## Experimental setup

The four-router campus backbone is reused, with EIGRP AS 100. The source is CO-PC1 and the destination is CE-PC at `10.0.4.3` (`10.0.4.0/24`). R1–R2 is the failed link in both scenarios. R1 Serial0/3/0 retains a configured delay of 30,000 µs; R3 Serial0/3/1 uses 20,000 µs in Test A and 50,000 µs in Test B. Configured delay is a routing metric input, not a measured physical latency.

## Theoretical background

A feasible successor is a prequalified loop-free alternative satisfying `RD < FD`, where RD is the neighbour’s reported distance and FD is the local feasibility threshold. When the successor fails, DUAL can use a feasible successor without a diffusing computation for that destination. If none exists, a Query/Reply computation is expected before selecting a new successor. Other destinations may independently require queries.

## Test A — Failure with a feasible successor

![Test A topology](test%20A.png)

*Figure: User-provided failure scenario. The green path is the feasible successor before failure and becomes the successor afterward.*

Prepare R3 with `interface Serial0/3/1` and `delay 2000`. Verify the initial topology and traffic counters, then shut down R1 Serial0/3/1. Observe EIGRP/ICMP events in Simulation Mode and verify recovered connectivity in Realtime Mode.

### A.1 — Initial topology table

Command: `show ip eigrp topology`

![Initial topology table](screenshots/01-test-a-initial-topology.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
P 10.0.4.0/24, 1 successors, FD is 2682112
    via 10.0.6.13 (2682112/2170112), Serial0/3/1
    via 10.0.6.2 (2938112/2170112), Serial0/3/0
```

The first path is the successor through R2. The second path through R3 is a feasible successor because its reported distance (2,170,112) is strictly below R1’s displayed FD (2,682,112). `P` indicates a stable, Passive route.

### A.2 — Initial routing table

Command: `show ip route eigrp`

![Initial routing table](screenshots/02-test-a-initial-routing-table.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
D 10.0.4.0/24 [90/2682112] via 10.0.6.13
```

`D` identifies EIGRP; 90 is internal EIGRP administrative distance. Only R2 is installed for this destination before failure.

### A.3 — Initial traceroute

Command: `tracert 10.0.4.3`

![Initial traceroute](screenshots/03-test-a-initial-traceroute.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
1  10.0.1.254
2  10.0.6.13
3  10.0.6.6
4  10.0.4.3
Trace complete.
```

Hop 2 identifies R2 as the initial next hop. Hop 3 is an address belonging to R4; the address used in an ICMP response need not identify the ingress interface. The destination responds successfully.

### A.4 — Initial traffic counters

Command: `show ip eigrp traffic`

![Initial traffic counters](screenshots/04-test-a-initial-eigrp-traffic.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
Hellos sent/received: 240/235
Updates sent/received: 33/30
Queries sent/received: 0/1
Replies sent/received: 1/0
Acks sent/received: 26/27
```

These cumulative counters establish the pre-failure reference; they are not zeroed and cover the entire EIGRP process.

### A.5 — Controlled link failure

Command: R1 CLI

![Controlled link failure](screenshots/05-test-a-link-failure.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
interface Serial0/3/1
shutdown
%LINK-5-CHANGED: Interface Serial0/3/1, changed state to administratively down
%DUAL-5-NBRCHANGE: IP-EIGRP 100: Neighbor 10.0.6.13 (Serial0/3/1) is down: interface down
```

The shutdown and neighbour-down message confirm the intended R1–R2 failure. The R1–R3 interface remains available.

### A.6 — Simulation event list

Command: Simulation panel

![Simulation event list](screenshots/06-test-a-simulation-events.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
Event List Filters - Visible Events
EIGRP, ICMP
Captured to: 0.182 s
```

The filters restrict visible events to EIGRP and ICMP. The screenshot does not expose packet types or destination TLVs, so it cannot establish target-specific Query/Reply behaviour. The captured time is not a convergence measurement.

### A.7 — Post-failure topology

Command: `show ip eigrp topology`

![Post-failure topology](screenshots/07-test-a-post-failure-topology.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
P 10.0.4.0/24, 1 successors, FD is 2938112
    via 10.0.6.2 (2938112/2170112), Serial0/3/0
```

R3 is now the sole displayed successor and the route is Passive. Packet Tracer displays the new FD as 2,938,112; this is recorded as observed rather than generalized to historical FD handling in production IOS. The snapshot does not prove that the route never entered Active state.

### A.8 — Post-failure routing table

Command: `show ip route eigrp`

![Post-failure routing table](screenshots/08-test-a-post-failure-routing-table.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
D 10.0.4.0/24 [90/2938112] via 10.0.6.2
```

The forwarding entry now uses R3. Other destinations, including 10.0.2.0/24 and 10.0.5.0/24, also changed paths, which matters when interpreting process-wide counters.

### A.9 — Connectivity recovery

Command: `ping 10.0.4.3`

![Connectivity recovery](screenshots/09-test-a-post-failure-ping.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Minimum = 2ms, Maximum = 12ms, Average = 6ms
```

All four probes succeeded after convergence in Realtime Mode. RTT is not convergence time. The earlier interrupted Simulation Mode pings are excluded from quantitative loss analysis.

### A.10 — Post-failure traceroute

Command: `tracert 10.0.4.3`

![Post-failure traceroute](screenshots/10-test-a-post-failure-traceroute.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
1  10.0.1.254
2  10.0.6.2
3  10.0.6.6
4  10.0.4.3
Trace complete.
```

Hop 2 changes from R2 to R3, confirming the alternate forwarding path R1 → R3 → R4. The destination remains reachable.

### A.11 — Final traffic counters

Command: `show ip eigrp traffic`

![Final traffic counters](screenshots/11-test-a-final-eigrp-traffic.png)

**Lines to examine** (selected fields; unrelated columns omitted):

```text
Hellos sent/received: 288/283
Updates sent/received: 41/34
Queries sent/received: 8/1
Replies sent/received: 1/8
Acks sent/received: 38/43
```

R1 sent eight additional Queries and received eight additional Replies across the process. This does not contradict feasible-successor recovery for the target: other destinations were affected. Without destination-specific packet evidence, the target’s Query/Reply exchange remains unverified. SIA counters remain zero and input queue drops are zero.

## Test A — Results and analysis

| Measurement | Before failure | After failure |
|---|---|---|
| Successor | R2 | R3 |
| Next hop | 10.0.6.13 | 10.0.6.2 |
| Installed metric | 2,682,112 | 2,938,112 |
| Displayed state | Passive | Passive |
| Forwarding path | R1 → R2 → R4 | R1 → R3 → R4 |
| Post-convergence ping | — | 4/4, 0% loss |

![Installed metric comparison](graphs/route-metric.png)

The installed metric increased by 256,000 (9.54%), matching the pre-failure alternative metric exactly. This confirms successor replacement, not a measured increase in latency.

| Packet type | Initial sent/received | Final sent/received | Increase sent/received |
|---|---:|---:|---:|
| Hello | 240/235 | 288/283 | 48/48 |
| Update | 33/30 | 41/34 | 8/4 |
| Query | 0/1 | 8/1 | 8/0 |
| Reply | 1/0 | 1/8 | 0/8 |
| ACK | 26/27 | 38/43 | 12/16 |
| SIA Query | 0/0 | 0/0 | 0/0 |
| SIA Reply | 0/0 | 0/0 | 0/0 |

![Traffic counter changes](graphs/traffic-counter-deltas.png)

The counter differences cover the entire observation interval, including background traffic and all destinations. They cannot establish the target route's convergence mechanism or exact duration.

## Test B — Failure without a feasible successor

![Test B topology](test%20B.png)

The yellow path is not eligible as a feasible successor **before failure**. It can become the successor after DUAL recomputes the route.

Restore R1 Serial0/3/1 (`no shutdown`) and ensure its delay is 20,000 µs (`delay 2000`). Keep R1 Serial0/3/0 at `delay 3000`. On R3 configure Serial0/3/1 with `delay 5000`. Wait for adjacency and routing stability before repeating the failure.

### B.1 — Downstream interface modification

Command: R3: `show interfaces Serial0/3/1`

![Downstream interface modification](screenshots/12-test-b-downstream-delay.png)

**Lines to examine** (selected fields):

```text
Internet address is 10.0.6.5/30
MTU 1500 bytes, BW 1544 Kbit, DLY 50000 usec
```

The R3–R4 interface remains up. Increasing its configured delay raises the distance R3 advertises to R1.

### B.2 — R3 topology

Command: R3: `show ip eigrp topology`

![R3 topology](screenshots/13-test-b-r3-topology.png)

**Lines to examine** (selected fields):

```text
P 10.0.4.0/24, 1 successors, FD is 2938112
    via 10.0.6.6 (2938112/2816), Serial0/3/1
```

R3 still reaches the target directly through R4. Its distance is 2,938,112, the expected reported distance at R1.

### B.3 — R1 initial topology

Command: R1: `show ip eigrp topology all-links`

![R1 initial topology](screenshots/14-test-b-initial-topology.png)

**Lines to examine** (selected fields):

```text
P 10.0.4.0/24, 1 successors, FD is 2682112
    via 10.0.6.13 (2682112/2170112), Serial0/3/1
```

R3’s distance exceeds R1’s FD by 256,000. The feasibility condition fails. The alternative is absent even from all-links; the output does not establish why it is absent.

### B.4 — Initial routing table

Command: R1: `show ip route eigrp`

![Initial routing table](screenshots/15-test-b-initial-routing-table.png)

**Lines to examine** (selected fields):

```text
D 10.0.4.0/24 [90/2682112] via 10.0.6.13
```

The primary route remains unchanged, controlling the initial forwarding path across both tests.

### B.5 — Initial traceroute

Command: CO-PC1: `tracert 10.0.4.3`

![Initial traceroute](screenshots/16-test-b-initial-traceroute.png)

**Lines to examine** (selected fields):

```text
1  10.0.1.254
2  10.0.6.13
3  10.0.6.9
4  10.0.4.3
```

Hop 2 confirms R2 is the initial next hop; the destination is reachable.

### B.6 — Initial traffic counters

Command: R1: `show ip eigrp traffic`

![Initial traffic counters](screenshots/17-test-b-initial-eigrp-traffic.png)

**Lines to examine** (selected fields):

```text
Hellos sent/received: 990/982
Updates sent/received: 100/69
Queries sent/received: 18/4
Replies sent/received: 4/18
Acks sent/received: 83/113
```

These are cumulative process-wide counters recorded after correcting the Test B setup.

### B.7 — Controlled link failure

On R1:

```text
configure terminal
interface Serial0/3/1
shutdown
end
```

The same primary link is disabled as in Test A. The dedicated Test B shutdown/adjacency-down screenshot (`18-test-b-link-failure.png`) was not supplied; the subsequent routing table confirms the original connected subnet is no longer present and the target uses R3.

### B.8 — Simulation events

Command: Simulation Mode: EIGRP and ICMP filters

![Simulation events](screenshots/19-test-b-simulation-events.png)

**Lines to examine** (selected fields):

```text
0.418  R4  R3  EIGRP
0.975  R3  R4  EIGRP
1.918  R3  R1  EIGRP
Captured to: 4.729 s
```

EIGRP activity is visible on the surviving links. The list does not identify opcodes or destination prefixes. The capture endpoint is not a measured convergence duration.

### B.9 — Post-failure topology

Command: R1: `show ip eigrp topology`

![Post-failure topology](screenshots/20-test-b-post-failure-topology.png)

**Lines to examine** (selected fields):

```text
P 10.0.4.0/24, 1 successors, FD is 3706112
    via 10.0.6.2 (3706112/2938112), Serial0/3/0
```

R3 is now the successor and the destination is Passive. The observed metric exactly matches the prediction. The transient Active state was not captured.

### B.10 — Post-failure routing table

Command: R1: `show ip route eigrp`

![Post-failure routing table](screenshots/21-test-b-post-failure-routing-table.png)

**Lines to examine** (selected fields):

```text
D 10.0.4.0/24 [90/3706112] via 10.0.6.2
```

The replacement route is installed through R3. The route age is not convergence time.

### B.11 — Post-failure ping

Command: CO-PC1: `ping 10.0.4.3`

![Post-failure ping](screenshots/22-test-b-post-failure-ping.png)

**Lines to examine** (selected fields):

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Minimum = 11ms, Maximum = 17ms, Average = 13ms
```

All four probes succeeded after recovery. This does not measure packet loss during the failure.

### B.12 — Post-failure traceroute

Command: CO-PC1: `tracert 10.0.4.3`

![Post-failure traceroute](screenshots/23-test-b-post-failure-traceroute.png)

**Lines to examine** (selected fields):

```text
1  10.0.1.254
2  10.0.6.2
3  10.0.6.6
4  10.0.4.3
Trace complete.
```

The second hop changes to R3, confirming recovery via R1 → R3 → R4.

### B.13 — Final traffic counters (pending)

Run `show ip eigrp traffic` on R1 and save `24-test-b-final-eigrp-traffic.png`. Subtract the initial counters from B.6. No final Test B counter values are available, so no cross-test traffic comparison is claimed.

## Comparative analysis

### Feasibility condition

![Feasibility threshold](graphs/feasibility-comparison.png)

Test A: 2,170,112 < 2,682,112. Test B: 2,938,112 > 2,682,112. The downstream delay change removes the prequalified backup without removing physical connectivity.

### Composite metric verification

With default K-values, the classic metric is `256 × (floor(10^7 / minimum bandwidth in kbps) + total delay in tens of microseconds)`.

| Scenario | Total configured delay | Predicted metric | Observed metric |
|---|---:|---:|---:|
| Initial primary (both) | 40,010 µs | 2,682,112 | 2,682,112 |
| Test A replacement | 50,010 µs | 2,938,112 | 2,938,112 |
| Test B replacement | 80,010 µs | 3,706,112 | 3,706,112 |

![Metric comparison](graphs/metric-comparison.png)

The minimum bandwidth is 1,544 kbps. Test B adds 30,000 µs of configured delay to the replacement path, increasing the metric by 768,000 relative to Test A. Both predicted metrics match observations exactly.

### Recovery results

| Measurement | Test A | Test B |
|---|---|---|
| Feasible successor before failure | Yes | No |
| Initial next hop | 10.0.6.13 | 10.0.6.13 |
| Replacement next hop | 10.0.6.2 | 10.0.6.2 |
| Metric increase from primary | 9.54% | 38.18% |
| Final route state | Passive | Passive |
| Post-recovery ping | 4/4 | 4/4 |
| Post-recovery loss | 0% | 0% |
| Minimum / average / maximum RTT | 2 / 6 / 12 ms | 11 / 13 / 17 ms |
| Target-specific Query/Reply | Not verified | Not verified |
| Exact convergence duration | Not measured | Not measured |

![Post-recovery RTT](graphs/recovery-rtt.png)

The RTT graph is descriptive of four probes per scenario, not a convergence-speed comparison. Configured interface delay is a metric input, not an imposed physical latency.

## Limitations

- Test B's dedicated shutdown screenshot and final traffic counters are missing.
- Packet Tracer did not display the non-feasible target alternative even in `all-links`; the feasibility assessment uses R3's observed distance and R1's FD. The reason for the omission is not established.
- Simulation events lack destination-specific opcode/TLV evidence; the expected DUAL diffusing computation is not directly captured.
- Process-wide counters include other destinations and background activity. Test A's eight additional Queries cannot be attributed to the target alone.
- The two simulation capture durations are not comparable convergence measurements. Interrupted Simulation Mode pings are excluded from quantitative loss analysis.
- Traceroute response addresses can differ from the ingress interface; the second hop and routing table establish the next-hop change.

## Conclusion

Both tests demonstrate successful EIGRP route recovery after primary link failure. Test A promotes an already qualified feasible successor, while Test B establishes a replacement route that did not meet the pre-failure feasibility condition. The observed metrics agree with the theoretical composite metric calculations and both scenarios restore end-to-end reachability. The findings are consistent with DUAL's loop-free route selection and recovery mechanisms, but do not establish a quantitative convergence-speed advantage or directly prove the target-specific Query/Reply sequence.
