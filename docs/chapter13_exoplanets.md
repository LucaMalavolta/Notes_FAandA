(chapter13_exoplanets)=

# Exoplanets

:::{danger}
This page still needs substantial revision to match the content presented during the lectures
:::

> {sub-ref}`today` | {sub-ref}`wordcount-minutes` min read

An **exoplanet** is a planet outside the Solar System. In this chapter we concentrate on planets gravitationally bound to stars or stellar remnants. Unlike the planets of the Solar System, most exoplanets cannot be spatially resolved from their host stars. We therefore infer their properties from the effects they produce on the light or motion of the star. We first describe the diversity of planetary systems, then examine the principal techniques for detecting and characterizing their planets and the observational facilities on which these techniques rely.

## Exoplanets

The first confirmed discovery of extrasolar planets was announced in 1992 by Aleksander Wolszczan and Dale Frail. The periodic variations in the arrival times of radio pulses from the millisecond pulsar PSR B1257+12 revealed two planets of approximately terrestrial mass. In 1995 Michel Mayor and Didier Queloz discovered 51 Pegasi b, the first confirmed planet orbiting a Sun-like main-sequence star. It has a minimum mass of approximately half the mass of Jupiter and an orbital period of only $4.2\ \mathrm{d}$. Such a short period was unexpected for a giant planet in view of the architecture of the Solar System. The discovery was recognized by the Nobel Prize in Physics announced on 8 October 2019.[^ch13_history]

```{figure} _static/_chapter13/s02_00.png
:width: 75%
:align: center
:name: fig_ch13_s02_00

**Figure 1** An artist's impression of an extrasolar planet and its host star.
```

```{figure} _static/_chapter13/s02_03.png
:width: 75%
:align: center
:name: fig_ch13_s02_03

**Figure 2** Michel Mayor and Didier Queloz, whose discovery of 51 Pegasi b established a new field of observational astronomy.
```


The observed diversity extends well beyond the Solar System. A circumbinary planet orbits both members of a binary star. Some close-in planets lose atmospheric gas through irradiation; in extreme cases the escaping material forms an extended tail. The dayside temperature of an ultra-hot giant planet can exceed the effective temperature of some cool stars. On rocky planets receiving sufficiently intense irradiation, the surface may be partly molten, giving rise to lava worlds.

```{figure} _static/_chapter13/s03_04.png
:width: 75%
:align: center
:name: fig_ch13_s03_04

**Figure 3** Artist's impression of a planet orbiting a binary star.
```

```{figure} _static/_chapter13/s03_03.png
:width: 75%
:align: center
:name: fig_ch13_s03_03

**Figure 4** Artist's impression of atmospheric escape from an irradiated planet.
```

```{figure} _static/_chapter13/s03_05.png
:width: 75%
:align: center
:name: fig_ch13_s03_05

**Figure 5** An illustration of a strongly irradiated giant planet.
```

```{figure} _static/_chapter13/s03_02.png
:width: 75%
:align: center
:name: fig_ch13_s03_02

**Figure 6** Artist's impression of a planet with a molten surface.
```


## Planet classification

The IAU definition adopted in 2006 applies to the Solar System: a planet orbits the Sun, has enough mass for self-gravity to produce a nearly round shape, and has cleared the neighbourhood of its orbit. Clearing refers to dynamical dominance rather than the complete absence of smaller bodies. These criteria should not be transferred unchanged to extrasolar systems, for which the working definitions and the available observations differ.[^ch13_definition]

The planets of the Solar System are traditionally divided into three classes according to bulk composition:

- **Rocky planets** (Mercury, Venus, Earth, and Mars) have solid surfaces and consist predominantly of silicates and metals.
- **Gas giants** (Jupiter and Saturn) consist predominantly of hydrogen and helium.
- **Ice giants** (Uranus and Neptune) contain a larger proportion of heavy elements and compounds such as water, ammonia, and methane than the gas giants. The word *ice* refers to the planetary formation materials, not necessarily their present physical phase in the interior.

```{figure} _static/_chapter13/s04_03.png
:width: 75%
:align: center
:name: fig_ch13_s04_03

**Figure 7** The four terrestrial planets of the Solar System.
```

```{figure} _static/_chapter13/s04_02.png
:width: 75%
:align: center
:name: fig_ch13_s04_02

**Figure 8** The giant planets of the Solar System.
```


### Extrasolar planets

Exoplanets occupy regions of the mass–radius diagram for which the Solar System provides no representative planet. Several descriptive classes are used:

