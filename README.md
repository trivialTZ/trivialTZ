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

<p align="center"><a href="https://github.com/trivialTZ/sncandler"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/finder-small.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/finder.webp"><source media="(max-width: 600px)" srcset="assets/finder-small-motion.webp"><img width="49%" src="assets/finder-motion.webp" alt="sncandler · The cross marks SN 2007af. The nearest catalog source is a patch of the disk 1.35 arcseconds away. The host galaxy is NGC 5584, outlined in turquoise."></picture></a>&nbsp;<a href="https://github.com/trivialTZ/hostsfh"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/host-small.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/host.webp"><source media="(max-width: 600px)" srcset="assets/host-small-motion.webp"><img width="49%" src="assets/host-motion.webp" alt="hostsfh · Stellar mass formed in each region of a synthetic galaxy. One billion years ago, the inner region had formed 80.3% of its eventual total and the outer region 45.5%."></picture></a></p>

**[sncandler](https://github.com/trivialTZ/sncandler)** identifies supernova hosts and measures their properties. The closest catalog source to SN 2007af lies just 1.35″ away on the disk of NGC 5584. The [host finder](https://github.com/trivialTZ/sncandler/blob/main/examples/find_the_host.py) identifies the whole galaxy, whose stellar mass I estimate from [eight bands of photometry](https://github.com/trivialTZ/sncandler/blob/main/examples/fit_a_galaxy.py).

<sub>The cross marks the position of SN 2007af. The 249 circles show catalog sources projected inside the galaxy’s outline. Image by [Legacy Surveys / D. Lang (Perimeter Institute)](https://www.legacysurvey.org/acknowledgment/).</sub>

<details>
<summary>SN 2019ein · ZTF light curves and SALT3 fit</summary>
<p><a href="https://github.com/trivialTZ/sncandler#one-name-in-one-page-out"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/supernova-small-dark.webp"><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/supernova-small.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/supernova-dark.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/supernova.webp"><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/supernova-small-dark-motion.webp"><source media="(max-width: 600px)" srcset="assets/supernova-small-motion.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/supernova-dark-motion.webp"><img width="100%" src="assets/supernova-motion.webp" alt="sncandler · SN 2019ein. ZTF g and r observations appear in time order, followed by the joint SALT3 fit to the 28 filled points. Six open points lie outside the fit window."></picture></a></p>
<p>I fit 28 <a href="https://api.alerce.online/ztf/v1/objects/ZTF19aatlmbo/lightcurve">ZTF observations from ALeRCE</a> in <em>g</em> and <em>r</em> together from 15 days before to 45 days after maximum light in the supernova’s rest frame. The six open symbols fall outside that window.</p>
<ul>
<li>Time of maximum, <em>t</em>₀ = 58619.28 ± 0.18 MJD</li>
<li>Light-curve shape, <em>x</em>₁ = −1.61 ± 0.12</li>
<li>Color, <em>c</em> = 0.057 ± 0.029</li>
<li>χ² = 11.68 for 24 degrees of freedom</li>
</ul>
<p><a href="https://github.com/trivialTZ/sncandler/blob/cff040559d591f4736652d192d3968b90d63f555/src/sncandler/lightcurves.py#L262-L309">Fitting code</a> · <a href="https://github.com/trivialTZ/sncandler#one-name-in-one-page-out">See the spectra and host</a></p>
</details>

**[hostsfh](https://github.com/trivialTZ/hostsfh)** (alpha) models the time between star formation and explosion. In this [synthetic galaxy](https://github.com/trivialTZ/hostsfh/blob/main/examples/synthetic_sfh.py), each arc tracks the fraction of stellar mass already formed in that region. A billion years ago, the inner region had formed 80.3% of its total and the outer region 45.5%.

### Strong lensing and dark energy

<p align="center"><a href="https://trivialtz.github.io/#lenses"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/lens-small.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/lens.webp"><source media="(max-width: 600px)" srcset="assets/lens-small-motion.webp"><img width="49%" src="assets/lens-motion.webp" alt="A simulated background galaxy moves into alignment with a foreground lens. Two arcs join into an Einstein ring with a radius of 0.52 arcseconds."></picture></a>&nbsp;<a href="https://trivialtz.github.io/#energy"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/energy-small-dark.webp"><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/energy-small.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/energy-dark.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/energy.webp"><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/energy-small-dark-motion.webp"><source media="(max-width: 600px)" srcset="assets/energy-small-motion.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/energy-dark-motion.webp"><img width="49%" src="assets/energy-motion.webp" alt="Dark energy · Separate ΛCDM fits to mock supernova, BAO and CMB data. The peak-normalized distributions of Ωₘ build up over 11,000 weighted draws."></picture></a></p>

With **[ilSN](https://github.com/trivialTZ/ilsn)**, I test how supernova magnification constrains a lens galaxy’s mass profile. For [SLSim](https://github.com/LSST-strong-lensing/slsim/pull/64), I modeled how matter along the line of sight affects strong lenses.

<details>
<summary>How do two arcs become an Einstein ring?</summary>
<p>In this simulation, only the alignment changes. As the background galaxy moves toward the crosshair, its two images join into a ring. The scale bars show the different fields of view.</p>
<a href="https://trivialtz.github.io/#lenses"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/alignment-still.webp"><img width="100%" src="assets/alignment.webp" alt="Left, a simulated source approaching the optical axis. Right, two blue arcs merging into an Einstein ring around a foreground galaxy."></picture></a>
<p><a href="https://trivialtz.github.io/#lenses">Change the alignment and external convergence</a> · <a href="https://trivialtz.github.io/credits.html#lens-model">Lens model</a></p>
</details>

**[Dark energy and H₀](https://github.com/trivialTZ/DM_DE_Signals_in_SNe_BAO_CMB/tree/main/refit)** · If dark energy evolves, what happens when we fit ΛCDM to simulated supernova, BAO and CMB data? Watch the three estimates of Ωₘ take shape over 11,000 weighted draws. [Compare the fits](https://trivialtz.github.io/#energy)

<sub>SN 1994D in NGC 4526 · Reconstructed from [Hubble images](https://trivialtz.github.io/credits.html#ngc4526) and [B-band photometry](https://trivialtz.github.io/credits.html#photometry).</sub>
