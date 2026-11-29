# LAMoQ — Extended Appendix

This document extends the appendix of the LAMoQ paper. It contains the detailed experimental setup, the transport
characterization behind the paper's motivation section, and the full evaluation results. All values come from the
experiments reported in the paper; no additional experiments were run for this document. The implementation, scripts,
and raw data are not part of this repository at this stage.

Notation follows the paper: quality tracks **low, low-mid, up-mid, high**; $\hat w$ smoothed congestion window (CWND),
$\hat r$ smoothed RTT, $T_g = 8\hat w/\hat r$ the CWND/RTT rate estimate at GOP $g$ and $\hat T_g$ its EWMA.
"QoE" always denotes the rescaled score defined in [Section D](#d-performance-metrics-and-qoe), including the live-edge lag penalty.

**Contents**
- [A. Additional Transport Characterization](#a-additional-transport-characterization)
- [B. Additional System Design Details](#b-additional-system-design-details)
- [C. Extended Experimental Setup](#c-extended-experimental-setup)
- [D. Performance Metrics and QoE](#d-performance-metrics-and-qoe)
- [E. Extended Evaluation Results](#e-extended-evaluation-results)
- [F. RTT Sensitivity](#f-rtt-sensitivity)
- [G. Rate-Margin Ablation](#g-rate-margin-ablation)
- [H. Parameter Exploration](#h-parameter-exploration)

---

## A. Additional Transport Characterization

The paper's motivation section compares the signals a relay can export (RTT and CWND/RTT) on an L4S path and on
conventional paths, using live MoQ traffic **without ABR** (a fixed track) and the same QUIC stack (picoquic) for all
congestion controllers (CCs).

### A.1 Setup

Publisher and relay run on one host; the subscriber is behind an HTB bottleneck with a 20 ms base RTT (10 ms one-way
delay; measured unloaded RTT 20.3–21.5 ms). Each case has three runs.

| Case | Media rate (Mb/s) | Capacity (Mb/s) | Duration (s) |
|---|---|---|---|
| S1 | 3.2 | 4 | 60 |
| S2 | >4 | 4 | 60 |
| S3 | 3.2 | 10→2→10 | 90 |
| S4 | >4 | 4→1→4 | 90 |

| Parameter | Configuration |
|---|---|
| *Network and media* | |
| Base RTT | 20 ms |
| Bottleneck | HTB |
| DualPI2 | L4S step: 1 ms; classic target: 15 ms |
| FQ-CoDel | Target: 5 ms; ECN enabled |
| FIFO | pfifo_fast |
| Frame rate / GOP | 25 fps / 1 s |
| Nominal bitrate | 2.9 Mb/s |
| Media rate | 3.2 Mb/s (including framing) |
| Dynamic phases | 30 s each |
| *Measurement and analysis* | |
| Warm-up | 5 s |
| Queueing delay | Smoothed RTT minus per-run minimum RTT |
| RTT sampling | Last smoothed RTT per 1 s interval (one GOP) |
| RTT baseline | Minimum of last 10 samples, including current |
| Rate sampling | Median per 1 s interval |
| Rate smoothing | EWMA (\alpha=0.3) |
| Missing samples | Last observed value (rate signals) |
| Response threshold | 1.25× reduced capacity |
| Response window | 25 s after capacity drop |

The 2.9 Mb/s track carries about 3.2 Mb/s of payload including MoQ framing (unique stream bytes sent by the relay). On the
steady 4 Mb/s link (S1) this is application-limited for the conventional CCs, which send the full 3.2 Mb/s, but not for
Prague, which sends about 2.95 Mb/s; the application-limited reference case is therefore the 10 Mb/s phase of S3 before
the capacity drop.

**Configurations.** *Primary:* Prague over DualPI2 (L4S queue); CUBIC, BBRv1, and BBRv3 over FQ-CoDel with ECN.
*Diagnostic:* the same conventional CCs over FIFO (`pfifo_fast`), over DualPI2's Classic queue, and over DualPI2's L4S
queue (L-queue diagnostic, see A.2).

### A.2 ECN configurations

The QUIC stack assigns ECT(0) to CUBIC, BBRv1, and BBRv3, but our imquic extension marks all packets ECT(1). FQ-CoDel
marks both codepoints alike (a rerun with ECT(0) changed the median delay by approximately 1 ms or less), and FIFO does
not mark. Over DualPI2, ECT(1) places the conventional CCs in the L4S queue; these runs are kept as **L-queue
diagnostics**. As the conventional control, the CCs were rerun with ECT(0), which DualPI2 classifies into its Classic queue
(all packets verified in the Classic queue).

### A.3 Queueing delay and RTT

Queueing delay is the smoothed RTT minus the run's minimum RTT (an RTT-derived estimate). Low delay comes from the L4S
queue together with an ECN-responsive CC: DualPI2's Classic queue behaves like FQ-CoDel, whereas CUBIC and BBRv3 in the
L4S queue reach about 1 ms; BBRv1, which largely ignores ECN, does not. After the drop from 10 to 2 Mb/s, the median RTT
rises by 3 ms with Prague, 15–210 ms over FQ-CoDel, 10–15 ms in DualPI2's Classic queue, and 38–440 ms over FIFO.

Values: median (P95) RTT-derived queueing delay in ms, mean of per-run values over three runs; flags/min at the 2 ms
absolute threshold on the steady link (S1). App.-lim.: S3 before the drop; Net.-lim.: S2; L-diag.: L-queue diagnostic.

| CC | Queue | App.-lim. | Net.-lim. | Flags/min |
|---|---|---|---|---|
| Prague | L4S | 0.6 (1.0) | 0.9 (1.6) | 0.4 |
| CUBIC | FQ-CoDel | 5.5 (7.2) | 10.6 (15.0) | 40.0 |
| BBRv1 | FQ-CoDel | 5.2 (6.3) | 17.5 (20.7) | 31.4 |
| BBRv3 | FQ-CoDel | 5.2 (6.5) | 7.2 (10.1) | 26.8 |
| CUBIC | Classic | 5.2 (6.4) | 13.9 (26.7) | 42.5 |
| BBRv1 | Classic | 3.3 (4.1) | 16.3 (20.0) | 26.8 |
| BBRv3 | Classic | 5.5 (6.7) | 9.8 (22.5) | 26.8 |
| CUBIC | L-diag. | 0.5 (1.7) | 1.2 (1.9) | 0.7 |
| BBRv1 | L-diag. | 1.1 (1.6) | 16.7 (20.1) | 27.5 |
| BBRv3 | L-diag. | 0.5 (3.9) | 0.8 (5.6) | 12.9 |
| CUBIC | FIFO | 5.3 (6.6) | 362 (2879) | 43.2 |
| BBRv1 | FIFO | 3.1 (5.2) | 19.8 (22.9) | 41.1 |
| BBRv3 | FIFO | 5.2 (6.6) | 22.5 (25.1) | 26.8 |

### A.4 RTT-based congestion detection

The detector uses one RTT sample per second (the GOP duration) and flags a sample that exceeds the minimum of the last 10
samples, including the current one. The rules are replayed offline on the recorded RTT and CWND (no closed loop):
an absolute rise of 2 ms (ABS), a ratio of 1.5 (REL), both (AND, LAMoQ's RTT condition), AND with the throughput veto
($k=1.25$), and LAMoQ's complete downgrade trigger, which adds the throughput-shortfall rule. The relative term dominates
above a base RTT of $\delta/(\rho-1)=4$ ms, so at 20 ms the RTT condition requires a 10 ms rise; a moderate reduction
(10→2 Mb/s) does not produce it on the L4S path, and LAMoQ then detects the drop through its throughput rule.
In this offline replay ABS is the bare absolute-threshold detector, without the rate margin $k$; the closed-loop ABS
variant of Section F keeps $k$. "Drop detected": runs in which the rule fires within 10 s of the drop, with the mean
latency (1 s resolution); flags/min: flagged samples per minute on the steady link S1.

| Rule | Prague (L4S): drop detected | Prague (L4S): flags/min | CCs over FQ-CoDel: drop detected | CCs over FQ-CoDel: flags/min |
|---|---|---|---|---|
| ABS (2 ms) | 3/3, 1 s | 0.4 | 9/9, 1 s | 26.8–40.0 |
| ABS (5 ms) | 0/3 | 0 | 9/9, 1 s | 6–14 |
| REL (1.5) | 0/3 | 0 | 9/9, 1 s | 0–0.4 |
| AND | 0/3 | 0 | 9/9, 1 s | 0–0.4 |
| AND + veto | 0/3 | 0 | 9/9, 1 s | 0 |
| LAMoQ | 3/3, 6.7 s | 3.6 | 9/9, 1 s | 0 |

### A.5 Rate signals

CWND/RTT ($8\cdot$CWND/smoothed RTT) and BBR's bottleneck-bandwidth estimate (BtlBw) are both in Mb/s and smoothed
identically, but they are different quantities. Under application-limited delivery CWND/RTT reflects the window rather
than the link (Prague 7.1 Mb/s, conventional CCs 13–32 Mb/s on a 10 Mb/s link), whereas BtlBw is close to capacity; under
network-limited delivery BtlBw matches the 4 Mb/s capacity. After the drop, the per-GOP CWND/RTT of every CC falls below
the threshold within about 1 s; the smoothed response times below mostly reflect smoothing and the pre-drop level.
BBR's pacing rate follows BtlBw (4.0–4.1 Mb/s under network-limited delivery). Sampling at GOP boundaries, as in LAMoQ,
changes the response times by at most 1 s.

Values in Mb/s: phase medians, mean of three runs. Response: time in seconds after the drop until the smoothed signal
falls below 1.25 times the reduced capacity (2.5 Mb/s), mean over the runs that respond within 25 s, with the number of
responding runs; NR: no run responds within 25 s.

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
| BBRv3 BtlBw | FQ-CoDel | 9.6 | 4.2 | NR (0/3) |
| BBRv3 BtlBw | Classic | 9.9 | 4.1 | 8.3 (3/3) |
| BBRv3 BtlBw | L-diag. | 6.2 | 4.1 | 7.3 (3/3) |
| BBRv3 BtlBw | FIFO | 9.4 | 4.1 | 14.6 (3/3) |

### A.6 Prague's link utilization

Under network-limited delivery Prague sends 2.99 Mb/s of QUIC packets (2.94 Mb/s payload) on the 4 Mb/s link: 75% in
QUIC bytes and 77% including UDP/IP/Ethernet headers (BBR: 99%). Its window is fully used, 20% of its packets are
CE-marked, and at most one packet was lost per run with no payload retransmitted. Varying the traffic (MoQ or a bulk
download) and DualPI2's L4S step threshold:

| Traffic | Step (ms) | Util. (%) | CE (%) | CWND (kB) | P95 delay (ms) | Flags/min |
|---|---|---|---|---|---|---|
| MoQ | 1 | 75 | 20 | 7.7 | 1.6 | 0.4 |
| Bulk | 1 | 78 | 21 | 7.9 | 1.4 | 0.0 |
| MoQ | 5 | 82 | 9 | 8.9 | 4.0 | 15.0 |
| Bulk | 5 | 84 | 8 | 9.0 | 4.0 | 14.1 |

Bulk traffic adds 3 points and the larger threshold 7 points, at the cost of more RTT variation. Even then, Prague's
CWND (9 kB) stays below the path bandwidth-delay product (≈10 kB of QUIC bytes at 20.5 ms, about 7 packets). The cause
of the remaining under-utilization was not identified.

![Transport characterization](figures/transport_characterization.png)

*Transport signals without ABR (20 ms base RTT): (a) RTT-derived queueing delay, (b) RTT and (c) smoothed rate signal
around a 10→2→10 Mb/s capacity change (median-response run per configuration).*

---

## B. Additional System Design Details

### B.1 Telemetry report format and overhead

Each GOP is one MoQ group with a single subgroup, and each frame is one object. At each GOP boundary the relay sends one
telemetry sample $s_g$ as a JSON message of 229–232 bytes in one QUIC datagram on a session-level telemetry track. Only
three fields drive decisions: $\hat w$ (bytes), $\hat r$ (µs), and the slow-start flag $ss$. The other fields are logged
only: sequence number, relay timestamp, pacing rate, the CC's bandwidth estimate, an app-limited flag, and ECN CE/ECT(1)
counts since the last report. At about one report per second (1.0–1.2 reports/s measured) this costs about 2 kbit/s, 0.4%
of the lowest track; a binary encoding of the three decision fields would need about 20 bytes.

### B.2 CWND and RTT smoothing

The relay's Prague implementation keeps $\hat w_t = \alpha_w w_t + (1-\alpha_w)\hat w_{t-1}$ ($\alpha_w = 1/8$),
updated on the first acknowledgment after each smoothed RTT; it is used only for reporting and does not change Prague.
The RTT is QUIC's smoothed RTT ($\alpha_r = 1/8$) without further smoothing. The subscriber computes $T_g = 8\hat w/\hat r$
and $\hat T_g = \alpha_T T_g + (1-\alpha_T)\hat T_{g-1}$ with $\alpha_T = 0.3$.

### B.3 Startup warm-up and CWND convergence check

Every session starts on low, ignores the first sample, and defers adaptation until $\hat w$ has converged and the CC has
left slow start. The convergence check (Algorithm 2 in the paper) runs at each GOP boundary until $\hat w$ has
converged and then always returns true:

```
Input: w_hat(t_g), GOP index g          State: conv = false, c_calm = 0, w_prev = undefined
if conv: return conv
if w_prev defined:
    dw = |w_hat(t_g) - w_prev| / w_prev
    c_calm = c_calm + 1 if dw < tau else 0          # calm GOP
w_prev = w_hat(t_g)
if g >= G_max or (g >= G_min and c_calm >= S): conv = true
return conv
```

with $G_{\min}=3$, $G_{\max}=10$, $S=2$, $\tau=15\%$. Leaving slow start does not imply convergence, so the decision
algorithm also requires $\neg ss$; decisions pause again only if the CC re-enters slow start. In the evaluation the
warm-up lasts 4–9 GOPs.

### B.4 Track switching and state resets

Each decision moves at most one level. A switch is one SUBSCRIBE (Largest Object filter) whose track name carries the
request ID of the old subscription; the relay accepts the new subscription and ends the old one. This is a relay-side
convention, not part of the MoQ Transport specification: in MOQT draft-19, which the experiments negotiate, requests are carried
on bidirectional request streams that begin with a request message such as SUBSCRIBE, UNSUBSCRIBE is not among these
messages, and "implementations cancel a request by abruptly terminating any directions of the stream that are still
open, using RESET_STREAM for a direction they are sending and STOP_SENDING for a direction they are receiving"
(draft-ietf-moq-transport-19, Sec. 3.3.3).
On a switch, $\hat T$, the RTT history $\mathcal R$, and the counters $c_{tp}$ and $c_{stab}$ restart; a downgrade sets the
cool-down $C$; the warm-up is not repeated.

### B.5 Parameters

| Stage | Symbol | Meaning | Value |
|---|---|---|---|
| Relay | $\alpha_w$ | EWMA weight of $\hat w$ (per RTT) | 1/8 |
| | $\alpha_r$ | smoothed-RTT weight (QUIC) | 1/8 |
| Warm-up | $G_{\min}, G_{\max}$ | min./max. length (GOPs) | 3, 10 |
| | $S, \tau$ | calm GOPs needed; max. $\hat w$ change | 2, 15% |
| Downgrade | $\alpha_T$ | EWMA weight of $\hat T$ | 0.3 |
| | $W$ | GOPs for $r_{\min}$ | 10 |
| | $\rho, \delta$ | RTT ratio; RTT rise | 1.5, 2 ms |
| | $k$ | rate margin (veto) of the RTT condition | 1.25 |
| | $\theta$ | shortfall factor (2 GOPs) | 0.9 |
| Upgrade | $D, C$ | calm GOPs; cool-down (GOPs) | 6, 12 |
| | $\eta$ | throughput safety factor | 0.7 |

These values were set empirically; they were not systematically optimized (see Section H, Parameter Exploration).

---

## C. Extended Experimental Setup

**Implementation.** MoQ Transport via imquic (development snapshot 0.0.2/alpha, MOQT drafts 16–19; the experiments
negotiate draft-19) over picoquic with Prague CC for L4S. The publisher, relay, and subscriber were extended for LAMoQ
signalling and adaptation.

**Testbed.** Mininet on a single host: publisher and relay on one host, the subscriber behind an HTB-shaped
relay–subscriber link with a DualPI2 queue. The base RTT is about 1 ms; Cascade is also run with 20 ms additional base
RTT (Section F).

**Video.** FFmpeg/libx264 (H.264/AVC), real time at 25 fps, 1 s GOPs (25 frames, no scene-cut keyframes). Four tracks:

| Track | Resolution | Nominal bitrate |
|---|---|---|
| low | 360p | 450 kbit/s |
| low-mid | 480p | 1150 kbit/s |
| up-mid | 720p | 2850 kbit/s |
| high | 1080p | 5850 kbit/s |

The implementation converts the configured bitrate values to bit/s with a factor of 1024, so up-mid, configured as 2850,
corresponds to about 2.92 Mb/s internally (low 0.46, low-mid 1.18, high 5.99 Mb/s). A track is *sustainable* if its
nominal bitrate does not exceed the capacity. The delivered media rate exceeds the nominal bitrate by the MoQ framing
(e.g., about 3.2 Mb/s for up-mid, Section A.1).

**Network profiles.**

| Category | Profile | Capacity (Mb/s) | Duration |
|---|---|---|---|
| Severe | Spike | 7.5 → 0.7 (at 20 s) → 4.0 (at 40 s) | 60 s |
| | Cascade | 7.5 → 4.0 → 0.7 → 4.0 → 7.5, 30 s each | 150 s |
| | Trace-Severe | 5G dataset, five 120 s segments | 120 s |
| Moderate | Brief Dips | 7.5 with 0.5 s dips to 2.9, 1.3, 2.9, 1.3 (at 20, 40, 60, 80 s) | 100 s |
| | Trace-Moderate | 4G dataset, five 120 s segments | 120 s |
| Stable | Stable-tight | 4.45 constant | 120 s |
| | Stable-wide | 15 constant | 120 s |
| Supplementary | Cascade +20 ms | Cascade with 20 ms additional base RTT | 150 s |

**Traces.** Trace-Severe uses the 5G dataset of D. Raca, D. Leahy, C. J. Sreenan, and J. J. Quinlan, "Beyond Throughput,
The Next Generation: A 5G Dataset with Channel and Context Metrics," *Proc. ACM MMSys*, 2020, pp. 303–308,
doi:[10.1145/3339825.3394938](https://doi.org/10.1145/3339825.3394938) (University College Cork; driving downloads).
Trace-Moderate uses the 4G/LTE logs of J. van der Hooft, S. Petrangeli, T. Wauters, R. Huysegems, P. Rondao Alface,
T. Bostoen, and F. De Turck, "HTTP/2-Based Adaptive Streaming of HEVC Video Over 4G/LTE Networks," *IEEE Communications
Letters*, vol. 20, no. 11, pp. 2177–2180, 2016, doi:[10.1109/LCOMM.2016.2601087](https://doi.org/10.1109/LCOMM.2016.2601087)
(Ghent University; vehicular logs). From each dataset, five 120 s windows at 1 s resolution from different logs, chosen at random among windows
with a coefficient of variation of at least 0.25 before any ABR was run; each window is scaled to a median of 4 Mb/s and
clamped to 0.2–10 Mb/s (per-segment statistics in Section E.2).

**Runs.** 10 runs per synthetic profile and ABR; 25 per trace set (5 segments × 5 runs). Repetitions on the same segment
share the network condition, so each trace set covers five conditions.

**Replaced runs.** A run was repeated, for every ABR, if the player froze: live-edge lag above 30 s, or more than 10 s of
video missing that stalls do not explain (GOPs within the evaluation horizon without any decoded frame while the player
reported playback). Three of the 523 runs reported here were repeated under this rule, all of baselines and none of
LAMoQ: Rate on Stable-tight (19 GOPs without decoded frames, 2.3 s of stall), Hybrid on Stable-tight (61 GOPs, 4.3 s),
and the Reference on Spike (20 GOPs, no stall). In all kept runs of these configurations, missing GOPs are covered by
stalls. The original runs are kept. Had they been retained, the QoE score would have been 4.08 instead of 4.14 for Rate
and 3.95 instead of 4.16 for Hybrid on Stable-tight, and 2.76 instead of 3.01 for the Reference on Spike.

**Playback model.** A headless player tracks buffer occupancy, stalls, and live-edge lag every 250 ms. After an initial
buffer of 500 ms it records the live-edge lag as its baseline and plays at 1.05× (0.95×) when the lag is more than 100 ms
above (below) the baseline. If the lag exceeds the baseline by more than 3 s, it moves the playhead forward to the
baseline distance, keeping a 500 ms buffer; the skipped content is not counted as a stall.

**ABRs.** LAMoQ, Rate, and Hybrid share the main adaptation mechanisms (one-level switching, startup warm-up, cool-down,
and decisions at GOP granularity) but differ in their estimation signals and congestion-detection conditions. The
Reference follows a separate capacity-aware selection rule.
- **LAMoQ:** relay CC telemetry ($T_g$, $\hat r$), RTT condition with rate margin $k$, throughput-shortfall rule.
- **Rate:** receiver-side estimate from per-object transfer times (measured from the first received byte), median per
  GOP, EWMA with $\alpha_T = 0.3$; decisions when a new GOP begins; throughput-shortfall downgrade only (no RTT signal).
- **Hybrid:** LAMoQ's rules (including the RTT condition and the rate margin) with a blended per-GOP estimate, in the
  spirit of BANDIT's hybrid estimator (only its estimator is reused):
  $T^{\mathrm{hyb}}_g = w_{cc}\,T_g + (1-w_{cc})\,T^{\mathrm{recv}}_g$ with
  $w_{cc} = \min(0.9,\ \max(0.1,\ 0.7 + 0.2\,(1 - \mathrm{CV}_{\mathrm{rtt}})))$, where $\mathrm{CV}_{\mathrm{rtt}}$ is
  the coefficient of variation of the relay RTT over the last (up to) 10 reports and $T^{\mathrm{recv}}_g$ is Rate's latest
  per-GOP receiver estimate ($T_g$ if none exists yet). No loss term is used (the relay exports no loss fraction). The
  blended value then enters the same EWMA ($\alpha_T = 0.3$) and rules as LAMoQ.
- **Reference:** follows the scheduled capacity and selects the highest track whose nominal bitrate fits the capacity with a
  10% margin, switching across several levels if needed; it ignores CC signals and is a benchmark, not an upper bound on
  QoE (it stalls on Brief Dips, where it is omitted). It was not run on Cascade +20 ms.

---

## D. Performance Metrics and QoE

- **Stall time:** total time the player is stalled (buffer empty), within the nominal session duration $T$.
- **Live-edge lag:** delay between the live edge and the frame being played; $\bar L$ is its mean over the session.
- **Quality switches:** *activated* switches per minute, i.e. switches whose first object of the new track arrived.
  Decisions superseded before activation are not counted. Track shares refer to the *requested* track; upgrade counts
  refer to decisions.
- **Playback-rate deviation:** mean $|1-r|$ over the player samples ($r$ = playback rate).
- **VMAF:** computed on all **decoded** frames, upscaled to the source resolution, including frames later skipped by a
  resynchronization (the skipped duration is not logged). Per-GOP scores are averaged per frame.

**Fixed-horizon QoE.** Each run is evaluated over the nominal duration $T$ (Spike 60 s, Cascade 150 s, Brief Dips
100 s, stable profiles and traces 120 s), counted from the first ABR metrics record of the run (the first GOP report after the subscription):

$$Q_{\mathrm{raw}} = \bar V - b\,\frac{T_{\mathrm{stall}}}{T} - c\,\overline{|1-r|} - S - g\,\bar L, \qquad \mathrm{QoE} = 1 + \frac{4\,Q_{\mathrm{raw}}}{100}$$

- $\bar V$: sum of per-GOP VMAF divided by the nominal number of GOPs; GOPs without decoded frames contribute zero.
- $S$: sum of absolute VMAF changes between consecutive GOPs with valid scores, divided by the nominal number of GOPs.
- $b = 100$, $c = 54.2$ (mean VMAF of the 360p track, 54.216), $g = 2$ (one second of mean lag costs as much as 2% of
  stalled time).
- QoE is computed per run and then averaged; 95% confidence intervals use the t-distribution. The rescaled score is
  **not bounded** to [1, 5] (it is negative for some Rate runs on Trace-Severe) and is not a subjective MOS.

---

## E. Extended Evaluation Results

### E.1 Full results

Mean ± 95% CI over runs (t-distribution); VMAF and QoE are dimensionless, stall and lag in seconds, switches are
activated switches per minute, rate dev. is the playback-rate deviation in %. For the trace sets, the interval is a
descriptive run-level interval over 25 runs on five segments (five conditions, Section E.2). The ablation variant is
reported in Section G.

| Scenario | ABR | n | VMAF | Stall (s) | Lag (s) | Sw/min | Rate dev. | QoE |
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

![Stall vs VMAF](figures/stall_vmaf.png)

*Stall time vs. VMAF across severe, moderate, and stable scenarios (mean ± 95% CI; colour: ABR, marker: profile; Reference hollow). The x-axis is symmetric-logarithmic (linear below 1 s). Up and to the left is better. Reference is omitted for Brief Dips and unavailable for Cascade +20 ms.*

### E.2 Trace segments

Capacity statistics (Mb/s; seconds below the lowest track) and mean QoE of five runs per segment. The sign of the
LAMoQ–Rate QoE difference is the same on all five segments of each set: LAMoQ is higher on every Trace-Severe segment,
Rate on every Trace-Moderate segment.

| Trace | Segment | Mean capacity | Std | Seconds < 0.46 Mb/s | QoE LAMoQ | QoE Rate |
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

### E.3 Severe scenarios: response, sustainable track, and recovery

![Cascade run 10](figures/cascade_run10.png)

*Cascade, run 10 (median QoE for LAMoQ and Rate): (a) capacity and requested quality (360p–1080p at their nominal bitrates);
(b) throughput estimates: per-GOP values (LAMoQ $T_g$: dots; Rate: squares) and their EWMAs; (c) relay-reported RTT with adaptation
events, annotated with each ABR's first downgrade decision after the drop (LAMoQ +0.2 s, Rate +14 s); red markers are upgrades that
were reversed; (d) playback stalls. Shaded: 0.7 Mb/s phase.*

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
condition or the throughput-shortfall rule.

**Trial upgrades.** While LAMoQ is on the low track, delivery is application-limited and $T_g$ overestimates the capacity,
so it attempts one-level upgrades that the downgrade rule reverses: on average 2.1 reversed upgrades (within 3 s) per
Cascade run, 4.6 per Trace-Severe run, 2.6 per Trace-Moderate run, and none on the stable profiles. After the capacity
recovers, the 12-GOP cool-down delays the return to up-mid by about 12 s.

### E.4 Moderate scenarios

![Brief Dips](figures/briefdips_run.png)

*Brief Dips, median-QoE runs (LAMoQ run 10, Rate run 4); panels as above. In this run each dip triggers at least one
RTT-based downgrade of LAMoQ, which returns to high 11–31 s later; Rate does not react to the dips.*

Short dips raise the RTT enough to trigger a downgrade, and the conservative upgrade path (six stable GOPs, 12-GOP
cool-down) keeps LAMoQ below the sustainable track for many seconds; Rate does not downgrade in response to the evaluated 0.5 s dips.
LAMoQ therefore stalls and lags less than Rate but loses 6–13 VMAF points and has a lower QoE.

### E.5 Stable scenarios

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

## F. RTT Sensitivity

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
raises LAMoQ's RTT by about 20 ms and triggers its RTT condition within one GOP. LAMoQ's negligible stall time therefore
reflects both its conservative track selection before the drop and its fast congestion response.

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
reductions. A
scale-aware RTT threshold is future work.

---

## G. Rate-Margin Ablation

LAMoQ-NoVeto removes only the rate margin $k$ from the RTT condition; the thresholds, the throughput-shortfall rule, and
the upgrade rule are unchanged:

- LAMoQ-NoVeto: $\kappa_{\mathrm{rtt}} = \left(\hat r_{t_g}/r_{\min} > \rho\right) \land \left(\hat r_{t_g} - r_{\min} > \delta\right)$
- LAMoQ: $\kappa_{\mathrm{rtt}} \land \left(T_g < k\,R_\ell\right)$ with $k = 1.25$, i.e. an RTT rise is ignored while the per-GOP
  CC estimate still shows at least $k$ times the current track's bitrate.

| Scenario | Variant | n | VMAF | Stall (s) | Lag (s) | Switches/min | Rate dev. (%) | QoE |
|---|---|---|---|---|---|---|---|---|
| Spike | LAMoQ | 10 | 60.1 ± 1.5 | 6.7 ± 3.9 | 2.09 ± 0.77 | 6.7 ± 0.3 | 2.4 ± 0.7 | 2.37 ± 0.35 |
|  | LAMoQ-NoVeto | 10 | 59.3 ± 3.7 | 6.4 ± 2.9 | 2.24 ± 0.65 | 7.5 ± 1.0 | 2.2 ± 0.6 | 2.29 ± 0.19 |
| Cascade | LAMoQ | 10 | 72.9 ± 0.7 | 4.4 ± 0.7 | 1.20 ± 0.18 | 5.0 ± 0.2 | 2.7 ± 0.4 | 3.35 ± 0.06 |
|  | LAMoQ-NoVeto | 10 | 67.8 ± 1.7 | 6.5 ± 2.5 | 1.41 ± 0.36 | 5.8 ± 0.5 | 2.6 ± 0.7 | 3.07 ± 0.08 |
| Trace-Severe | LAMoQ | 25 | 56.7 ± 1.1 | 6.5 ± 0.9 | 1.61 ± 0.17 | 8.0 ± 0.3 | 3.9 ± 0.2 | 2.39 ± 0.06 |
|  | LAMoQ-NoVeto | 25 | 54.1 ± 0.6 | 5.3 ± 0.8 | 1.23 ± 0.16 | 7.6 ± 0.4 | 3.6 ± 0.3 | 2.46 ± 0.05 |
| Brief Dips | LAMoQ | 10 | 75.3 ± 1.5 | 2.1 ± 0.6 | 0.85 ± 0.13 | 7.7 ± 0.8 | 2.5 ± 0.5 | 3.32 ± 0.07 |
|  | LAMoQ-NoVeto | 10 | 71.4 ± 2.8 | 2.6 ± 0.8 | 0.96 ± 0.19 | 8.3 ± 0.9 | 2.5 ± 0.6 | 3.14 ± 0.16 |
| Trace-Moderate | LAMoQ | 25 | 68.9 ± 1.0 | 1.9 ± 1.1 | 0.73 ± 0.10 | 7.8 ± 0.3 | 1.1 ± 0.3 | 3.15 ± 0.09 |
|  | LAMoQ-NoVeto | 25 | 56.2 ± 1.0 | 0.3 ± 0.3 | 0.60 ± 0.05 | 9.1 ± 0.2 | 0.3 ± 0.1 | 2.81 ± 0.05 |
| Stable-tight | LAMoQ | 10 | 83.0 ± 0.5 | 0.0 ± 0.1 | 0.59 ± 0.01 | 1.0 ± 0.0 | 0.2 ± 0.0 | 4.18 ± 0.03 |
|  | LAMoQ-NoVeto | 5 | 78.5 ± 6.8 | 0.0 ± 0.0 | 0.55 ± 0.12 | 3.3 ± 4.3 | 0.1 ± 0.0 | 3.89 ± 0.48 |
| Stable-wide | LAMoQ | 10 | 85.8 ± 0.6 | 0.1 ± 0.2 | 0.60 ± 0.02 | 1.6 ± 0.2 | 0.2 ± 0.1 | 4.27 ± 0.06 |
|  | LAMoQ-NoVeto | 5 | 84.0 ± 2.5 | 0.7 ± 1.4 | 0.65 ± 0.13 | 2.5 ± 1.5 | 0.7 ± 1.1 | 4.12 ± 0.23 |
| Cascade +20 ms | LAMoQ | 10 | 67.0 ± 0.9 | 0.0 ± 0.1 | 0.54 ± 0.01 | 1.2 ± 0.0 | 0.1 ± 0.0 | 3.49 ± 0.04 |
|  | LAMoQ-NoVeto | 3 | 66.1 ± 6.2 | 0.1 ± 0.4 | 0.58 ± 0.04 | 1.2 ± 0.0 | 0.2 ± 0.3 | 3.44 ± 0.22 |

Mean ± 95% CI over runs, units as in E.1. The rate margin suppresses RTT-based downgrades when the CC-derived rate
estimate indicates sufficient headroom for the current track: on Stable-tight LAMoQ-NoVeto switches 3.3
instead of 1.0 times per minute and reaches a QoE of 3.89 instead of 4.18. It raises QoE on Spike, Cascade, Brief Dips,
and Trace-Moderate, but adds stall on Trace-Moderate (0.3 → 1.9 s) and lowers QoE on Trace-Severe by 0.07. The ablation
supports including the margin; it does not show that $k = 1.25$ is optimal.

---

## H. Parameter Exploration

Experimental investigation of adaptation parameters and design alternatives that informed the development of LAMoQ.


The initial design exploration was conducted before the rate margin $k$ was introduced. Parameters and selected
adaptation mechanisms were varied individually on the earlier LAMoQ variant (equivalent to LAMoQ-NoVeto). Although all
nine modifications improved QoE on Brief Dips, most introduced additional stalls under severe capacity variations or
reduced QoE elsewhere. These observations motivated the introduction of the rate margin rather than further parameter
tuning. The exploration informed the development of LAMoQ but is not a sensitivity analysis of the final algorithm; a
systematic evaluation of parameter sensitivity for the final design remains future work.

Runs per variant and scenario (247 runs in total; trace sets use two segments, with five runs per segment for the
default and three for the variants):

| Variant | Spike | Cascade | Brief Dips | Trace-Mod. (2 seg.) | Trace-Sev. (2 seg.) | Stable-tight |
|---|---|---|---|---|---|---|
| Default | 10 | 10 | 10 | 10 | 10 | 5 |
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
| Default | 6.4 / 2.29 | 6.5 / 3.07 | 3.14 | 2.88 | 2.44 | 3.89 |
| δ = 5 ms | 7.4 / 2.36 | 17.8 / 2.90 | 3.41 | 2.80 | 2.26 | – |
| ρ = 1.2 | 6.2 / 2.17 | 5.1 / 3.10 | 3.23 | – | – | 3.70 |
| ρ = 2.0 | 8.5 / 2.29 | 4.9 / 3.03 | 3.37 | – | – | 3.96 |
| C = 6 | 7.1 / 2.22 | 6.7 / 2.95 | 3.33 | 2.59 | 2.39 | – |
| D = 3 | 11.9 / 1.85 | 8.1 / 3.13 | 3.23 | 2.66 | 2.26 | – |
| η = 0.85 | 6.1 / 2.26 | 5.8 / 3.09 | 3.20 | 2.75 | 2.40 | – |
| Multi-level upgrade | 10.4 / 1.93 | 7.7 / 3.24 | 3.19 | – | – | – |
| No warm-up | 11.1 / 2.18 | 6.8 / 3.03 | 3.41 | – | – | 3.58 |
| Start at high | 12.9 / 2.10 | – | 3.52 | – | – | – |

Seven of the nine changes (larger $\delta$ or $\rho$, shorter $C$ or $D$, multi-level upgrades, no warm-up, start on a high
track) add stall on Spike or Cascade; $\rho = 1.2$ and $\eta = 0.85$ reduce stall on both but lower QoE elsewhere
($\rho = 1.2$: Spike, Stable-tight) or gain little ($\eta = 0.85$).