- **Hot Jupiters and hot Neptunes** are giant or Neptune-like planets on short-period orbits, approximately $P<10\ \mathrm{d}$.
- **Warm Jupiters and warm Neptunes** occupy longer-period orbits, approximately $10$ to $100$–$200\ \mathrm{d}$.
- **Mini-Neptunes** (or sub-Neptunes in a broadly overlapping usage) have radii smaller than Neptune, with illustrative ranges of $1.7$–$3.9\ R_\oplus$ and $5$–$20\ M_\oplus$. Their low densities often require substantial volatile inventories or hydrogen–helium envelopes surrounding a denser interior.
- **Super-Earths** are planets larger or more massive than Earth but below the giant-planet regime. Illustrative upper limits for the predominantly rocky population are $1.7\ R_\oplus$ and $8\ M_\oplus$.

These boundaries are conventional, and a super-Earth need not be rocky. Neither mass nor radius alone determines composition. When both are available, the mean density can be calculated as

$$
\boxed{\bar\rho_p=\frac{3M_p}{4\pi R_p^3}}.
$$

Even with a density measurement, several combinations of core, mantle, volatile layers, and atmosphere can reproduce the observations. The TOI-561 system, discussed by Lacedelli et al. (2021), illustrates this problem: an old star hosts an unusually low-density ultra-short-period super-Earth and additional planets in the mini-Neptune regime, as proposed in that discovery analysis.[^ch13_toi561]

```{figure} _static/_chapter13/s05_00.png
:width: 75%
:align: center
:name: fig_ch13_s05_00

**Figure 9** Mass–radius diagram of exoplanets with theoretical composition curves. Planets with comparable masses can have very different radii.
```


## Habitable zone

The **habitable zone** (HZ) is the range of orbital distances at which a rocky planet with suitable atmospheric conditions could sustain liquid water on its surface. Its boundaries depend on the stellar spectrum and on atmospheric and climate assumptions. Membership in the HZ does not establish that a planet is habitable or inhabited.

For a star of luminosity $L_\star$, the incident bolometric flux at distance $a$ is

$$
F=\frac{L_\star}{4\pi a^2}.
$$

At fixed incident flux, the corresponding orbital distance scales as $a\propto\sqrt{L_\star}$. The HZ of a cool, low-luminosity main-sequence star is therefore closer to the star than that of the Sun. Mercury's orbital distance, varying from about $0.30$ to $0.47\ \mathrm{AU}$, could lie in the HZ of an appropriate M dwarf. The actual limits depend on its luminosity and spectrum. Greenhouse warming, atmospheric pressure, albedo, and planetary composition must be considered when estimating the surface temperature. For a satellite of a giant planet, irradiation from the planet and tidal heating may also be relevant.[^ch13_hz]

```{figure} _static/_chapter13/s06_02.png
:width: 75%
:align: center
:name: fig_ch13_s06_02

**Figure 10** Schematic comparison of planetary orbits and the habitable zone.
```

```{figure} _static/_chapter13/s06_05.png
:width: 75%
:align: center
:name: fig_ch13_s06_05

**Figure 11** Dependence of habitable-zone distances on the properties of main-sequence stars.
```


## Nomenclature

A planet orbiting a star is generally designated by the stellar name followed by a lowercase letter, starting with b. Letters usually reflect the order of discovery or announcement rather than orbital distance. The planetary architecture of 55 Cancri A illustrates this convention: in order of increasing orbital distance the planets are 55 Cnc e, b, c, f, and d. The innermost planet is consequently not the one designated b.

```{figure} _static/_chapter13/s07_02.png
:width: 75%
:align: center
:name: fig_ch13_s07_02

**Figure 12** Orbital architecture of the 55 Cancri planetary system.
```

```{figure} _static/_chapter13/s07_03.png
:width: 75%
:align: center
:name: fig_ch13_s07_03

**Figure 13** Comparison of the inner 55 Cancri system with the Solar System.
```


## Detection techniques

Several methods can reveal an exoplanet: timing, radial velocities, astrometry, gravitational microlensing, transits, and direct imaging. The success of transit surveys, particularly CoRoT, Kepler, K2, and TESS, is reflected in the number of discoveries. Ground-based transit surveys have also discovered many planets, especially hot Jupiters.

```{figure} _static/_chapter13/s08_00.png
:width: 75%
:align: center
:name: fig_ch13_s08_00

**Figure 14** Historical distribution of exoplanet discoveries by year and detection technique. The numbers represent the catalogue at the time the diagram was produced, not a current census.
```


The observed mass–period distribution is not an unbiased representation of the underlying population. Radial-velocity measurements favour massive planets and short periods, transit surveys favour large radii and short periods, and direct imaging favours luminous planets at large projected separations. Occurrence rates can be inferred only by accounting for detection efficiency and the properties of the stars surveyed.

