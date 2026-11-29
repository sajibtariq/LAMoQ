# LAMoQ: L4S-Aware Adaptive Bitrate Streaming for Media over QUIC

LAMoQ is an adaptive bitrate (ABR) approach for low-latency live streaming over Media over QUIC (MoQ). A MoQ relay
exports the congestion-control (CC) state of each subscriber connection, and the subscriber selects the video track
from it, on paths with L4S (Low Latency, Low Loss, Scalable throughput) support.

This repository contains documentation only: an overview and an [extended appendix](EXTENDED_APPENDIX.md) with the
detailed setup and results of the paper. The implementation, experiment scripts, and data are **not** included at this
stage, so this repository is not a reproducibility artifact.

## Motivation

Live streaming with low latency keeps only a small playback buffer, so the ABR has to detect congestion early. Receiver-side
ABR measures throughput from received media, which is delayed when the capacity collapses. On an L4S path, the
sender's CC (Prague over DualPI2) keeps the queueing delay at about 1 ms, so the RTT and the CC window are low-noise
signals that a relay already holds. LAMoQ asks whether these signals, with a few simple rules, are good enough for ABR.

## Approach

![LAMoQ system overview](figures/system_overview.jpg)

- **Relay:** at each GOP boundary, sends the smoothed CWND $\hat w$ and smoothed RTT $\hat r$ of the subscriber's QUIC
  connection as one QUIC datagram (about 230 bytes per GOP, about 2 kbit/s).
- **Subscriber:** estimates $T_g = 8\hat w/\hat r$ and its EWMA, and decides once per GOP:
  - **downgrade** immediately when the RTT rises above its recent minimum by a ratio and an absolute margin (unless the
    CC estimate still covers the current track with a rate margin $k$), or when the smoothed estimate falls short of the
    current track for two GOPs;
  - **upgrade** by one level only after several calm GOPs, an expired cool-down, and sufficient estimated headroom.
- No probe traffic and no change to the CC or the AQM; tracks follow the MoQ object model (one group per GOP).

## Contributions

1. A transport characterization showing that, on an L4S path, the RTT is low and stable enough for sensitive congestion
   detection and that CWND/RTT follows capacity reductions, but does not reveal spare capacity under application-limited
   delivery.
2. LAMoQ, a relay-assisted ABR design that uses this CC telemetry with simple, explicit rules.
3. An evaluation in an emulated L4S testbed with synthetic profiles and real 4G/5G traces against a receiver-side
   baseline (Rate), a hybrid estimator (Hybrid), and a capacity-aware Reference.

## Key findings

- **Severe capacity drops:** LAMoQ requests a lower track within one GOP of the drop and reduces stall time and live-edge
  lag substantially compared with Rate, with the highest mean QoE among the evaluated ABRs, at the cost of more quality
  switches.
- **Moderate variations (short dips):** LAMoQ still stalls less, but short RTT rises trigger downgrades and the
  conservative upgrade rule delays recovery, so its video quality and QoE are lower than Rate's.
- **Stable capacity:** all evaluated ABRs converge to the highest sustainable track; LAMoQ needs no probing traffic.
- **Limitations:** results come from one emulated L4S bottleneck with a single flow and simple controlled baselines;
  at a higher base RTT the CC estimate limits upgrades and the relative RTT threshold reduces sensitivity to moderate
  drops; the parameters were set empirically and not systematically optimized. Conclusions apply to the evaluated
  baselines, not to receiver-side ABR in general.

See the [extended appendix](EXTENDED_APPENDIX.md) for all tables, figures, and definitions.

## Publication

*Paper under submission (IEEE NOMS 2027). Citation information will be added after review.*
