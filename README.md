# Kinematics and Color-Magnitude Diagram of the Pleiades (M45) Using ESA Gaia DR3

**Author:** Tejasree G. | **Tools:** `Python`, `Astropy`, `Astroquery`, `scikit-learn`, `Pandas`, `Matplotlib`

## Overview
This project identifies stellar members of the **Pleiades (M45)** open cluster and constructs its empirical Hertzsprung–Russell (Color-Magnitude) Diagram using astrometric and photometric data from **ESA Gaia Data Release 3 (DR3)**.

## Methodology
1. **Data Acquisition & Quality Filtering (`notebooks/01_pleiades_gaia_query.ipynb`):** Queried **15,831 sources** within a $2^\circ$ radius of M45 ($\alpha = 56.75^\circ, \delta = +24.12^\circ$) via `astroquery.gaia` using ADQL, applying standard astrometric quality cuts (`parallax > 0`, `parallax_over_error > 10`, and `ruwe < 1.4`).
2. **Unsupervised Kinematic Clustering (`notebooks/02_dbscan_hr_diagram.ipynb`):** Standardized 3D phase-space coordinates ($\mu_{\alpha^*}, \mu_\delta, \varpi$) and applied **DBSCAN** (`eps=0.25`, `min_samples=15`) to isolate **923 co-moving cluster members** from background Milky Way field stars.
3. **Photometric Calibration:** Derived physical distances ($d = 1000/\varpi$) and absolute $G$-band magnitudes ( $M_G = G + 5\log_{10}(\varpi/100)$ ) to map the cluster main sequence.

## Key Results
* **Cluster Membership:** Isolated **923 high-confidence members** centered at $(\mu_{\alpha^*}, \mu_\delta) \approx (+20.0, -45.5)\text{ mas yr}^{-1}$.
* **Measured Distance:** **135.94 ± 0.21 pc**, closely matching published Gaia parallax benchmarks (~136.2 pc).
* **Stellar Population:** The Color-Magnitude Diagram cleanly resolves a narrow main sequence from hot B/A stars down to low-mass M dwarfs, including a visible unresolved binary sequence above the single-star locus.

![Pleiades DBSCAN Membership and Color-Magnitude Diagram](pleiades_hr_diagram.png)

## Repository Structure
* `notebooks/01_pleiades_gaia_query.ipynb` — ADQL query to ESA Gaia DR3 and initial proper-motion/parallax diagnostics.
* `notebooks/02_dbscan_hr_diagram.ipynb` — DBSCAN membership selection, distance estimation, and H–R diagram visualization.
* `pleiades_hr_diagram.png` & `phase1_sanity_check.png` — High-resolution (300 DPI) output figures.

## Limitations & Next Steps
* **Interstellar Extinction:** Magnitudes are plotted without individual line-of-sight reddening corrections ($E(B-V) \approx 0.03\text{ mag}$ for M45).
* **Future Work:** Cross-matching members with Gaia DR3 radial velocities to compute 3D space velocities ($U, V, W$) and fitting PARSEC isochrones to estimate cluster age (~110–130 Myr).

