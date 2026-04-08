## Supermassive Mass–Spin Compilation from X-ray Reflection Spectroscopy

This repository contains an archival sample of supermassive black hole (SMBH) mass and spin measurements used in a paper submitted to *Galaxies* on 24 March 2026, with an arXiv release to follow.

The sample includes all published X-ray reflection-based spin constraints for unobscured and mildly obscured AGN, together with associated quantities such as:

- black holes masses
- redshifts
- X-ray luminosities
- optical type classification

> This catalog includes **only** spin measurements inferred from **X-ray reflection spectroscopy**.  
> Spin estimates derived from other methods are not included.

### Purpose

The aim of this repository is to provide a transparent, continuously updateable resource for the community as new X-ray reflection spin measurements become available or existing values are revised.

### Related studies

A detailed qualitative analysis of the mass–spin distribution compiled here, and its implications for SMBH growth, is presented in the companion article referenced above.

A full quantitative analysis will be presented in the **“Unravelling the SMBH spin distribution with NewAthena”** Special Issue article, to be published in *JHEAp* in 2027.

### Contributing updates

If you become aware of a new result that is not included in this repository, please contact:  
**julia.sisk_reynes@cfa.harvard.edu**

## Contents

### `data/`

- `updated_spin_mass_sample.txt` — Source names, black hole masses, spins, 2–10 keV luminosities, optical source classifications, redshifts, and uncertainties. Here, `std` reflects default values; see the companion paper for details. This file updates the AGN sample across mass scales relative to the prior compilation of Reynolds (2021, *ARAA*, 59, 117–154).

- `mallick_2022_spin_mass.csv` — Source names, black hole masses, spins, 2–10 keV luminosities, 2–10 keV bolometric corrections, optical source classifications, redshifts, and uncertainties for the low-mass AGN sample of Mallick et al. (2022, *MNRAS*, 513, 3).