```{figure} _static/_chapter13/s09_02.png
:width: 75%
:align: center
:name: fig_ch13_s09_02

**Figure 15** Distribution of detected exoplanets in mass and orbital period, with different symbols for different techniques. The regions occupied by each method reflect its selection effects.
```


## Radial velocities

A star and its planet both orbit their common centre of mass (barycentre). Let $M_\star$ and $M_p$ be their masses, $a$ the semimajor axis of the relative orbit, and $a_\star$ that of the star about the barycentre. The centre-of-mass relation and Kepler's third law give

$$
a_\star=a\frac{M_p}{M_\star+M_p},\qquad
P^2=\frac{4\pi^2a^3}{G(M_\star+M_p)}.
$$

The stellar spectrum undergoes periodic Doppler shifts as the star moves towards and away from the observer. For non-relativistic velocities, $\Delta\lambda/\lambda\simeq v_r/c$. The radial velocity of the star in a Keplerian orbit can be written as

$$
v_r(t)=\gamma+K[\cos(\nu(t)+\omega)+e\cos\omega],
$$

where $\gamma$ is a constant velocity offset, $\nu$ the true anomaly, $\omega$ the argument of periastron of the stellar orbit, and $e$ the eccentricity. The **radial-velocity semi-amplitude** is

$$
K=\frac{2\pi a_\star\sin i}{P\sqrt{1-e^2}}
=\left(\frac{2\pi G}{P}\right)^{1/3}
\frac{M_p\sin i}{(M_\star+M_p)^{2/3}\sqrt{1-e^2}}.
$$

Here $i=90^\circ$ corresponds to an edge-on orbit. In the planetary limit $M_p\ll M_\star$, radial velocities determine the product $M_p\sin i$, conventionally called the minimum mass, rather than the true mass. More precisely, the observable constrains the mass function. An independent measurement of inclination, for example from a transit or astrometry, can break the degeneracy.

```{figure} _static/_chapter13/s10_01.png
:width: 75%
:align: center
:name: fig_ch13_s10_01

**Figure 16** Stellar reflex motion and the corresponding periodic Doppler shift (static frame).
```

```{figure} _static/_chapter13/s10_04.png
:width: 75%
:align: center
:name: fig_ch13_s10_04

**Figure 17** Example of a radial-velocity time series with repeated orbital modulation.
```


For a circular orbit around a solar-mass star, the following semi-amplitudes illustrate the precision required. The super-Earth example assumes $5\ M_\oplus$ and the Jupiter and Neptune examples assume the masses of their Solar System counterparts. All orbits are edge-on.

| Planet | Semimajor axis (AU) | $K$ ($\mathrm{m\,s^{-1}}$) |
| --- | ---: | ---: |
| Jupiter | 1 | 28.4 |
| Jupiter | 5 | 12.7 |
| Neptune | 0.1 | 4.85 |
| Neptune | 1 | 1.53 |
| Super-Earth | 1 | 0.45 |
| Earth | 0.09 | 0.30 |
| Earth | 1 | 0.09 |

Each planet contributes to the stellar motion. For weakly interacting planets the velocity is approximately the sum of individual Keplerian signals. The number of planets is generally unknown before analysing the data, and stellar variability and instrumental effects can produce additional signals.

### Technical requirements for radial velocities

Consider a spectrograph with resolving power $R=115\,000$ and sampling of $3.3$ detector pixels per resolution element. At $5500\ \mathring{\mathrm A}$ the instrumental FWHM is

$$
\Delta\lambda_{\rm res}=\frac{5500}{115\,000}\ \mathring{\mathrm A}
\simeq0.0478\ \mathring{\mathrm A}.
$$

One pixel spans about $0.0145\ \mathring{\mathrm A}$. A Doppler shift of $1\ \mathrm{m\,s^{-1}}$ corresponds to $1.83\times10^{-5}\ \mathring{\mathrm A}$, or about $1/790$ of a pixel. Measuring a displacement far smaller than a pixel is possible by combining the information from many spectral lines with accurate wavelength calibration.

Temperature and pressure changes can alter the spectrograph optics and the refractive index of air. In an instrument sensitive to such changes, variations of order $0.01\ \mathrm{K}$ or $0.01\ \mathrm{mbar}$ can produce apparent velocities of order $1\ \mathrm{m\,s^{-1}}$. The exact conversion depends on the instrument. High-precision spectrographs commonly combine resolving powers above $10^5$, vacuum enclosures, thermal control at the millikelvin level, and stable calibration systems. Stable performance is needed over weeks, months, or years. High spectral resolution distributes the available photons over many detector elements, so telescopes of several metres in diameter are often required to achieve useful signal-to-noise ratios for stars around $V\sim13$ in practical exposure times. Neither the aperture nor the magnitude limit is universal.

