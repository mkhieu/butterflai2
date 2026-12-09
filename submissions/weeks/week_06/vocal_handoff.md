# Vocal Handoff: Hawkes-Style Solar Emergence Model Validation

Every diagnostic check in the validation suite (Figures 5–13) points to a consistent conclusion: the Hawkes-style history term on the `taste` subset operates as a slow, near-critical envelope correction rather than genuine short-timescale active-region triggering.

## Summary of Diagnostic Findings

| Diagnostic | Key Quantitative Result | Physical & Statistical Interpretation |
| :--- | :--- | :--- |
| **Arrow of Time (Figs. 5–6)** | Observed mean asymmetry `-0.4008` nats/yr vs. memoryless null `-0.5153 ± 1.0350` (`0 of 2` wings outside $2\sigma$) | Second-order statistics are time-reversal invariant; no directional temporal asymmetry emerges above the boundary-truncated null floor. |
| **Cadence Ties & Timescales** | `20.5%` (`18N`) and `25.3%` (`19N`) gaps $\le 0.5\text{ d}$; `0.0%` (`0.7%` post-jitter) weight on shortest channels | Almost all fitted branching mass concentrates on `60d/3deg` (`0.439`–`0.486`), absorbing slow cycle-envelope variations rather than fast triggering. |
| **Cross-Base Comparison (Fig. 8)** | `champion`: `+1.3857 ± 3.2625` (floor `6.5251`); `film`: `+0.1969 ± 0.1126` (floor `0.2251`); gap `+1.1888 ± 3.1500` | Both arms fall inside their resolution floors (**Cell 3: No Detection**); the flexible neural field already captures the slow envelope that `champion` delegates to history. |
| **Spatial Residuals & Form (Fig. 9)** | Subcritical ($B < B_{\text{crit}}$) history mass: `0.83%` (`0.31%–1.36%`) on `film` vs. `23.20%` (`0.86%–45.55%`) on `champion` | Additive-in-field and additive-in-intensity agree on `film`; on `champion`, sharing half the rate with `n = 0.95` leaves the $B = B_{\text{crit}}$ contour unpinned. |
| **Causal Leakage (Fig. 12)** | Non-strict (`<=`) vs. strict (`<`) yields `+129.3612` nats/yr at an interior optimum `n = 1.0054` (cap `50.0`) | Self-contribution at $s = s_i$ adds zero compensator cost while boosting the event log-sum, creating a `28×` larger artifact than Week 5's stopping leak. |
| **Generative Plausibility (Fig. 13)** | Sequential thinning (`n = 0.95`) on `18N` produces `907` events with centroid `28.504°` (vs. `15.182°` observed) and median gap `2.417 d` (vs. `1.772 d`) | Near-critical `60d/3deg` self-excitation triggers an unphysical late-cycle cascade ($s \in [4, 9]\text{ yr}$) at high latitudes rather than reproducing short-gap clustering. |

## Overall Synthesis

1. **No Resolved Memory on `taste`:** Across all three independent tests—arrow-of-time asymmetry, cross-base held-out log-likelihood against resolution floors, and short-$\tau$ channel isolation—no statistically significant self-excitation survives.
2. **Envelope Trade-Off Mechanism:** When paired with a rigid parametric base (`champion`), the 8-channel bank pushes to the stability boundary ($n = 0.95$) on the 60-day channel to patch macro-envelope residuals, degrading generative realism. When paired with a flexible base (`film`), the history weights collapse ($n = 0.008$).
3. **Next Step (Optional):** With the diagnostic pipeline verified end-to-end, switching `BREADTH` from `"taste"` to `"full"` will test whether narrower resolution floors across all solar cycles reveal any subtle short-timescale signal or confirm the null across the full catalog.