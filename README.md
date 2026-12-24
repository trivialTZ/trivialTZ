<a href="https://trivialtz.github.io/#supernovae">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/sn1994d-small-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/sn1994d-still.webp">
    <source media="(max-width: 600px)" srcset="assets/sn1994d-small.webp">
    <img width="100%" alt="Xianzhe TZ Tang · 唐贤哲 · Observational cosmology. A reconstruction of SN 1994D brightening and fading in NGC 4526." src="assets/sn1994d.webp">
  </picture>
</a>

At [Boston University](https://sites.bu.edu/cosmology/people/), I use Type Ia supernovae and strong gravitational lenses to measure the Hubble constant (H₀) and study how dark energy shapes the expansion history of the Universe.

[Website](https://trivialtz.github.io/) · [Papers](https://trivialtz.github.io/research.html) · [Rubin SN Explorer](https://trivialtz.github.io/tns-edp2-explorer/#/tns) · [ORCID](https://orcid.org/0009-0007-3185-7030)

### Type Ia supernovae and their hosts

<p align="center"><a href="https://github.com/trivialTZ/sncandler"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/supernova-small-dark.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/supernova-dark.webp"><source media="(max-width: 600px)" srcset="assets/supernova-small.webp"><img width="49%" src="assets/supernova.webp" alt="sncandler · SN 2019ein in May–July 2019. ZTF g and r alert fluxes via ALeRCE. SALT3 curves use a joint fit to 28 filled points. Six open points fall outside the fitted rest-frame phase range of −15 to +45 days."></picture></a>&nbsp;<a href="https://github.com/trivialTZ/hostsfh"><picture><source media="(max-width: 600px)" srcset="assets/host-small.webp"><img width="49%" src="assets/host.webp" alt="hostsfh · Synthetic galaxy. In the host-weighted model with a 1/t delay law starting at 40 Myr, the fraction below 100 Myr is 64.5% in the inner zone and 82.9% in the outer zone."></picture></a></p>

**[sncandler](https://github.com/trivialTZ/sncandler)** identifies likely hosts and fits light curves. For [SN 2019ein](https://github.com/trivialTZ/sncandler#one-name-in-one-page-out), I fit both bands of [ZTF data from ALeRCE](https://api.alerce.online/ztf/v1/objects/ZTF19aatlmbo/lightcurve) with SALT3. Open symbols fall outside the fit window.

**[hostsfh](https://github.com/trivialTZ/hostsfh)** (alpha) models the time between star formation and explosion. The [two‑zone example](https://github.com/trivialTZ/hostsfh/blob/main/examples/synthetic_sfh.py) uses a synthetic galaxy and a 1/*t* delay law starting at 40 Myr.

### Strong lensing and dark energy

<p align="center"><a href="https://trivialtz.github.io/#lenses"><picture><source media="(max-width: 600px)" srcset="assets/lens-small.webp"><img width="49%" src="assets/lens.webp" alt="Explore the simulated lens. An isothermal sphere with external convergence produces two arcs near an Einstein radius of 0.52 arcseconds."></picture></a>&nbsp;<a href="https://trivialtz.github.io/#energy"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/energy-small-dark.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/energy-dark.webp"><source media="(max-width: 600px)" srcset="assets/energy-small.webp"><img width="49%" src="assets/energy.webp" alt="Compare peak-normalized matter density distributions from separate ΛCDM fits to simulated supernova, BAO and CMB data. 11,000 weighted draws."></picture></a></p>

With **[ilSN](https://github.com/trivialTZ/ilsn)**, I test how supernova magnification constrains a lens galaxy’s mass profile. For [SLSim](https://github.com/LSST-strong-lensing/slsim/pull/64), I modeled how matter along the line of sight affects strong lenses.

**[Dark energy and H₀](https://github.com/trivialTZ/DM_DE_Signals_in_SNe_BAO_CMB/tree/main/refit)** · If dark energy evolves, what happens when we fit ΛCDM to simulated supernova, BAO and CMB data? [Compare the fits](https://trivialtz.github.io/#energy)

<sub>SN 1994D in NGC 4526 · Reconstructed from [Hubble images](https://trivialtz.github.io/credits.html#ngc4526) and [B-band photometry](https://trivialtz.github.io/credits.html#photometry).</sub>