```{figure} _static/_chapter13/s11_02.png
:width: 75%
:align: center
:name: fig_ch13_s11_02

**Figure 18** HARPS-N at the Telescopio Nazionale Galileo, with its controlled instrumental environment.
```

```{figure} _static/_chapter13/s11_03.png
:width: 75%
:align: center
:name: fig_ch13_s11_03

**Figure 19** Optical instrumentation of the high-resolution spectrograph.
```


## Transit method

A **transit** occurs when a planet passes between the observer and the stellar disc, blocking part of the stellar radiation. The transit of Venus across the Sun provides a Solar System example: pairs of events separated by eight years recur with intervening intervals of approximately 121.5 and 105.5 years. For distant extrasolar systems the observer is effectively at infinity compared with the star–planet separation, simplifying the projected geometry.

For a circular orbit with randomly oriented orbital planes, $\cos i$ is uniformly distributed, and a transit occurs when the projected separation at conjunction is less than $R_\star+R_p$. The geometric probability is therefore approximately

$$
\boxed{p_{\rm tr}=\frac{R_\star+R_p}{a}}.
$$

The probability is often a few percent, but depends strongly on orbital distance and stellar radius. For an Earth analogue around the Sun it is about $0.47\%$; for a hot Jupiter at $0.05\ \mathrm{AU}$ it is about $10\%$.

### Transit geometry

The **impact parameter** $b$ is the minimum projected distance between the centres of planet and star in units of the stellar radius. For a circular orbit, $b=a\cos i/R_\star$. The total transit duration $T$ extends from first to fourth contact, while $\tau$ denotes ingress or egress duration. The transit depth $\delta$ is the fractional flux decrease. The second and third contacts delimit the interval during which the planet is entirely projected inside the stellar disc, when the transit is not grazing.

```{figure} _static/_chapter13/s13_03.png
:width: 75%
:align: center
:name: fig_ch13_s13_03

**Figure 20** Transit geometry and the four contact points defining the light-curve durations.
```

```{figure} _static/_chapter13/s13_04.png
:width: 75%
:align: center
:name: fig_ch13_s13_04

**Figure 21** Transit of a planet across a stellar disc and the corresponding decrease in measured flux.
```


The stellar surface is not uniformly bright. **Limb darkening** reduces the intensity towards the edge of the disc and gives the bottom of the transit a curved shape. Outside transit the planet may also contribute reflected and emitted light, producing a phase-dependent signal.

```{figure} _static/_chapter13/s13_00.png
:width: 75%
:align: center
:name: fig_ch13_s13_00

**Figure 22** Photometric variations over the planetary orbit, including primary transit, secondary eclipse, and phase modulation.
```


For a uniformly bright star and a fully superimposed planetary disc, the ratio of occulted area to stellar area gives

$$
\boxed{\delta\simeq\left(\frac{R_p}{R_\star}\right)^2}.
$$

For a Sun-like star the depth is about $1\%$ for a Jupiter-sized planet and $84$ parts per million for an Earth-sized planet. Neptune-sized and mini-Neptune planets produce intermediate depths. The same planet produces a deeper transit across a smaller star. At fixed orbital speed and impact parameter, the shorter path across a smaller stellar disc also reduces transit duration and can reduce sensitivity to slow instrumental trends.

```{figure} _static/_chapter13/s14_00.png
:width: 75%
:align: center
:name: fig_ch13_s14_00

**Figure 23** Examples of transit signals of different depths in photometric time series.
```

```{figure} _static/_chapter13/s14_07.png
:width: 75%
:align: center
:name: fig_ch13_s14_07

**Figure 24** Comparison of the transit of an identical planet across stars of different sizes.
```


Space photometry is particularly effective for small planets around Sun-like stars, whereas giant-planet transits can be readily detected from the ground. Small planets around cool, small stars can also be detected from the ground under favourable conditions. If successive mid-transit times satisfy $t_n=t_0+nP$, three well-measured transits already provide a period estimate; its precision depends on the time baseline, timing errors, and correct assignment of orbital cycles.

### False positive scenarios

A shallow, transit-like dip need not be produced by a planet. An eclipsing binary diluted by light from a brighter star may have an apparent eclipse depth comparable to a planetary transit. A grazing stellar eclipse may also be shallow. The contaminating binary may be gravitationally bound to the target or located at a different distance along the line of sight. Photometry at multiple wavelengths, image centroid analysis, high-angular-resolution imaging, and spectroscopy help distinguish these configurations. A spacecraft's transit across the Sun is another geometric illustration of occultation, although it is not an astrophysical false positive in an exoplanet survey.

