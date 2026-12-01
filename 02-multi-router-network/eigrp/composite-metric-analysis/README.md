# EIGRP Composite Metric Analysis

**Cisco Packet Tracer | EIGRP AS 100 | Bandwidth and Delay Sensitivity**

## 1. Objective

Investigate how independently modifying configured interface bandwidth and delay affects EIGRP composite metrics, successor selection and forwarding. Validate the calculated metrics against simulation outputs and compare the routing mechanism with RIPv2 and OSPF.

## 2. Experimental setup

The existing campus backbone was retained without physical topology changes. R1 was used as the observation point, with CO-PC1 as the traffic source and `10.0.4.3` as the destination. The target prefix was `10.0.4.0/24`.

| Parameter | Path A | Path B |
|---|---|---|
| Next hop | 10.0.6.2 | 10.0.6.13 |
| Outgoing interface | Serial0/3/0 | Serial0/3/1 |
| Baseline bandwidth | 1544 kbps | 1544 kbps (assumed unchanged) |
| Baseline delay | 20,000 µs | 20,000 µs (assumed unchanged) |
| Baseline metric | 2,682,112 | 2,682,112 |

Only R1's Serial0/3/0 was modified. EIGRP variance remained 1. The baseline had two equal-cost successors.

## 3. Metric calculation

With default K-values (K1 = K3 = 1; K2 = K4 = K5 = 0), classic EIGRP uses:

$$M=256\left(\left\lfloor\frac{10^7}{BW_{min}}\right\rfloor+\frac{\sum D_{\mu s}}{10}\right)$$

The bandwidth component uses the minimum configured bandwidth along the path, whereas delay is cumulative. The baseline metric implies a cumulative delay of 40,010 µs, consistent with two 20,000 µs serial links and a 10 µs destination LAN interface.

| Test | Calculation | Predicted metric |
|---|---|---:|
| Baseline | 256 × (6476 + 4001) | 2,682,112 |
| Delay only | 256 × (6476 + 5001) | 2,938,112 |
| Bandwidth only | 256 × (10000 + 4001) | 3,584,256 |
| Combined | 256 × (10000 + 5001) | 3,840,256 |

## 4. Procedure

Apply each configuration independently on R1, allowing routing to stabilise between tests.

```cisco
! Test A — delay only
configure terminal
interface Serial0/3/0
bandwidth 1544
delay 3000
end

! Test B — bandwidth only
configure terminal
interface Serial0/3/0
delay 2000
bandwidth 1000
end

! Test C — combined
configure terminal
interface Serial0/3/0
bandwidth 1000
delay 3000
end
```

The `delay` command uses units of 10 µs. These commands change routing metric parameters, not physical transmission speed or measured latency.

Verification commands:

```cisco
show interfaces Serial0/3/0
show ip eigrp topology all-links
show ip route eigrp
```

From CO-PC1: `tracert 10.0.4.3`.

## 5. Results

| Test | BW (kbps) | Delay (µs) | Predicted A | Observed A | Observed B | Increase A |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 1544 | 20,000 | 2,682,112 | 2,682,112 | 2,682,112 | 0.00% |
| Delay only | 1544 | 30,000 | 2,938,112 | 2,938,112 | 2,682,112 | 9.54% |
| Bandwidth only | 1000 | 20,000 | 3,584,256 | 3,584,256 | 2,682,112 | 33.64% |
| Combined | 1000 | 30,000 | 3,840,256 | 3,840,256 | 2,682,112 | 43.18% |

### 5.1 Path metric comparison

![Path metric comparison](graphs/path-metrics.png)

Path A's metric increased under every modification, while Path B remained unchanged. Consequently, the baseline equal-cost multipath configuration became a single preferred route via Serial0/3/1.

### 5.2 Theoretical validation

![Theoretical versus observed metrics](graphs/theoretical-vs-observed.png)

All four observed metrics matched the theoretical predictions exactly (0% prediction error for these configurations).

### 5.3 Relative metric sensitivity

![Relative metric increase](graphs/metric-increase.png)

For the selected parameter changes, reducing bandwidth produced a larger metric increase than increasing delay. This does not establish that bandwidth is universally more influential; the result depends on the magnitude of each change and the path bottleneck.

