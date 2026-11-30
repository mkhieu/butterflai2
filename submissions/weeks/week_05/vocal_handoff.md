# Neural Magnetic Belt Modeling: Experiment Summary & Handoff

### 1. Conditioning & Held-Out Generalization (Figure 8)
* **Conditioning is essential:** Adding cycle-amplitude conditioning via concatenation (`concat`, `641` parameters) improves held-out log-likelihood over the unconditioned network (`uncond`, `609` parameters) by `2.64` nats/hemicycle-year across all scored folds (`22.2595` vs `24.8989`) and eliminates the `19N` spike seen in `uncond` (`50.2` nats/yr).
* **Parameter efficiency vs. budget:** With `897` parameters under the short training budget, `film` (`25.5036` nats/yr) overfits relative to `concat`, demonstrating that simple feature concatenation offers a better bias–variance trade-off here.
* **Gap to the parametric champion:** Paired against the Week 4 parametric champion on the common scored wings (`18N`, `19N`), `neural concat` trails by `+88.50 ± 12.80` nats/hemicycle-year—well outside both the seed-to-seed noise floor (`1.45` nats/yr across seeds `42, 43, 44` on cycle `18`) and the Section 3 tie threshold (`0.05` nats/yr).

### 2. Generative Plausibility: Where vs. When (Figure 9)
* **Spatial drift (*where*):** On held-out cycle `18N`, `neural concat` reproduces the equatorward butterfly drift (`centroid_model = 16.51°` vs `15.18°` observed), though with a broader latitudinal spread (`10.85°` vs `6.70°` observed and `7.19°` for the champion).
* **Temporal concentration (*when*):** Unlike the parametric champion—which concentrates events sharply around cycle maximum ($s \in [-2.5, +3.5]$ yr) and closely matches the observed count (`1057.5` predicted vs `1138` observed)—the neural intensity retains substantial background density across the wings of the $[-6, +11]$ yr window, under-predicting the total event count (`742.8`).

### 3. Latent Field Physics & the Waldmeier Timing Shift (Figure 10)
* **Emergent amplitude–timing coupling:** Even without an explicit parametric shift equation, `neural concat` discovers the negative Waldmeier slope between cycle strength and peak timing (`-1.015` yr per unit $\log A$, compared to `-1.706` yr for the champion and `0.000` yr for the rigid Week 3 belt).
* **Physical takeaway:** The neural field successfully learns both Joy's-law equatorward migration (`16.0°` belt center at $s = 0$ vs `15.0°` clock gauge and `12.8°` for the champion) and early-peaking strong cycles directly from data, while the remaining predictive gap comes down to explicit multiplicative area scaling and sharper temporal boundary decay encoded in the parametric model.