```{figure} _static/_chapter13/s15_01.png
:width: 75%
:align: center
:name: fig_ch13_s15_01

**Figure 25** Examples of planetary transit and eclipsing-binary configurations that may yield similar photometric signals.
```

```{figure} _static/_chapter13/s15_03.png
:width: 75%
:align: center
:name: fig_ch13_s15_03

**Figure 26** A foreground object silhouetted against the solar disc illustrates the geometry of an occultation.
```


An **object of interest** is a target with a signal requiring investigation. A **planet candidate** has passed initial tests against common false positives. A **validated planet** has a sufficiently small estimated false-positive probability, often below $1\%$ in a statistical validation analysis. A **confirmed planet** may have independent dynamical or observational evidence, although catalogues and publications do not use these terms uniformly. Some accept very high-confidence statistical validation as confirmation. The threshold is a property of the adopted procedure rather than a universal definition.

## Transit timing variations

In a system of interacting planets, the gravitational perturbations cause deviations from a strictly periodic transit ephemeris. These **transit timing variations** (TTVs) can be expressed as

$$
\Delta t_n=t_{n,\mathrm{obs}}-(t_0+nP).
$$

Large variations often arise when the orbital periods approach a low-order integer ratio, for example $18$ and $12\ \mathrm d$, corresponding to a period ratio of $3:2$. Proximity to this commensurability enhances the perturbations; the ratio alone does not demonstrate that a system is dynamically in resonance. TTVs need not exceed one minute to be measurable, and they also occur away from resonance.

```{figure} _static/_chapter13/s16_03.png
:width: 75%
:align: center
:name: fig_ch13_s16_03

**Figure 27** A sequence of transits illustrating changes in their timing.
```

```{figure} _static/_chapter13/s16_02.png
:width: 75%
:align: center
:name: fig_ch13_s16_02

**Figure 28** Example of timing residuals and dynamical signals in a planetary system.
```


The masses and orbital elements of the planets can be inferred by integrating the equations of motion of the interacting bodies and comparing the predicted transit times with the observed ones. These $N$-body calculations are computationally more demanding than fitting independent Keplerian orbits. The inferred masses can depend on the assumed number of planets and on correlations between mass and eccentricity.

### TRAPPIST-1

TRAPPIST-1 is an ultracool dwarf of spectral type approximately M8, with radius $0.12\ R_\odot$ and mass $0.09\ M_\odot$. Seven roughly Earth-sized planets transit this star. Its small radius makes their transit depths much greater than those of Earth across the Sun and enabled their initial detection with a small ground-based telescope. Subsequent observations established the seven-planet architecture. Several planets lie within or close to the conventional habitable zone; e, f, and g are commonly considered temperate HZ candidates, depending on the adopted limits. Their gravitational interactions generate detectable TTVs and allow masses to be constrained without relying exclusively on radial velocities.[^ch13_trappist]

```{figure} _static/_chapter13/s17_00.png
:width: 75%
:align: center
:name: fig_ch13_s17_00

**Figure 29** Artist's impression of the TRAPPIST-1 planetary system.
```

```{figure} _static/_chapter13/s17_03.png
:width: 75%
:align: center
:name: fig_ch13_s17_03

**Figure 30** Transit photometry and orbital architecture of TRAPPIST-1.
```

```{figure} _static/_chapter13/s17_04.png
:width: 75%
:align: center
:name: fig_ch13_s17_04

**Figure 31** Example of a transit light curve of a planet around TRAPPIST-1.
```


## Direct imaging

Direct imaging aims to separate the light of a planet from that of the host star. A coronagraph suppresses the bright stellar image, and adaptive optics uses wavefront measurements and a deformable mirror to correct atmospheric turbulence when observing from the ground. Residual diffracted and scattered starlight remains a major limitation.

For projected separation $a_\perp$ and distance $d$, the angular separation is approximately $\theta=a_\perp/d$ in radians. A planet at $1\ \mathrm{AU}$ from a star at $10\ \mathrm{pc}$ has a maximum projected separation of $0.1$ arcsec. The planet-to-star contrast is an additional limitation. Young giant planets retain heat from formation and emit in the infrared, making wide-orbit young planets favourable targets.

The system HR 8799 provides an example of multiple directly imaged planets. Repeated observations with the Keck telescopes trace their orbital motion. Future observatories such as the proposed Habitable Worlds Observatory (HWO) aim to extend direct imaging and spectroscopy to rocky planets in the habitable zones of nearby stars. Mission dates are not treated here as fixed commitments.