## 6. Routing behaviour and feasibility

The final corrected topology entry was:

```text
P 10.0.4.0/24, 1 successors, FD is 2682112
  via 10.0.6.13 (2682112/2170112), Serial0/3/1
  via 10.0.6.2  (3840256/2170112), Serial0/3/0
```

Path B became the successor. Path A remained a feasible successor because its reported distance (2,170,112) was less than the feasible distance (2,682,112), despite its higher total metric. The route remained passive (stable).

The final traceroute confirmed successful forwarding via `10.0.1.254 → 10.0.6.13 → 10.0.6.9 → 10.0.4.3`.

An additional observation was that the route to `10.0.3.0/24` changed from the direct backbone link via 10.0.6.2 (metric 2,170,112) to the longer ring path via 10.0.6.13 (metric 3,194,112). The modified direct path had a metric of 3,328,256. EIGRP therefore preferred the lower-metric path rather than the fewer-hop path.

## 7. Comparison with RIP and OSPF

| Characteristic | RIPv2 | Default OSPF | Default EIGRP |
|---|---|---|---|
| Metric basis | Hop count | Interface cost, normally bandwidth-derived | Minimum bandwidth and cumulative delay |
| Configured delay change | No direct effect | No direct effect | Metric changes |
| Configured bandwidth change | No direct effect | May change cost | May change metric |
| Longer path preferred | Not when hop count is higher | Possible | Possible |

This comparison describes protocol mechanisms; RIP and OSPF were not rerun under these exact configurations in this experiment.

## 8. Experimental evidence

### Test A — Delay only

Bandwidth 1544 kbps; delay 30,000 µs. Path A: 2,938,112; Path B: 2,682,112.

**Delay modified interface**

![Delay modified interface](screenshots/01-delay-modified-interface.png)

**Delay modified topology**

![Delay modified topology](screenshots/02-delay-modified-topology.png)

**Delay modified routing table**

![Delay modified routing table](screenshots/03-delay-modified-routing-table.png)

**Delay modified traceroute**

![Delay modified traceroute](screenshots/04-delay-modified-traceroute.png)

### Test B — Bandwidth only

Bandwidth 1000 kbps; delay 20,000 µs. Path A: 3,584,256; Path B: 2,682,112.

**Bandwidth modified interface**

![Bandwidth modified interface](screenshots/05-bandwidth-modified-interface.png)

**Bandwidth modified topology**

![Bandwidth modified topology](screenshots/06-bandwidth-modified-topology.png)

**Bandwidth modified routing table**

![Bandwidth modified routing table](screenshots/07-bandwidth-modified-routing-table.png)

**Bandwidth modified traceroute**

![Bandwidth modified traceroute](screenshots/08-bandwidth-modified-traceroute.png)

### Test C — Combined modification

Bandwidth 1000 kbps; delay 30,000 µs. Path A: 3,840,256; Path B: 2,682,112.

The corrected interface, topology and routing outputs were supplied as CLI text rather than screenshots. The earlier screenshots 09–11 show the incorrect delay and are excluded.

```text
Serial0/3/0 is up, line protocol is up (connected)
MTU 1500 bytes, BW 1000 Kbit, DLY 30000 usec,

P 10.0.4.0/24, 1 successors, FD is 2682112
         via 10.0.6.13 (2682112/2170112), Serial0/3/1
         via 10.0.6.2 (3840256/2170112), Serial0/3/0

D       10.0.4.0/24 [90/2682112] via 10.0.6.13, 00:58:49, Serial0/3/1
```

**Corrected combined-test traceroute**

![Combined test traceroute](screenshots/12-combined-modified-traceroute.png)

## 9. Limitations and conclusion

An initial combined test used 300,000 µs instead of 30,000 µs; it was corrected and excluded from the final results. The experiment validates metric calculations and route selection in Packet Tracer, not physical throughput, latency or convergence performance.

The results demonstrate that EIGRP responds predictably to both bandwidth and delay changes, enabling more differentiated path selection than hop-count routing. The unchanged reported distance also demonstrates the distinction between total path cost and feasibility, providing a foundation for the next experiment on feasible successors.
