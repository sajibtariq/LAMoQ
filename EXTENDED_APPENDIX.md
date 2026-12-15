# LAMoQ — Extended Appendix

This document extends the appendix of the LAMoQ paper. It contains the transport characterization behind the paper's
Section III and the full evaluation results. All values come from the experiments reported in the paper; no additional
experiments were run for this document. The implementation, scripts, and raw data are not part of this repository at
this stage.

Notation follows the paper: quality tracks **low, low-mid, up-mid, high**; $\hat w$ smoothed congestion window (CWND),
$\hat r$ smoothed RTT, $T_g = 8\hat w/\hat r$ the CWND/RTT rate estimate at GOP $g$ and $\hat T_g$ its EWMA.
"QoE" always denotes the rescaled score defined in the paper, including the live-edge lag penalty.

**How to read this document.** Each part extends one part of the paper and starts with its key takeaways; the
tables and figures that follow give the details.

| In the paper | Extended here |
|---|---|
| Section III, Fig. 1 (L4S transport characterization) | [A](#a-additional-transport-characterization) |
| Section VI, Tables IV and V, Figs. 4 and 5 (results) | [B](#b-extended-evaluation-results) |
| Cascade +20 ms in Tables IV and V | [C](#c-rtt-sensitivity) |
| Rate margin $k$ in the RTT condition (Eq. (3)) | [D](#d-rate-margin-ablation) |
| Parameters in Table II | [E](#e-parameter-exploration) |

**Contents**
- [A. Additional Transport Characterization](#a-additional-transport-characterization): why RTT and CWND/RTT are usable
  ABR signals on an L4S path, and where CWND/RTT is limited.
- [B. Extended Evaluation Results](#b-extended-evaluation-results): all metrics with confidence intervals, the trace
  segments, and the adaptation behavior on severe, moderate, and stable profiles.
- [C. RTT Sensitivity](#c-rtt-sensitivity): LAMoQ on Cascade with 20 ms additional base RTT.
- [D. Rate-Margin Ablation](#d-rate-margin-ablation): LAMoQ with and without the rate margin $k$.
- [E. Parameter Exploration](#e-parameter-exploration): how the parameters were chosen and which variants were tried.

---

## A. Additional Transport Characterization

Section III of the paper (L4S Transport Characterization) compares the signals a relay can export (RTT and CWND/RTT) on
an L4S path and on conventional paths, using live MoQ traffic **without ABR** (a fixed track) and the same QUIC stack
(picoquic) for all congestion controllers (CCs). This part gives the setup and the complete measurements.

**Key takeaways.**
- Over L4S (Prague and DualPI2), the median queueing delay stays below 1 ms, against about 5–18 ms for CUBIC and BBRv1
  over FQ-CoDel (A.3).
- With a 2 ms absolute RTT threshold, Prague raises almost no false alarms under constant capacity (0.4/min, against
  31–40/min for CUBIC and BBRv1 over FQ-CoDel) (A.4).
- After a 10→2 Mb/s drop, Prague's RTT rises by only about 3 ms. At a 20 ms base RTT the relative threshold therefore
  does not fire, and LAMoQ detects this drop through its throughput condition (A.3, A.4).
- Under application-limited delivery, CWND/RTT reflects the congestion window rather than the spare capacity; after the
  drop, every CC's per-GOP CWND/RTT falls below 1.25 times the new capacity within about 1 s (A.5).
- Prague uses about 75% of a 4 Mb/s link under network-limited delivery (A.6).

![Transport characterization](figures/transport_characterization.png)

*Transport signals without ABR (20 ms base RTT), as Fig. 1 of the paper: (a) RTT-derived queueing delay, application-limited
(S3 before the drop) and network-limited (S2); (b) RTT and (c) smoothed rate signal around the 10→2→10 Mb/s capacity change
of S3 (median-response run per configuration).*

### A.1 Setup

Publisher and relay run on one host; the subscriber is behind an HTB bottleneck with a 20 ms base RTT (10 ms one-way
delay; measured unloaded RTT 20.3–21.5 ms). Each case has three runs.

| Case | Media rate (Mb/s) | Capacity (Mb/s) | Duration (s) | Used for (Section III and this part) |
|---|---|---|---|---|
| S1 | 3.2 | 4 | 60 | Congestion flags/min under constant capacity (false alarms; A.3, A.4) |
| S2 | >4 | 4 | 60 | Network-limited case: queueing delay (Fig. 1(a), right) and rate signals (A.3, A.5) |
| S3 | 3.2 | 10→2→10 | 90 | Before the drop (10 Mb/s): application-limited case, queueing delay (Fig. 1(a), left) and rate signals; the drop: RTT and rate response (Fig. 1(b, c)), detection, response times, offline replay (A.3–A.5) |

*Note:* The scenario table in the paper's appendix also lists a fourth case, S4 (media rate above 4 Mb/s,
capacity 4→1→4 Mb/s, 90 s). S4 was run but is not used for any result in the paper or in this document; the row will
be removed from the paper's appendix in a future revision.

| Parameter | Configuration |
|---|---|
| *Network and media* | |
| Base RTT | 20 ms |
| Bottleneck | HTB |
| DualPI2 | L4S step: 1 ms; classic target: 15 ms |
| FQ-CoDel | Target: 5 ms; ECN enabled |
| FIFO | pfifo_fast |
| Frame rate / GOP | 25 fps / 1 s |
| Nominal bitrate | 2.9 Mb/s (S1, S3); 5.85 Mb/s (S2) |
| Media rate | 3.2 Mb/s including framing (S1, S3); above the 4 Mb/s capacity (S2) |
| Dynamic phases | 30 s each (S3) |
| *Measurement and analysis* | |
| Warm-up | 5 s |
| Queueing delay | Smoothed RTT minus per-run minimum RTT |
| RTT sampling | Last smoothed RTT per 1 s interval (one GOP) |
| RTT baseline | Minimum of last 10 samples, including current |
| Rate sampling | Median per 1 s interval |
| Rate smoothing | EWMA ($\alpha = 0.3$) |
| Missing samples | Last observed value (rate signals) |
| Response threshold | 1.25× reduced capacity |
| Response window | 25 s after capacity drop |

The 2.9 Mb/s track carries about 3.2 Mb/s of payload including MoQ framing (unique stream bytes sent by the relay). On the
steady 4 Mb/s link (S1), CUBIC and BBRv1 deliver the full 3.2 Mb/s and are application-limited, whereas Prague delivers
only about 2.95 Mb/s and is therefore limited by its own sending rate (see A.5). The application-limited case for all CCs is
therefore the 10 Mb/s phase of S3 before the capacity drop; S1 is used only for the flag rate under constant capacity.

**Configurations.** *Primary (shown in the paper):* Prague over DualPI2 (L4S queue); CUBIC and BBRv1 over FQ-CoDel with
ECN. CUBIC and BBRv1 are selected because existing MoQ adaptation approaches use them (BANDIT and SPARQ, respectively); a
comparison of BBR versions is beyond the scope of this work. The conventional CCs in DualPI2's Classic queue (rows
"Classic" below) are the control that the paper shows as "CUBIC (Classic queue)".
*Diagnostic (this document only):* the conventional CCs over FIFO (`pfifo_fast`) and in DualPI2's L4S queue (rows
"L-diag.", see A.2).

### A.2 ECN configurations

DualPI2 assigns packets to its queues by their ECN codepoint: ECT(1) goes to the L4S queue, ECT(0) to the Classic queue.
For a fair control, the conventional CCs must therefore use ECT(0) over DualPI2; we ran them this way (rows "Classic",
all packets verified in the Classic queue). By default, our imquic extension marks all packets ECT(1), which places the
conventional CCs in the L4S queue; these runs are kept as **L-queue diagnostics** (rows "L-diag."). FQ-CoDel marks both
codepoints alike (a rerun with ECT(0) changed the median delay by about 1 ms or less), and FIFO does not mark.

### A.3 Queueing delay and RTT

Queueing delay is the smoothed RTT minus the run's minimum RTT (an RTT-derived estimate). Low delay comes from the L4S
queue together with an ECN-responsive CC: DualPI2's Classic queue behaves like FQ-CoDel, whereas CUBIC in the
L4S queue reaches about 1 ms; BBRv1, which largely ignores ECN, does not reach low delay there under network-limited
delivery (16.7 ms). After the drop from 10 to 2 Mb/s, the median RTT
rises by 3 ms with Prague, 15–35 ms over FQ-CoDel, 14–15 ms in DualPI2's Classic queue, and 38–440 ms over FIFO.

Values: median (P95) RTT-derived queueing delay in ms, mean of per-run values over three runs; flags/min at the 2 ms
absolute threshold on the steady link (S1). App.-lim.: S3 before the drop; Net.-lim.: S2; L-diag.: L-queue diagnostic.

| CC | Queue | App.-lim. | Net.-lim. | Flags/min |
|---|---|---|---|---|
| Prague | L4S | 0.58 (1.0) | 0.85 (1.6) | 0.4 |
| CUBIC | FQ-CoDel | 5.5 (7.2) | 10.6 (15.0) | 40.0 |
| BBRv1 | FQ-CoDel | 5.2 (6.3) | 17.5 (20.7) | 31.4 |
| CUBIC | Classic | 5.2 (6.4) | 13.9 (26.7) | 42.5 |
| BBRv1 | Classic | 3.3 (4.1) | 16.3 (20.0) | 26.8 |
| CUBIC | L-diag. | 0.5 (1.7) | 1.2 (1.9) | 0.7 |
| BBRv1 | L-diag. | 1.1 (1.6) | 16.7 (20.1) | 27.5 |
| CUBIC | FIFO | 5.3 (6.6) | 362 (2879) | 43.2 |
| BBRv1 | FIFO | 3.1 (5.2) | 19.8 (22.9) | 41.1 |

### A.4 RTT-based congestion detection

We sample the smoothed RTT $\hat r$ once per second (the GOP duration) and compare it with $r_{\min}$, the minimum of the
last 10 samples including the current one, as in the paper. The conditions below are built up step by step from the terms
of the paper's RTT condition $\kappa_{\mathrm{rtt}}$ (Eq. (3)) and are replayed offline on the recorded RTT and CWND (no
closed loop, no track switches):

- **Absolute threshold (ABS)**, as in Section III: $\hat r - r_{\min} > \delta$, with $\delta = 2$ ms (and 5 ms for comparison).
- **Relative threshold**: $\hat r / r_{\min} > \rho$, with $\rho = 1.5$.
- **RTT rise**: both thresholds together, i.e. $\kappa_{\mathrm{rtt}}$ without the rate margin.
- **RTT condition $\kappa_{\mathrm{rtt}}$**: the RTT rise and $T_g < k R_\ell$ with the rate margin $k = 1.25$ (Eq. (3)).
- **LAMoQ downgrade rule**: $\kappa_{\mathrm{rtt}}$ or the throughput condition $\kappa_{\mathrm{tp}}$ ($\hat T_g < \theta R_\ell$ for two
  consecutive GOPs), as in Algorithm 1.

The relative threshold dominates above a base RTT of $\delta/(\rho-1)=4$ ms, so at 20 ms the RTT rise requires about
10 ms; a moderate reduction (10→2 Mb/s) does not produce it on the L4S path, and LAMoQ then detects the drop through its
throughput condition. ABS here is the absolute threshold alone, without the rate margin $k$; the closed-loop ABS variant
of Section C keeps $k$. "Drop detected": runs in which the condition holds within 10 s of the drop, with the mean latency
(1 s resolution), out of 3 runs for Prague and 6 runs (CUBIC and BBRv1, 3 runs each) over FQ-CoDel; flags/min: samples
per minute satisfying the condition on the steady link S1 (false alarms).

All 3.6 flags/min of the LAMoQ downgrade rule for Prague come from the throughput condition, not from RTT: on S1,
Prague's CWND/RTT (about 2.8–2.9 Mb/s) lies only slightly above $\theta R_\ell$ (0.9 × 2.92 Mb/s = 2.63 Mb/s), so short dips
of the smoothed estimate meet the condition. These flags reflect a track at the limit of what Prague delivers on this link
(it delivers 2.95 of the 3.2 Mb/s media rate, see A.1), not RTT noise.

| Condition | Prague (L4S): drop detected | Prague (L4S): flags/min | CCs over FQ-CoDel: drop detected | CCs over FQ-CoDel: flags/min |
|---|---|---|---|---|
| ABS, $\delta$ = 2 ms | 3/3, 1 s | 0.4 | 6/6, 1 s | 31.4–40.0 |
| ABS, $\delta$ = 5 ms | 0/3 | 0 | 6/6, 1 s | 12–14 |
| Relative threshold, $\rho$ = 1.5 | 0/3 | 0 | 6/6, 1 s | 0–0.4 |
| RTT rise (relative and absolute) | 0/3 | 0 | 6/6, 1 s | 0–0.4 |
| RTT condition $\kappa_{\mathrm{rtt}}$ (with rate margin $k$) | 0/3 | 0 | 6/6, 1 s | 0 |
| LAMoQ downgrade rule ($\kappa_{\mathrm{rtt}}$ or $\kappa_{\mathrm{tp}}$) | 3/3, 6.7 s | 3.6 | 6/6, 1 s | 0 |

### A.5 Rate signals

CWND/RTT (8 × CWND / smoothed RTT) and BBR's bottleneck-bandwidth estimate (BtlBw) are both in Mb/s and smoothed
identically, but they are different quantities. Under application-limited delivery on the 10 Mb/s link, CWND/RTT
reflects the window rather than the link (Prague 7.1 Mb/s, CUBIC 13–15 Mb/s, and BBRv1 24–32 Mb/s; BBRv1's CWND/RTT is not in
the table, which shows its BtlBw), whereas BBRv1's BtlBw (9.2–13.0 Mb/s) is closer to capacity; under network-limited
delivery BtlBw matches the 4 Mb/s capacity. After the drop, the per-GOP CWND/RTT of every CC falls below
the threshold within about 1 s; the smoothed response times below mostly reflect smoothing and the pre-drop level.
BBR's pacing rate follows BtlBw (4.0–4.1 Mb/s under network-limited delivery). Sampling at GOP boundaries, as in LAMoQ,
changes the response times by at most 1 s.

Values in Mb/s: phase medians, mean of three runs. Response: time in seconds after the drop until the smoothed signal
falls below 1.25 times the reduced capacity (2.5 Mb/s), mean over the runs that respond within 25 s, with the number of
responding runs.

| Signal | Queue | App.-lim. | Net.-lim. | Response |
|---|---|---|---|---|
| Prague CWND/RTT | L4S | 7.1 | 2.9 | 5.3 (3/3) |
| CUBIC CWND/RTT | FQ-CoDel | 14.0 | 4.3 | 9.3 (3/3) |
| CUBIC CWND/RTT | Classic | 13.4 | 4.5 | 8.7 (3/3) |
| CUBIC CWND/RTT | L-diag. | 6.0 | 2.3 | 3.6 (3/3) |
| CUBIC CWND/RTT | FIFO | 14.6 | 4.5 | 13.0 (3/3) |
| BBRv1 BtlBw | FQ-CoDel | 13.0 | 4.0 | 13.6 (3/3) |
| BBRv1 BtlBw | Classic | 10.8 | 4.1 | 10.3 (3/3) |
| BBRv1 BtlBw | L-diag. | 9.2 | 4.0 | 9.0 (3/3) |
| BBRv1 BtlBw | FIFO | 10.6 | 4.0 | 12.6 (3/3) |

### A.6 Prague's link utilization

Under network-limited delivery Prague sends 2.99 Mb/s of QUIC packets (2.94 Mb/s payload) on the 4 Mb/s link: 75% in
QUIC bytes and 77% including UDP/IP/Ethernet headers (BBRv1: 99%). Its window is fully used, 20% of its packets are
CE-marked, and at most one packet was lost per run with no payload retransmitted. Varying the traffic (MoQ or a bulk
download) and DualPI2's L4S step threshold:

| Traffic | Step (ms) | Util. (%) | CE (%) | CWND (kB) | P95 delay (ms) | Flags/min (ABS, 2 ms) |
|---|---|---|---|---|---|---|
| MoQ | 1 | 75 | 20 | 7.7 | 1.6 | 0.4 |
| Bulk | 1 | 78 | 21 | 7.9 | 1.4 | 0.0 |
| MoQ | 5 | 82 | 9 | 8.9 | 4.0 | 15.0 |
| Bulk | 5 | 84 | 8 | 9.0 | 4.0 | 14.1 |

Bulk traffic adds 3 points and the larger threshold 7 points, at the cost of more RTT variation. Even then, Prague's
CWND (9 kB) stays below the path bandwidth-delay product (≈10 kB of QUIC bytes at 20.5 ms, about 7 packets). The cause
of the remaining under-utilization was not identified.

---

## B. Extended Evaluation Results

This part extends Section VI (Results) of the paper. B.1 gives all metrics with confidence intervals (the paper's
Tables IV and V in one table) and the stall–VMAF figure; B.2 the individual trace segments; B.3–B.5 the adaptation
behavior behind the severe, moderate, and stable results. The Cascade +20 ms results are in Part C, the rate-margin
ablation in Part D.

**Key takeaways** (as in the paper):
- **Severe drops** (Spike, Cascade, Trace-Severe). On Spike and Cascade, LAMoQ requests a lower track 0.2 s after the drop, against 15.7 s or
  no downgrade at all for Rate (B.3). Its stall time is 4.4–6.7 s against 15.0–43.8 s for Rate, and it has the highest
  mean QoE among LAMoQ, Rate, and Hybrid, at the cost of more quality switches (5.0–8.0 vs. 1.8–2.2 per minute) (B.1).
- **Moderate variations** (Brief Dips, Trace-Moderate). LAMoQ still stalls less than Rate, but short RTT rises trigger
  downgrades and the conservative upgrade rule delays the return, so its VMAF and QoE are lower than Rate's (3.32 vs. 3.78
  and 3.15 vs. 3.74) (B.4). On the trace sets, the sign of the LAMoQ–Rate QoE difference is the same on every segment (B.2).
- **Stable capacity** (Stable-tight, Stable-wide). All ABRs reach the highest sustainable track within about 12–21 s and
  their QoE differs by at most 0.15 (B.5).
- **Trial upgrades.** On the low track, delivery is application-limited and $T_g$ overestimates the capacity, so LAMoQ
  makes one-level upgrades that are reversed within 3 s (about 2–5 per run on severe and moderate profiles) (B.3).

### B.1 Full results

Mean ± 95% CI over runs (t-distribution); VMAF and QoE are dimensionless, stall and lag in seconds. QS: activated
quality switches per minute; PR: playback-rate deviation in % (abbreviations as in the paper's Table IV). For the trace
sets, the interval is a descriptive run-level interval over 25 runs on five segments (five conditions, Section B.2).

| Scenario | ABR | n | VMAF | Stall (s) | Lag (s) | QS (/min) | PR (%) | QoE |
|---|---|---|---|---|---|---|---|---|
| Spike | LAMoQ | 10 | 60.1 ± 1.5 | 6.7 ± 3.9 | 2.09 ± 0.77 | 6.7 ± 0.3 | 2.4 ± 0.7 | 2.37 ± 0.35 |
|  | Rate | 10 | 65.0 ± 0.7 | 15.0 ± 0.1 | 7.40 ± 0.01 | 2.0 ± 0.0 | 0.3 ± 0.0 | 1.83 ± 0.05 |
|  | Hybrid | 10 | 58.0 ± 3.8 | 12.7 ± 4.6 | 3.11 ± 0.72 | 6.5 ± 0.4 | 1.7 ± 0.4 | 1.83 ± 0.47 |
|  | Reference | 10 | 73.3 ± 4.5 | 8.1 ± 5.0 | 2.72 ± 1.04 | 3.0 ± 0.0 | 2.6 ± 0.3 | 3.01 ± 0.59 |
| Cascade | LAMoQ | 10 | 72.9 ± 0.7 | 4.4 ± 0.7 | 1.20 ± 0.18 | 5.0 ± 0.2 | 2.7 ± 0.4 | 3.35 ± 0.06 |
|  | Rate | 10 | 67.8 ± 1.4 | 39.3 ± 1.5 | 6.60 ± 0.21 | 1.8 ± 0.1 | 1.2 ± 0.2 | 1.92 ± 0.11 |
|  | Hybrid | 10 | 73.1 ± 0.8 | 6.2 ± 2.5 | 1.49 ± 0.36 | 5.0 ± 0.4 | 3.1 ± 0.3 | 3.27 ± 0.12 |
|  | Reference | 10 | 81.5 ± 0.3 | 5.8 ± 3.2 | 1.21 ± 0.42 | 2.0 ± 0.0 | 2.1 ± 0.8 | 3.88 ± 0.15 |
| Trace-Severe | LAMoQ | 25 | 56.7 ± 1.1 | 6.5 ± 0.9 | 1.61 ± 0.17 | 8.0 ± 0.3 | 3.9 ± 0.2 | 2.39 ± 0.06 |
|  | Rate | 25 | 55.8 ± 3.7 | 43.8 ± 3.7 | 8.61 ± 1.69 | 2.2 ± 0.3 | 1.6 ± 0.2 | 0.83 ± 0.38 |
|  | Hybrid | 25 | 58.1 ± 1.3 | 7.8 ± 0.8 | 1.68 ± 0.17 | 8.4 ± 0.3 | 4.0 ± 0.2 | 2.36 ± 0.05 |
|  | Reference | 25 | 73.5 ± 1.5 | 8.4 ± 1.5 | 1.51 ± 0.09 | 22.3 ± 2.3 | 3.9 ± 0.2 | 3.08 ± 0.12 |
| Brief Dips | LAMoQ | 10 | 75.3 ± 1.5 | 2.1 ± 0.6 | 0.85 ± 0.13 | 7.7 ± 0.8 | 2.5 ± 0.5 | 3.32 ± 0.07 |
|  | Rate | 10 | 81.6 ± 0.9 | 4.4 ± 2.9 | 1.59 ± 0.76 | 1.6 ± 0.2 | 0.8 ± 0.4 | 3.78 ± 0.23 |
|  | Hybrid | 10 | 77.8 ± 1.5 | 4.3 ± 1.9 | 1.22 ± 0.26 | 6.7 ± 0.4 | 3.2 ± 0.1 | 3.38 ± 0.15 |
|  | Reference* | 10 | 80.7 ± 3.1 | 14.1 ± 3.7 | 2.44 ± 0.50 | 3.0 ± 0.0 | 3.0 ± 0.7 | 3.13 ± 0.30 |
| Trace-Moderate | LAMoQ | 25 | 68.9 ± 1.0 | 1.9 ± 1.1 | 0.73 ± 0.10 | 7.8 ± 0.3 | 1.1 ± 0.3 | 3.15 ± 0.09 |
|  | Rate | 25 | 82.1 ± 0.9 | 6.6 ± 1.3 | 1.63 ± 0.22 | 1.2 ± 0.2 | 2.9 ± 0.3 | 3.74 ± 0.11 |
|  | Hybrid | 25 | 70.3 ± 0.9 | 1.1 ± 0.6 | 0.66 ± 0.06 | 7.6 ± 0.5 | 0.8 ± 0.3 | 3.25 ± 0.06 |
|  | Reference | 25 | 81.1 ± 0.7 | 2.7 ± 0.9 | 1.06 ± 0.59 | 20.0 ± 2.5 | 1.6 ± 0.3 | 3.84 ± 0.08 |
| Stable-tight | LAMoQ | 10 | 83.0 ± 0.5 | 0.0 ± 0.1 | 0.59 ± 0.01 | 1.0 ± 0.0 | 0.2 ± 0.0 | 4.18 ± 0.03 |
|  | Rate | 10 | 82.7 ± 0.2 | 0.0 ± 0.0 | 0.55 ± 0.06 | 1.0 ± 0.0 | 0.1 ± 0.0 | 4.14 ± 0.02 |
|  | Hybrid | 10 | 82.7 ± 0.5 | 0.1 ± 0.1 | 0.58 ± 0.04 | 1.1 ± 0.2 | 0.2 ± 0.0 | 4.16 ± 0.03 |
|  | Reference | 10 | 86.8 ± 0.4 | 0.1 ± 0.1 | 0.59 ± 0.05 | 0.5 ± 0.0 | 0.2 ± 0.1 | 4.37 ± 0.02 |
| Stable-wide | LAMoQ | 10 | 85.8 ± 0.6 | 0.1 ± 0.2 | 0.60 ± 0.02 | 1.6 ± 0.2 | 0.2 ± 0.1 | 4.27 ± 0.06 |
|  | Rate | 10 | 86.7 ± 0.3 | 2.8 ± 1.3 | 0.84 ± 0.13 | 1.5 ± 0.0 | 2.5 ± 1.1 | 4.12 ± 0.09 |
|  | Hybrid | 10 | 85.7 ± 0.6 | 1.7 ± 1.3 | 0.70 ± 0.11 | 1.6 ± 0.2 | 1.6 ± 1.1 | 4.16 ± 0.09 |
|  | Reference | 10 | 91.3 ± 0.1 | 0.7 ± 1.0 | 0.66 ± 0.12 | 0.5 ± 0.0 | 0.7 ± 0.9 | 4.52 ± 0.06 |

\*Reference on Brief Dips is omitted from the paper's tables (marked "–") because it stalls at the dips; its results are
given here for completeness. It follows the scheduled capacity, so it switches down at each 0.5 s dip and back to high
about 0.5 s later; with 1 s GOPs the new track arrives only after the dip, and the time until the first object of the
returning high track grows from dip to dip, so each dip ends in a stall. Its QoE (3.13) is below LAMoQ's (3.32), with
overlapping confidence intervals. Reference is unavailable for Cascade +20 ms (see Part C).

![Stall vs VMAF](figures/stall_vmaf.png)

*Stall time vs. VMAF across severe, moderate, and stable scenarios, as Fig. 5 of the paper (mean ± 95% CI; colour: ABR,
marker: profile; Reference hollow). The x-axis is symmetric-logarithmic (linear below 1 s). Up and to the left is better.
As in the paper, Reference is not shown for Brief Dips and is unavailable for Cascade +20 ms.*

### B.2 Trace segments

Capacity statistics in Mb/s, the time during which the capacity is below the bitrate of the lowest track (0.46 Mb/s), i.e. when even the lowest track cannot be sustained, and the mean QoE of five runs per segment. The sign of the
LAMoQ–Rate QoE difference is the same on all five segments of each set: LAMoQ is higher on every Trace-Severe segment,
Rate on every Trace-Moderate segment.

| Trace | Segment | Mean capacity | Std | Time below lowest track (s) | QoE LAMoQ | QoE Rate |
|---|---|---|---|---|---|---|
| Severe | 1 | 3.69 | 2.84 | 23 | 2.20 | 0.57 |
|  | 2 | 3.85 | 2.01 | 10 | 2.55 | 1.49 |
|  | 3 | 4.93 | 3.61 | 12 | 2.39 | -0.61 |
|  | 4 | 4.47 | 3.40 | 8 | 2.45 | 1.31 |
|  | 5 | 3.96 | 2.17 | 9 | 2.36 | 1.42 |
| Moderate | 1 | 4.58 | 1.64 | 0 | 3.29 | 4.00 |
|  | 2 | 4.15 | 1.52 | 0 | 3.12 | 3.25 |
|  | 3 | 4.13 | 1.34 | 0 | 3.11 | 3.78 |
|  | 4 | 4.40 | 1.71 | 1 | 3.05 | 3.78 |
|  | 5 | 4.19 | 1.31 | 0 | 3.17 | 3.88 |

### B.3 Severe scenarios: response, sustainable track, and recovery

![Cascade run 10](figures/cascade_run10.png)

*Cascade, run 10 (median QoE for LAMoQ and Rate), as Fig. 4 of the paper: (a) capacity and requested quality (360p–1080p,
i.e. low to high, at their nominal bitrates); (b) throughput estimates: per-GOP values (LAMoQ $T_g$: dots; Rate: squares)
and their EWMAs; (c) LAMoQ's relay-reported RTT with adaptation events: LAMoQ downgrades by the RTT condition ("RTT
trigger") or the throughput condition ("Rate-shortfall trigger"), LAMoQ upgrades (red: reversed within 3 s, "failed
upgrade"), and Rate's downgrades; the annotations give each ABR's first downgrade decision after the drop (LAMoQ +0.2 s,
Rate +14 s in this run); (d) playback stalls. Shaded: 0.7 Mb/s phase.*

When the capacity drops to 0.7 Mb/s, LAMoQ's RTT condition requests a lower track within one GOP; a second downgrade one
GOP later requests the sustainable low track. Rate's per-GOP estimate is accurate once a GOP arrives, but an up-mid GOP
takes about 5 s at 0.7 Mb/s and Rate decides on a smoothed value after two such GOPs; its first downgrade selects low-mid,
which still exceeds the capacity. Medians over ten runs (seconds after the scheduled change):

| Profile | ABR | First downgrade decision | Sustainable track: decision | Sustainable track: first object | Recovery: first up-mid object | Mean stall in low phase (s) |
|---|---|---|---|---|---|---|
| Spike | LAMoQ | 0.2 | 1.2 | 3.5 | 9.2 | 6.5 |
|  | Rate | none | none | none | n/a | 14.9 |
|  | Hybrid | 0.2 | 5.2 | 9.5 (6/10) | 6.3 | 11.9 |
| Cascade | LAMoQ | 0.2 | 1.2 | 3.3 | 12.2 | 2.9 |
|  | Rate | 15.7 | none | none | 17.3 | 26.0 |
|  | Hybrid | 0.2 | 1.2 | 3.4 | 11.2 | 3.1 |

Times in seconds after the scheduled change, median over ten runs (number of runs in parentheses when not all respond);
stall: mean over runs within the low-capacity phase. "none": no such event within the phase; "n/a": the track was never left. Playback of the new track is not logged
separately; the first object marks its activation. Every LAMoQ downgrade in the evaluation is explained by either the RTT
condition or the throughput condition.

**Trial upgrades.** While LAMoQ is on the low track, delivery is application-limited and $T_g$ overestimates the capacity,
so it attempts one-level upgrades that the downgrade rule reverses: on average 2.1 reversed upgrades (within 3 s) per
Cascade run, 4.6 per Trace-Severe run, 2.6 per Trace-Moderate run, and none on the stable profiles. After the capacity
recovers, the 12-GOP cool-down delays the return to up-mid by about 12 s.

### B.4 Moderate scenarios

![Brief Dips](figures/briefdips_run.png)

*Brief Dips, median-QoE runs (LAMoQ run 10, Rate run 4); panels as in the Cascade figure (B.3). Capacity 7.5 Mb/s with
four 0.5 s dips (to 2.9 Mb/s at 20 and 60 s, to 1.3 Mb/s at 40 and 80 s; shaded). In this run each dip triggers at least
one RTT-based downgrade of LAMoQ, which returns to high 11–31 s later; Rate does not react to the dips.*

On both moderate profiles LAMoQ stalls and lags less than Rate but has lower VMAF (6.3 points on Brief Dips, 13.2 on
Trace-Moderate) and a lower QoE (3.32 vs. 3.78 and 3.15 vs. 3.74); Rate's QoE is higher on all five Trace-Moderate
segments (B.2). This follows from LAMoQ's asymmetric adaptation: a short dip raises the RTT enough to trigger a downgrade,
and the conservative upgrade path (six stable GOPs, 12-GOP cool-down) then keeps LAMoQ below the sustainable track for
many seconds, whereas Rate does not downgrade during the evaluated 0.5 s dips. Hybrid reaches a slightly higher mean QoE
than LAMoQ on both profiles (3.38 and 3.25).

### B.5 Stable scenarios

Stable-tight sustains up-mid but not high; on Stable-wide delivery stays application-limited even on high. Time until the
first object of the highest sustainable track and share of the session with that track requested:

| ABR | Stable-tight: reach (s) | Stable-tight: share | Stable-wide: reach (s) | Stable-wide: share |
|---|---|---|---|---|
| LAMoQ | 12.7 [9.3–16.3] | 0.88 | 21.3 [15.2–21.3] | 0.80 |
| Rate | 12.3 [12.3–12.3] | 0.88 | 18.3 [18.3–18.3] | 0.84 |
| Hybrid | 13.3 [11.3–16.3] | 0.86 | 21.2 [14.3–21.3] | 0.81 |

Reach: median [min–max] over ten runs; share: fraction of the session with that track requested, mean over runs.
No ABR had a reversed trial upgrade on these profiles; all made 2.0–3.1 upgrades per run. On Stable-wide, Rate's 2.8 s
of stalls consist of 0.25–0.5 s interruptions on the high track, unrelated to switches; their cause is not visible in
the logs.

---

## C. RTT Sensitivity

The main evaluation runs at the testbed's default base RTT of about 1 ms. To assess the effect of a higher RTT, Cascade
was repeated with 20 ms of additional base RTT on the relay–subscriber link ("Cascade +20 ms"); the paper reports it in
Tables IV and V and discusses it in Sections III and VI.

**Key takeaways** (as in the paper):
- **Fast downgrades still work.** The drop to 0.7 Mb/s raises LAMoQ's RTT by about 30 ms (43 ms at the default base RTT),
  so its RTT condition still triggers a downgrade within one GOP. LAMoQ and Hybrid have negligible stalls (0.0 and 0.1 s),
  against 46.9 s for Rate.
- **Upgrades are limited.** Under application-limited delivery, Prague's CWND stays small (4–5 kB), so the CC-derived
  estimate $T_g$ falls with the higher RTT. LAMoQ and Hybrid therefore never request a track above low-mid, and the
  negligible stalls reflect conservative track selection as well as fast congestion response.
- **Moderate drops are detected less easily.** Above a base RTT of 4 ms the relative threshold requires a larger RTT rise
  than the absolute one, so moderate capacity reductions may not trigger the RTT condition (Part A.4). Removing the
  relative threshold did not consistently improve QoE.
- **The Reference is unavailable** on Cascade +20 ms: it froze in all runs because Prague delivers far less than the link
  capacity at this RTT.

**Upgrades at higher RTT.** LAMoQ upgrades to high on Stable-wide but not beyond low-mid on Cascade with 20 ms additional
base RTT. Prague's CWND under application-limited delivery is similarly small in both cases (4–5 kB), so
$T_g = 8\cdot\mathrm{CWND}/\mathrm{RTT}$ scales with the inverse RTT. An upgrade requires $\eta\hat T_g$ to exceed the next
track's nominal bitrate ($\eta = 0.7$): at 22 ms this is $0.7 \times 1.85 \approx 1.3$ Mb/s, below up-mid (2.92 Mb/s),
whereas at 1.7 ms the estimate exceeds every track. Values are medians over all reports of the ten runs per scenario,
grouped by requested track. Why the window stays small was not verified.

| Scenario | Requested track | RTT (ms) | CWND (kB) | T_g (Mb/s) | EWMA (Mb/s) |
|---|---|---|---|---|---|
| Stable-wide | high | 1.7 | 4.1 | 19.1 | 19.2 |
| Stable-wide | up-mid | 1.9 | 4.7 | 20.5 | 21.4 |
| Stable-tight | up-mid | 5.9 | 3.4 | 4.7 | 4.7 |
| Cascade +20 ms | low-mid | 22.1 | 5.1 | 1.8 | 1.9 |
| Cascade +20 ms | low | 24.1 | 4.1 | 1.4 | 1.3 |

**Cascade +20 ms.** LAMoQ and Hybrid never request a track above low-mid in the ten runs, whereas Rate requests up-mid or
high for 39% of the session and reaches a sustainable track after the drop in only three of ten runs. The drop still
raises LAMoQ's RTT by about 30 ms (about 43 ms at the default base RTT) and triggers its RTT condition within one GOP. LAMoQ's negligible stall time therefore
reflects both its conservative track selection before the drop and its fast congestion response.

**Reference on Cascade +20 ms.** The Reference froze in all 13 runs (live-edge lag of about 63 s, above the 30 s
freeze limit), so no valid results exist and it is omitted from the paper's tables. It selects the high track at 7.5 Mb/s, as
its rule intends, but at about 21 ms RTT Prague's window stays at about 7 kB with about 24% CE-marked packets and delivers
only about 2.6 Mb/s on the 7.5 Mb/s link. Capacity-based selection therefore overloads the connection; the relay forwards far
more objects than the subscriber receives, most likely because unfinished GOP streams queued at the relay delay newer
objects (not traced at stream level). This mismatch between the link capacity and Prague's sending rate
does not occur at the default base RTT, where a similar window yields about 8 Mb/s.

| ABR | Stall (s) | VMAF | QoE | Share up-mid or high | Sustainable track: first object (s) |
|---|---|---|---|---|---|
| LAMoQ | 0.0±0.1 | 67.0±0.9 | 3.49±0.04 | 0.00 | 0.6 [0.5–0.6] |
| Rate | 46.9±11.7 | 62.7±2.7 | 1.21±0.60 | 0.39 | 24.5 [24.2–26.1] (3/10) |
| Hybrid | 0.1±0.1 | 66.1±1.1 | 3.45±0.05 | 0.00 | 0.6 [0.5–0.6] |

**Detection at higher RTT.** The relative threshold ($\rho = 1.5$) dominates the absolute one ($\delta = 2$ ms) above a
base RTT of 4 ms, so moderate capacity reductions may not trigger the RTT condition at 20 ms (Section A.4); severe ones
still do. Replacing the combined condition with the absolute threshold alone (ABS: ratio threshold disabled, $\delta = 2$ ms,
rate margin $k = 1.25$ retained) did not consistently improve QoE (mean ± 95% CI; "Brief Dips" without suffix is the
default base RTT of about 1 ms):

| Scenario | ABS only | LAMoQ (combined) | Runs ABS/LAMoQ |
|---|---|---|---|
| Brief Dips | 3.50±0.17 | 3.32±0.07 | 5/10 |
| Brief Dips +20 ms | 3.46±0.27 | 3.72±0.08 | 5/5 |
| Cascade +20 ms | 3.50±0.09 | 3.49±0.04 | 5/10 |

**Limitations.** In the evaluated higher-RTT scenario, CWND/RTT under application-limited delivery underestimates the
available capacity, limiting quality upgrades, and the relative RTT threshold reduces sensitivity to moderate capacity
reductions. Adaptive RTT thresholds are future work, as stated in the paper's conclusion.

---

## D. Rate-Margin Ablation

The rate margin $k$ is part of LAMoQ's RTT condition (Eq. (3) in the paper): an RTT rise alone does not necessarily mean
that the current track is unsustainable, for example when the track's own traffic raises the RTT. LAMoQ therefore
downgrades on an RTT rise only if the per-GOP estimate also shows insufficient headroom, $T_g < k R_\ell$. This part
compares LAMoQ with and without this margin; the paper summarizes the result in its discussion of design trade-offs.

**Key takeaways** (as in the paper):
- **Fewer unnecessary switches.** On Stable-tight, the margin reduces quality switches from 3.3 to 1.0 per minute and raises
  QoE from 3.89 to 4.18.
- **Higher QoE on four of five variable-capacity profiles** (Spike, Cascade, Brief Dips, Trace-Moderate); on Trace-Severe
  QoE is 0.07 lower with the margin.
- **Cost:** more stall time on Trace-Moderate (1.9 instead of 0.3 s).
- The ablation supports including the margin; it does not show that $k = 1.25$ is optimal (how $k$ was chosen: Part E.1).

The variant "LAMoQ without k" removes only the rate margin $k$ from the RTT condition; the thresholds, the throughput condition, and
the upgrade rule are unchanged:

- LAMoQ without k: $\kappa_{\mathrm{rtt}} = \left(\hat r_{t_g}/r_{\min} > \rho\right) \land \left(\hat r_{t_g} - r_{\min} > \delta\right)$
- LAMoQ: $\kappa_{\mathrm{rtt}} \land \left(T_g < k\,R_\ell\right)$ with $k = 1.25$, i.e. an RTT rise is ignored while the per-GOP
  CC estimate still shows at least $k$ times the current track's bitrate.

| Scenario | Variant | n | VMAF | Stall (s) | Lag (s) | QS (/min) | PR (%) | QoE |
|---|---|---|---|---|---|---|---|---|
| Spike | LAMoQ | 10 | 60.1 ± 1.5 | 6.7 ± 3.9 | 2.09 ± 0.77 | 6.7 ± 0.3 | 2.4 ± 0.7 | 2.37 ± 0.35 |
|  | LAMoQ without k | 10 | 59.3 ± 3.7 | 6.4 ± 2.9 | 2.24 ± 0.65 | 7.5 ± 1.0 | 2.2 ± 0.6 | 2.29 ± 0.19 |
| Cascade | LAMoQ | 10 | 72.9 ± 0.7 | 4.4 ± 0.7 | 1.20 ± 0.18 | 5.0 ± 0.2 | 2.7 ± 0.4 | 3.35 ± 0.06 |
|  | LAMoQ without k | 10 | 67.8 ± 1.7 | 6.5 ± 2.5 | 1.41 ± 0.36 | 5.8 ± 0.5 | 2.6 ± 0.7 | 3.07 ± 0.08 |
| Trace-Severe | LAMoQ | 25 | 56.7 ± 1.1 | 6.5 ± 0.9 | 1.61 ± 0.17 | 8.0 ± 0.3 | 3.9 ± 0.2 | 2.39 ± 0.06 |
|  | LAMoQ without k | 25 | 54.1 ± 0.6 | 5.3 ± 0.8 | 1.23 ± 0.16 | 7.6 ± 0.4 | 3.6 ± 0.3 | 2.46 ± 0.05 |
| Brief Dips | LAMoQ | 10 | 75.3 ± 1.5 | 2.1 ± 0.6 | 0.85 ± 0.13 | 7.7 ± 0.8 | 2.5 ± 0.5 | 3.32 ± 0.07 |
|  | LAMoQ without k | 10 | 71.4 ± 2.8 | 2.6 ± 0.8 | 0.96 ± 0.19 | 8.3 ± 0.9 | 2.5 ± 0.6 | 3.14 ± 0.16 |
| Trace-Moderate | LAMoQ | 25 | 68.9 ± 1.0 | 1.9 ± 1.1 | 0.73 ± 0.10 | 7.8 ± 0.3 | 1.1 ± 0.3 | 3.15 ± 0.09 |
|  | LAMoQ without k | 25 | 56.2 ± 1.0 | 0.3 ± 0.3 | 0.60 ± 0.05 | 9.1 ± 0.2 | 0.3 ± 0.1 | 2.81 ± 0.05 |
| Stable-tight | LAMoQ | 10 | 83.0 ± 0.5 | 0.0 ± 0.1 | 0.59 ± 0.01 | 1.0 ± 0.0 | 0.2 ± 0.0 | 4.18 ± 0.03 |
|  | LAMoQ without k | 5 | 78.5 ± 6.8 | 0.0 ± 0.0 | 0.55 ± 0.12 | 3.3 ± 4.3 | 0.1 ± 0.0 | 3.89 ± 0.48 |
| Stable-wide | LAMoQ | 10 | 85.8 ± 0.6 | 0.1 ± 0.2 | 0.60 ± 0.02 | 1.6 ± 0.2 | 0.2 ± 0.1 | 4.27 ± 0.06 |
|  | LAMoQ without k | 5 | 84.0 ± 2.5 | 0.7 ± 1.4 | 0.65 ± 0.13 | 2.5 ± 1.5 | 0.7 ± 1.1 | 4.12 ± 0.23 |
| Cascade +20 ms | LAMoQ | 10 | 67.0 ± 0.9 | 0.0 ± 0.1 | 0.54 ± 0.01 | 1.2 ± 0.0 | 0.1 ± 0.0 | 3.49 ± 0.04 |
|  | LAMoQ without k | 3 | 66.1 ± 6.2 | 0.1 ± 0.4 | 0.58 ± 0.04 | 1.2 ± 0.0 | 0.2 ± 0.3 | 3.44 ± 0.22 |

Mean ± 95% CI over runs, units as in B.1; LAMoQ without k has fewer runs on the stable profiles (5) and on Cascade +20 ms
(3), so its intervals there are wide. The rate margin suppresses RTT-based downgrades when the CC-derived rate
estimate indicates sufficient headroom for the current track: on Stable-tight LAMoQ without k switches 3.3
instead of 1.0 times per minute and reaches a QoE of 3.89 instead of 4.18. It raises QoE on Spike, Cascade, Brief Dips,
and Trace-Moderate, but adds stall on Trace-Moderate (0.3 → 1.9 s) and lowers QoE on Trace-Severe by 0.07. The ablation
supports including the margin; it does not show that $k = 1.25$ is optimal.

---

## E. Parameter Exploration

Experimental investigation of adaptation parameters and design alternatives that informed the development of LAMoQ.

### E.1 Parameter selection

The parameter values were informed by design considerations, short test runs during development, and offline analysis
of earlier runs. The absolute RTT threshold $\delta$ follows from the about 1 ms L4S queue target and two to three test
runs each on Spike, Cascade, and Brief Dips, carried out before the final evaluation and not included in the reported
results; the rate margin $k$ was selected by replaying the logged RTT and CWND of earlier LAMoQ runs offline and checking
which past downgrades the margin would have blocked. The
exploration in E.2 used the synthetic profiles and two segments from each trace set, while the offline replay used to
select $k$ also included the remaining trace segments. The final LAMoQ configuration uses the same parameter values in
all evaluation scenarios, and Cascade +20 ms was not used for any parameter choice.

Although parameter exploration and evaluation use overlapping network profiles, no scenario-specific parameter tuning
is performed. Validation on independent network profiles remains future work.

### E.2 Exploration on LAMoQ without k

The initial design exploration was conducted before the rate margin $k$ was introduced, on **LAMoQ without k**: the
final LAMoQ with all parameters as in the paper's Table II, but without the rate margin in the RTT condition (the variant
of Part D). Starting from this baseline, one parameter or adaptation mechanism was changed at a time. The baseline row
"LAMoQ without k" below uses the same runs as in Part D for Spike, Cascade, Brief Dips, and Stable-tight; for the trace
sets it covers only the two segments used here. Although all
nine modifications improved QoE on Brief Dips, most introduced additional stalls under severe capacity variations or
reduced QoE elsewhere. These observations motivated the introduction of the rate margin rather than further parameter
tuning. The exploration informed the development of LAMoQ but is not a sensitivity analysis of the final algorithm; a
systematic evaluation of parameter sensitivity for the final design remains future work.

Runs per variant and scenario (247 runs in total; trace sets use two segments, with five runs per segment for the
baseline and three for the variants):

| Variant | Spike | Cascade | Brief Dips | Trace-Mod. (2 seg.) | Trace-Sev. (2 seg.) | Stable-tight |
|---|---|---|---|---|---|---|
| LAMoQ without k (baseline) | 10 | 10 | 10 | 10 | 10 | 5 |
| δ = 5 ms | 5 | 5 | 5 | 6 | 6 | – |
| ρ = 1.2 | 5 | 5 | 5 | – | – | 5 |
| ρ = 2.0 | 5 | 5 | 4 | – | – | 5 |
| C = 6 | 5 | 5 | 5 | 6 | 6 | – |
| D = 3 | 5 | 5 | 5 | 6 | 6 | – |
| η = 0.85 | 5 | 5 | 5 | 6 | 6 | – |
| Multi-level upgrade | 5 | 5 | 5 | – | – | – |
| No warm-up | 5 | 5 | 5 | – | – | 5 |
| Start at high | 5 | – | 5 | – | – | – |

QoE (with lag penalty); for Spike and Cascade, stall (s) / QoE. Trace sets use two segments each; "–": not run.

| Variant | Spike | Cascade | Brief Dips | Trace-Mod. | Trace-Sev. | Stable-tight |
|---|---|---|---|---|---|---|
| LAMoQ without k (baseline) | 6.4 / 2.29 | 6.5 / 3.07 | 3.14 | 2.88 | 2.44 | 3.89 |
| δ = 5 ms | 7.4 / 2.36 | 17.8 / 2.90 | 3.41 | 2.80 | 2.26 | – |
| ρ = 1.2 | 6.2 / 2.17 | 5.1 / 3.10 | 3.23 | – | – | 3.70 |
| ρ = 2.0 | 8.5 / 2.29 | 4.9 / 3.03 | 3.37 | – | – | 3.96 |
| C = 6 | 7.1 / 2.22 | 6.7 / 2.95 | 3.33 | 2.59 | 2.39 | – |
| D = 3 | 11.9 / 1.85 | 8.1 / 3.13 | 3.23 | 2.66 | 2.26 | – |
| η = 0.85 | 6.1 / 2.26 | 5.8 / 3.09 | 3.20 | 2.75 | 2.40 | – |
| Multi-level upgrade | 10.4 / 1.93 | 7.7 / 3.24 | 3.19 | – | – | – |
| No warm-up | 11.1 / 2.18 | 6.8 / 3.03 | 3.41 | – | – | 3.58 |
| Start at high | 12.9 / 2.10 | – | 3.52 | – | – | – |

Compared with the baseline, seven of the nine changes (larger $\delta$ or $\rho$, shorter $C$ or $D$, multi-level upgrades, no warm-up, start on a high
track) add stall on Spike or Cascade; $\rho = 1.2$ and $\eta = 0.85$ reduce stall on both but lower QoE elsewhere
($\rho = 1.2$: Spike, Stable-tight) or gain little ($\eta = 0.85$).