```{figure} _static/_chapter13/s18_02.png
:width: 75%
:align: center
:name: fig_ch13_s18_02

**Figure 32** Directly imaged planets in the HR 8799 system (static frame).
```

```{figure} _static/_chapter13/s18_04.png
:width: 75%
:align: center
:name: fig_ch13_s18_04

**Figure 33** Concept illustration of a space-based high-contrast imaging architecture using a starshade; it is not a finalized HWO design.
```


## Atmosphere characterization

There are two complementary approaches to studying planetary atmospheres: measuring radiation emitted or reflected by the planet over its orbit, and measuring the wavelength-dependent absorption of stellar light transmitted through the atmosphere during transit.

### Phase curves and secondary eclipses

In a transiting system, the planet is generally observed close to its nightside immediately before primary transit and close to its dayside before secondary eclipse. During a total secondary eclipse the planet is hidden behind the star, so the measured flux is stellar flux alone (neglecting unrelated sources). The difference between the combined flux immediately outside eclipse and the in-eclipse flux gives the contribution from the planet's dayside.

```{figure} _static/_chapter13/s19_04.png
:width: 75%
:align: center
:name: fig_ch13_s19_04

**Figure 34** Changing viewing geometry of a planet during transit, orbital phase variation, and secondary eclipse.
```

```{figure} _static/_chapter13/s19_00.png
:width: 75%
:align: center
:name: fig_ch13_s19_00

**Figure 35** Example of an orbital phase curve containing transit and eclipse signals.
```


For reflected light at full phase, a useful approximation to the planet-to-star flux ratio is

$$
\left(\frac{F_p}{F_\star}\right)_{\rm refl}=A_g\left(\frac{R_p}{a}\right)^2,
$$

where $A_g$ is the geometric albedo. For thermal emission, if both objects radiate approximately as blackbodies,

$$
\left(\frac{F_p}{F_\star}\right)_{\lambda,\rm therm}
\simeq\left(\frac{R_p}{R_\star}\right)^2
\frac{B_\lambda(T_p)}{B_\lambda(T_\star)}.
$$

Measurements at different wavelengths help distinguish reflected starlight from thermal emission, although the separation can require atmospheric modelling. Thermal flux constrains the brightness temperature of the planet, and differences between dayside and nightside emission constrain atmospheric heat redistribution. Under favourable conditions, spectra of the planetary dayside reveal atomic and molecular species and, for suitable atomic lines, their ionization stages.

### Transmission spectroscopy

During transit, a fraction of stellar light passes through the planetary atmosphere. At wavelengths where atmospheric opacity is high, the effective radius of the planet is larger than at wavelengths of low opacity. The wavelength dependence of the transit depth is approximately

$$
\delta(\lambda)\simeq\left[\frac{R_p(\lambda)}{R_\star}\right]^2.
$$

```{figure} _static/_chapter13/s20_00.png
:width: 75%
:align: center
:name: fig_ch13_s20_00

**Figure 36** Schematic view of stellar radiation passing through the limb of a transiting planetary atmosphere.
```

```{figure} _static/_chapter13/s20_02.png
:width: 75%
:align: center
:name: fig_ch13_s20_02

**Figure 37** Example of a transmission spectrum with wavelength-dependent atmospheric absorption.
```


For an approximately isothermal atmosphere in hydrostatic equilibrium, the pressure scale height is $H=k_B T/(\mu m_u g)$, where $\mu$ is the mean molecular weight in atomic mass units and $g$ is surface gravity. If an absorption feature spans $N$ scale heights and $NH\ll R_p$, its additional transit depth is approximately $2R_p NH/R_\star^2$. Warm hydrogen-rich atmospheres around small stars are consequently favourable for transmission spectroscopy. Clouds, hazes, and stellar heterogeneity complicate the interpretation.

Broad-band photometry or low-resolution spectroscopy measures the effective depth in different wavelength intervals. The term transmission spectroscopy is also used for the broad-band approach. High-resolution spectroscopy instead resolves individual lines or groups of lines, including sodium and metastable helium features. The Doppler motion of planetary absorption can help distinguish it from stellar and telluric lines. Helium absorption can trace extended or escaping atmospheres.

```{figure} _static/_chapter13/s20_03.png
:width: 75%
:align: center
:name: fig_ch13_s20_03

**Figure 38** Example of high-resolution observations of an atmospheric absorption feature during transit.
```

```{figure} _static/_chapter13/s20_04.png
:width: 75%
:align: center
:name: fig_ch13_s20_04

**Figure 39** Example of a resolved absorption feature with a reference spectrum for comparison.
```


## Stellar activity

Spots and faculae change the emergent intensity and spectrum of the stellar surface. As the star rotates, a dark spot preferentially removes light from a region with a particular projected rotational velocity. The resulting distortion of the integrated line profile produces an apparent radial-velocity shift even in the absence of a planet. Bright magnetic regions also modify the local flux and the convective velocity field.

In a quiet solar-type photosphere, bright rising granules contribute more light than darker descending material, giving an average convective blueshift. Magnetic regions suppress convection, reducing this blueshift. The distribution and evolution of the magnetic regions determine the resulting velocity variability. The signal can be rotationally modulated, evolve with the activity pattern, or appear irregular; faculae do not necessarily produce random variations. Even relatively quiet Sun-like stars can exhibit activity-related velocities of order $1\ \mathrm{m\,s^{-1}}$, substantially above the $0.09\ \mathrm{m\,s^{-1}}$ signal of an Earth analogue. Photometric monitoring and activity-sensitive spectral diagnostics can help constrain these contributions.

```{figure} _static/_chapter13/s21_02.png
:width: 75%
:align: center
:name: fig_ch13_s21_02

**Figure 40** Model curves illustrating the different radial-velocity contributions of spots and magnetic suppression of convection.
```


## Planet detection from space

### Kepler and K2

The NASA Kepler mission was designed to measure the occurrence of Earth-like planets, often denoted $\eta_\oplus$. It monitored a field of about $115\ \mathrm{deg^2}$ between 2009 and 2013 for its primary mission. Long uninterrupted photometry made it possible to detect multiple transits of planets with comparatively long periods. Many targets were faint, however, making follow-up radial-velocity measurements difficult.

After two of its four reaction wheels failed, the spacecraft was repurposed as K2. It observed a sequence of fields near the ecliptic, using solar radiation pressure to help maintain attitude stability. K2 science observations ended in 2018 when the spacecraft ran out of fuel.[^ch13_kepler]

```{figure} _static/_chapter13/s22_03.png
:width: 75%
:align: center
:name: fig_ch13_s22_03

**Figure 41** Kepler spacecraft and its original survey field.
```

```{figure} _static/_chapter13/s22_04.png
:width: 75%
:align: center
:name: fig_ch13_s22_04

**Figure 42** Sky map of the K2 observing fields.
```

```{figure} _static/_chapter13/s22_02.png
:width: 75%
:align: center
:name: fig_ch13_s22_02

**Figure 43** Illustration of the K2 observing strategy and field orientation.
```


### TESS and PLATO

NASA's Transiting Exoplanet Survey Satellite (TESS) surveys bright stars over most of the sky. Its four cameras observe a sector for approximately $27\ \mathrm d$ during the standard survey strategy. This favours short-period planets, although overlapping sectors, especially near the ecliptic poles, and repeated visits permit detection of longer periods. Bright host stars facilitate spectroscopic follow-up.

```{figure} _static/_chapter13/s23_02.png
:width: 75%
:align: center
:name: fig_ch13_s23_02

**Figure 44** The arrangement of TESS observing sectors and their overlap.
```

```{figure} _static/_chapter13/s23_03.png
:width: 75%
:align: center
:name: fig_ch13_s23_03

**Figure 45** Sky coverage and exposure duration of the TESS survey.
```


ESA's PLAnetary Transits and Oscillations of stars (PLATO) mission is designed to combine precise photometric transit measurements with asteroseismology. Its long-duration observations are intended to detect planets at longer periods around bright stars and to improve estimates of stellar radii, masses, and ages. These stellar quantities are essential for deriving planetary properties.[^ch13_missions]

```{figure} _static/_chapter13/s23_05.png
:width: 75%
:align: center
:name: fig_ch13_s23_05

**Figure 46** Illustration of PLATO sky coverage and observing geometry (mission planning concept).
```


## Planet characterization from space

ESA's CHaracterising ExOPlanet Satellite (CHEOPS), launched on 18 December 2019, performs targeted high-precision photometry of selected stars. It can search for transits of planets previously detected with radial velocities, refine the radii of planets discovered by TESS and other surveys, and measure transit times to constrain gravitational interactions and search for additional planets.

```{figure} _static/_chapter13/s24_02.png
:width: 75%
:align: center
:name: fig_ch13_s24_02

**Figure 47** Artist's impression of CHEOPS.
```


ESA's Atmospheric Remote-Sensing Infrared Exoplanet Large-survey (Ariel) is designed to compare the atmospheres of approximately one thousand planets through transit, eclipse, and phase-curve observations, primarily with infrared spectroscopy and photometry. A large homogeneous sample permits statistical studies of atmospheric composition in relation to planetary mass, temperature, and host-star properties. Its launch schedule is subject to revision.[^ch13_missions]

```{figure} _static/_chapter13/s24_03.png
:width: 75%
:align: center
:name: fig_ch13_s24_03

**Figure 48** Artist's impression of Ariel.
```


The James Webb Space Telescope (JWST), a NASA, ESA, and CSA partnership, studies exoplanet atmospheres through near- and mid-infrared observations (approximately $0.6$–$28\ \mu\mathrm m$). It can measure molecular absorption and thermal emission through transit, eclipse, and phase-curve observations.

```{figure} _static/_chapter13/s25_03.png
:width: 75%
:align: center
:name: fig_ch13_s25_03

**Figure 49** The segmented primary mirror of the James Webb Space Telescope.
```

```{figure} _static/_chapter13/s25_02.png
:width: 75%
:align: center
:name: fig_ch13_s25_02

**Figure 50** Example of an infrared transmission spectrum obtained with JWST.
```

```{figure} _static/_chapter13/s25_04.png
:width: 75%
:align: center
:name: fig_ch13_s25_04

**Figure 51** The spectral region accessible to JWST compared with other wavelength ranges.
```


## Synergy between ground- and space-based observatories

Transit observations yield the orbital period and the ratio of planetary to stellar radius. Radial velocities yield the mass function, and for transiting systems the inclination is usually sufficiently well constrained to infer the mass. Together with an estimate of stellar mass and radius, these observations determine planetary mass, radius, and bulk density. Accurate atmospheric measurements and stellar characterization complement these quantities.

HARPS at the ESO $3.6\ \mathrm m$ telescope at La Silla was a pioneering high-precision radial-velocity instrument. ESPRESSO at the Very Large Telescope began science operations in 2018 and extended the precision achievable with stabilized optical spectroscopy. HARPS-N at the Telescopio Nazionale Galileo provides complementary high-precision spectroscopy in the Northern hemisphere, including follow-up of planets discovered by Kepler, K2, and TESS and targets of PLATO. The different facilities address different observables; their combination is what makes a physical characterization of extrasolar planets possible.

```{figure} _static/_chapter13/s26_02.png
:width: 75%
:align: center
:name: fig_ch13_s26_02

**Figure 52** Ground-based telescope infrastructure for high-precision spectroscopy.
```

```{figure} _static/_chapter13/s26_03.png
:width: 75%
:align: center
:name: fig_ch13_s26_03

**Figure 53** High-resolution radial-velocity instrumentation.
```

```{figure} _static/_chapter13/s26_04.png
:width: 75%
:align: center
:name: fig_ch13_s26_04

**Figure 54** Kepler, an example of the space photometry facilities complemented by ground-based spectroscopy.
```


[^ch13_history]: Wolszczan & Frail (1992), *Nature*, 355, 145–147, [doi:10.1038/355145a0](https://doi.org/10.1038/355145a0); Mayor & Queloz (1995), *Nature*, 378, 355–359, [doi:10.1038/378355a0](https://doi.org/10.1038/378355a0); [Nobel Prize in Physics 2019](https://www.nobelprize.org/prizes/physics/2019/summary/).
[^ch13_definition]: [IAU definition of a planet in the Solar System](https://www.iau.org/static/resolutions/Resolution_GA26-5-6.pdf); [Exoplanet](https://en.wikipedia.org/wiki/Exoplanet).
[^ch13_toi561]: Lacedelli et al. (2021), *Monthly Notices of the Royal Astronomical Society*, 501, 4148–4166, [doi:10.1093/mnras/staa3728](https://doi.org/10.1093/mnras/staa3728).
[^ch13_hz]: [Circumstellar habitable zone](https://en.wikipedia.org/wiki/Circumstellar_habitable_zone).
[^ch13_trappist]: Gillon et al. (2017), *Nature*, 542, 456–460, [doi:10.1038/nature21360](https://doi.org/10.1038/nature21360).
[^ch13_kepler]: [NASA Kepler mission](https://science.nasa.gov/mission/kepler/).
[^ch13_missions]: Mission references for further reading: [TESS](https://science.nasa.gov/mission/tess/), [PLATO](https://www.esa.int/Science_Exploration/Space_Science/Plato), [CHEOPS](https://www.esa.int/Science_Exploration/Space_Science/Cheops), [Ariel](https://www.esa.int/Science_Exploration/Space_Science/Ariel), and [JWST](https://science.nasa.gov/mission/webb/).
