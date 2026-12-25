(chapter16_cosmology)=

# Cosmology

:::{danger}
This page still needs substantial revision to match the content presented during the lectures
:::

> {sub-ref}`today` | {sub-ref}`wordcount-minutes` min read

**Cosmology** studies the structure and evolution of the Universe as a whole. Its observations sample different epochs because light travels at a finite speed. A galaxy is seen as it was when the photons received today were emitted. The interval between emission and reception is the **lookback time**. In an expanding universe, converting that interval into a distance requires specifying both the definition of distance and the expansion history. Deep images from the Hubble Space Telescope illustrate how observations of increasingly distant sources probe earlier stages of galaxy formation.[^ch16_textbooks]

```{figure} _static/_chapter16/deep_fields.png
:width: 94%
:align: center
:alt: Hubble deep fields arranged along a cosmic time axis
:name: fig_ch16_deep_fields

**Figure 1** Hubble deep-field observations placed on a lookback-time diagram. The galaxy candidates and instruments shown represent the state of the observations in 2011. NASA, ESA and A. Feild (STScI).[^ch16_deep_fields]
```

## The cosmological principle

On scales of a few megaparsecs, the distribution of matter is visibly uneven. The Milky Way and Andromeda belong to a group of galaxies, and on larger scales galaxies occupy clusters, sheets and filaments that surround underdense **voids**. In a galaxy redshift survey this arrangement is called the **cosmic web**. Redshift provides a radial coordinate for such a map. The angular footprint is set by the observing programme, and dust and stars in the Milky Way also restrict the directions in which galaxies can be readily identified.

```{figure} _static/_chapter16/local_group.png
:width: 60%
:align: center
:alt: Map locating the Milky Way and Andromeda in the Local Group
:name: fig_ch16_local_group

**Figure 2** The Local Group on megaparsec scales. The Milky Way and Andromeda are two of its principal galaxies.
```

```{figure} _static/_chapter16/sdss_web.png
:width: 73%
:align: center
:alt: Two wedges of galaxy redshifts showing filaments and voids
:name: fig_ch16_sdss_web

**Figure 3** A Sloan Digital Sky Survey redshift map containing roughly 70,000 galaxies in two wedges. Each point marks a galaxy. The radial coordinate is redshift, and the unplotted sectors lie outside the slices shown.
```

The **cosmological principle** assumes that, at a given cosmic time and on sufficiently large scales, the statistical properties of the matter distribution are independent of position (**homogeneity**) and direction (**isotropy**). A large enough averaging volume samples both filaments and voids. The density averaged over such volumes can be nearly uniform even when the pointwise density varies by orders of magnitude. The assumption concerns spatial statistics at a given epoch and allows the mean density and the population of galaxies to evolve with time.[^ch16_textbooks]

## Cosmological observations

In 1934 Edwin Hubble analysed counts of about 44,000 galaxies on photographic plates. Away from the region obscured by the Milky Way, the counts were broadly consistent with a uniform distribution at the scales sampled. The comparison depends on the limiting magnitude and on how that limit varies across the survey. In the ideal Euclidean case of a homogeneous population of equal-luminosity sources, the limiting distance scales as the inverse square root of the limiting flux. Since the sampled volume scales as the cube of that distance, the cumulative counts scale as $N(>F)\propto F^{-3/2}$. At large redshift, geometry and the evolution of the population enter the interpretation.[^ch16_counts]

```{figure} _static/_chapter16/two_degree_field.png
:width: 79%
:align: center
:alt: Two slices of the 2dF Galaxy Redshift Survey
:name: fig_ch16_two_degree_field

**Figure 4** The 2dF Galaxy Redshift Survey. This four-degree slice contains 82,821 galaxies, as marked in the figure.
```

The statistics of extragalactic radio sources, faint galaxies and the diffuse X-ray background supply additional checks of isotropy after foregrounds and observational selection are accounted for. Isotropy about our position alone can also occur in a spherically symmetric distribution with a radial density gradient centred on us. To infer homogeneity from isotropy one also needs the **Copernican assumption** that our position is typical, or independent observations that constrain large radial gradients.

Estimates of the ages of the oldest stars and globular clusters provide a lower bound on the cosmic age. Their uncertainties make an age near $15\ \mathrm{Gyr}$ an approximate reference value in historical comparisons. Observations of low-metallicity ionized gas allow an extrapolation to a primordial helium mass fraction $Y_{\mathrm p}\simeq0.25$. A successful cosmological model must account for the light-element abundances, the observed predominance of matter over antimatter, the relation between galaxy redshift and distance, and the nearly thermal cosmic microwave background.[^ch16_textbooks][^ch16_bbn]

## Olbers' paradox

In an infinitely old, static universe uniformly filled with stars that continue to shine, almost every line of sight would eventually meet a stellar photosphere. The analogy is a forest that extends without limit. Even when the trees are spaced apart, a sufficiently long sightline intercepts a trunk. The fraction of sky covered by stellar disks would approach unity, and the sky would have a surface brightness comparable to that of a typical stellar photosphere. The Sun provides a familiar scale.

```{figure} _static/_chapter16/forest.png
:width: 37%
:align: center
:alt: A dense stand of trees with trunks blocking distant sightlines
:name: fig_ch16_forest

**Figure 5** Lines of sight in a dense forest usually end on a tree trunk. The probability of encountering one increases with the distance available along the sightline.
```

```{figure} _static/_chapter16/olbers.png
:width: 45%
:align: center
:alt: Sightlines from an observer terminating at stars
:name: fig_ch16_olbers

**Figure 6** The same argument applied to stellar photospheres in an idealized static and eternal universe.
```

The same result can be seen by considering a spherical shell of radius $r$ and thickness $\mathrm dr$. For stellar number density $n_\star$ and luminosity $L_\star$, the number of sources grows as $4\pi r^2n_\star\,\mathrm dr$, while the flux of each falls as $L_\star/(4\pi r^2)$. Before accounting for occultation, the contribution per unit radial distance is therefore independent of $r$. Dust absorbs visible light and reradiates the absorbed energy. In an eternal steady state it cannot serve as a permanent energy sink. In the real Universe the luminous population has a finite history, so only light within our past light cone can contribute. Expansion also reduces the received photon energies and arrival rates. The darkness of the optical night sky is compatible with a universe that is spatially infinite.[^ch16_textbooks]

## The Hubble–Lemaître law

Let $\lambda_{\mathrm{em}}$ be the rest wavelength of an identified spectral feature and $\lambda_{\mathrm{obs}}$ its measured wavelength. The **redshift** is

$$
z=\frac{\lambda_{\mathrm{obs}}-\lambda_{\mathrm{em}}}{\lambda_{\mathrm{em}}}.
$$

Lemaître derived the linear recession law in an expanding cosmological model in 1927. Hubble demonstrated the empirical relation in 1929 with galaxy distances and radial velocities. For nearby galaxies in the smooth expansion, with $z\ll1$, the relation is

$$
v_{\mathrm{rec}}\simeq cz \simeq H_0 d,
$$

where $c$ is the speed of light, $d$ is the distance and $H_0$ is the present value of the Hubble parameter. A galaxy's **peculiar velocity** is its motion relative to the local mean expansion. To first order, its line-of-sight component adds to the observed $cz$, after correcting for the observer's motion. The Virgo Cluster illustrates the distinction. Its galaxies have a spread of velocities about the cluster mean, and the cluster's bulk motion can also shift that mean away from the value predicted solely by its distance.[^ch16_textbooks]

```{figure} _static/_chapter16/virgo.png
:width: 63%
:align: center
:alt: Schematic velocity–distance diagram showing a cluster of points with velocity scatter
:name: fig_ch16_virgo

**Figure 7** Schematic velocity–distance relation. The grouping illustrates the spread in line-of-sight velocities of galaxies in a cluster such as Virgo.
```

For a homogeneous expansion with scale factor $a(t)$, the proper separation of two comoving points is $d(t)=a(t)\chi$, with $\chi$ their fixed comoving separation. Differentiation gives $v_{\mathrm{rec}}=\dot d=H(t)d$ and $H(t)=\dot a/a$. The cosmological redshift obeys $1+z=a(t_0)/a(t_{\mathrm{em}})$. The expression $cz$ is a useful local approximation. At substantial redshift the observed wavelength ratio measures the stretching of the Universe during the photon's journey.

The surface of an inflating balloon illustrates the absence of a preferred centre on a homogeneous expanding surface. Observers at different marks all see the separation between other marks grow, with a larger rate of increase for larger separations. The intrinsic two-dimensional surface is the analogue of space. The centre of the physical balloon lies outside that surface, and gravitationally bound systems need not grow with the scale factor.

```{figure} _static/_chapter16/balloon.png
:width: 67%
:align: center
:alt: Four progressively larger balloons with marks on the surface
:name: fig_ch16_balloon

**Figure 8** Expansion of a balloon surface. The distances between pairs of marks increase as the balloon inflates.
```

The inverse $H_0^{-1}$ is the **Hubble time**. For $H_0=70\ \mathrm{km\,s^{-1}\,Mpc^{-1}}$, it is about $14\ \mathrm{Gyr}$. The actual age depends on the full evolution of $H$. With $a(t_0)=1$ and the hot Big Bang model extrapolated to $a=0$, it is

$$
t_0=\int_0^1\frac{\mathrm da}{aH(a)}
=\int_0^\infty\frac{\mathrm dz}{(1+z)H(z)}.
$$

A model with $a\propto t$ gives $t_0=H_0^{-1}$ because the scale factor grows at a constant absolute rate $\dot a$. A constant fractional rate $H$ instead gives exponential growth.

## The accelerating expansion of the Universe

Type Ia supernovae can be used as **standardizable candles**. Their peak luminosities are inferred from calibrated relations that account for the shape and colour of their light curves. If $L$ is the inferred luminosity and $F$ the corresponding flux, the **luminosity distance** is defined by $F=L/(4\pi d_L^2)$. The distance modulus $\mu=5\log_{10}(d_L/10\ \mathrm{pc})$ can then be plotted against the host redshift. The nearby part of this diagram constrains $H_0$ when the absolute magnitude scale is calibrated. For example, the Hubble Space Telescope Key Project reported $H_0=(72\pm8)\ \mathrm{km\,s^{-1}\,Mpc^{-1}}$ in 2001 by combining several Cepheid-calibrated indicators, including Type Ia supernovae.[^ch16_key_project]

At larger redshift the shape of the diagram depends on the expansion history. The distant supernovae measured in the late 1990s were fainter, and hence at greater luminosity distances, than expected in comparable decelerating models with matter and no cosmological constant. The observations provided evidence for **accelerated expansion**, $\ddot a>0$, in the recent Universe. Saul Perlmutter, Brian P. Schmidt and Adam G. Riess shared the 2011 Nobel Prize in Physics for this discovery.[^ch16_acceleration]

The supernova SCP-0401 illustrates the extension of this method to earlier epochs. Its host redshift was measured to be $z=1.713\pm0.007$ and Hubble Space Telescope spectroscopy supported the Type Ia classification. High-redshift events of this kind extend the test of the distance–redshift relation into the epoch when matter still dominated the expansion dynamics.[^ch16_rubin]

```{figure} _static/_chapter16/supernovae.png
:width: 87%
:align: center
:alt: Type Ia supernova distance modulus plotted against redshift
:name: fig_ch16_supernovae

**Figure 9** Type Ia supernova Hubble diagram compiled by Rubin et al. (2013). SCP-0401 is the point labelled “This Work” at $z\simeq1.71$.[^ch16_rubin]
```

## Cosmic microwave background radiation

A hot, dense early Universe would contain radiation close to thermal equilibrium with matter. In the late 1940s the hot Big Bang calculations of George Gamow, Ralph Alpher and Robert Herman led to predictions of a relic radiation field cooled by expansion to a temperature of a few kelvin. Arno Penzias and Robert Wilson detected an excess microwave antenna temperature in 1965 and shared part of the 1978 Nobel Prize in Physics for the discovery of the **cosmic microwave background** (CMB).[^ch16_cmb_history]

The *Far Infrared Absolute Spectrophotometer* (FIRAS) aboard NASA's Cosmic Background Explorer (COBE) measured a spectrum extremely close to a blackbody. A synthesis of precision measurements gives $T_0=2.72548\pm0.00057\ \mathrm K$. Cosmic expansion stretches photon wavelengths in proportion to $a$ and preserves the blackbody form while lowering the temperature according to $T(z)=T_0(1+z)$. The COBE all-sky microwave signal includes foreground emission from the Galaxy and a large dipole arising mainly from the Solar System's motion relative to the CMB. The scale of this dipole, $\Delta T/T\sim10^{-3}$, is much larger than that of the primordial fluctuations.[^ch16_fixsen]

```{figure} _static/_chapter16/cobe.png
:width: 54%
:align: center
:alt: Drawing of COBE and the locations of its instruments
:name: fig_ch16_cobe

**Figure 10** The COBE spacecraft. FIRAS measured the CMB spectrum, and the Differential Microwave Radiometers (DMR) measured large-scale anisotropies.
```

```{figure} _static/_chapter16/cobe_foreground.png
:width: 67%
:align: center
:alt: All-sky map with bright emission along the plane of the Milky Way
:name: fig_ch16_cobe_foreground

**Figure 11** Diffuse all-sky emission with strong Galactic foregrounds. The bright horizontal band traces the Milky Way. Foregrounds must be modelled or masked for CMB anisotropy measurements.
```

```{figure} _static/_chapter16/cmb_spectrum.png
:width: 57%
:align: center
:alt: Microwave background intensity versus wavenumber following a blackbody curve
:name: fig_ch16_cmb_spectrum

**Figure 12** Spectral intensity of the cosmic microwave background. The data follow a blackbody spectrum near $2.725\ \mathrm K$. The horizontal axis is wavenumber in $\mathrm{cm^{-1}}$.
```

## Anisotropies in the CMB

Once the dipole and foregrounds are removed, the sky shows temperature fluctuations of order $\Delta T/T\sim10^{-5}$. COBE detected these **anisotropies** on large angular scales. John C. Mather and George F. Smoot received the 2006 Nobel Prize in Physics for the blackbody form and anisotropy of the CMB. NASA's Wilkinson Microwave Anisotropy Probe (WMAP, 2001–2010) and ESA's Planck mission (2009–2013) mapped the fluctuations at higher angular resolution.[^ch16_cmb_missions]

```{figure} _static/_chapter16/cmb_anisotropies.png
:width: 57%
:align: center
:alt: False-colour all-sky map of microwave temperature variations
:name: fig_ch16_cmb_anisotropies

**Figure 13** False-colour view of microwave background anisotropies. Colours encode temperature differences across the sky.
```

```{figure} _static/_chapter16/cmb_resolution.png
:width: 88%
:align: center
:alt: Same sky region shown at COBE, WMAP and Planck angular resolution
:name: fig_ch16_cmb_resolution

**Figure 14** Anisotropy measurements at the angular resolutions of COBE, WMAP and Planck. Finer angular resolution reveals structure on smaller scales.
```

The **angular power spectrum** measures the variance of the temperature pattern as a function of spherical-harmonic multipole $\ell$. An angular scale of order $180^\circ/\ell$ corresponds to a multipole $\ell$. The series of peaks is chiefly the imprint of acoustic oscillations in the coupled photon–baryon plasma before photons decoupled. The position of the first peak constrains the angle subtended by the sound horizon at last scattering. The relative heights of the peaks and the strength of the damping on small scales constrain the baryon and dark matter densities and other cosmological parameters. This is how a temperature map can be used to distinguish cosmological models.[^ch16_textbooks][^ch16_planck]

```{figure} _static/_chapter16/cmb_power.png
:width: 77%
:align: center
:alt: Angular power spectrum with a prominent first peak and several smaller peaks
:name: fig_ch16_cmb_power

**Figure 15** Temperature power spectrum measured by WMAP and other CMB experiments. Increasing multipole $\ell$ corresponds to decreasing angular scale.
```

## The $\Lambda$ cold dark matter model

The **$\Lambda$CDM model** is often called the concordance model because a common set of parameters explains several independent classes of observation. It uses general relativity on cosmological scales and, in its standard six-parameter form, assumes spatial flatness. Today most of the mass–energy density is in three components.

- **Dark energy** is represented by a positive cosmological constant $\Lambda$. It acts as a homogeneous contribution with constant energy density $\epsilon_\Lambda$ and pressure $p_\Lambda=-\epsilon_\Lambda$. Its negative pressure allows $\ddot a$ to become positive once this contribution is large enough.
- **Cold dark matter** consists of matter whose random motions are non-relativistic early enough for small-scale density perturbations to grow. It contributes to gravitational lensing, the dynamics of galaxies and clusters, the acoustic peak pattern, and the formation of the cosmic web.
- **Baryonic matter** includes the ordinary matter in stars, gas and other astrophysical objects. Baryons account for about $5\%$ of the total present density and are part of the total matter fraction $\Omega_{\mathrm m}$.

The present density parameters are ratios to the critical mass density $\rho_{\mathrm{crit},0}=3H_0^2/(8\pi G)$, with energy densities divided by $c^2$ when expressed in mass units. In the flat model, the expansion can be approximated by

$$
\frac{H^2(a)}{H_0^2} \simeq
\Omega_{\mathrm r}a^{-4}+\Omega_{\mathrm m}a^{-3}+\Omega_\Lambda .
$$

Here $\Omega_{\mathrm r}$ describes radiation, which is essential in the early Universe despite its small present contribution. The simple scalings assume that each species is either fully relativistic or non-relativistic over the interval considered. Matter dilutes with volume as $a^{-3}$, whereas radiation also loses energy through redshift, giving the extra factor $a^{-1}$.

The following values apply to the flat base $\Lambda$CDM fit to the **Planck 2018** temperature, polarization and CMB lensing data. The uncertainties are approximately $68\%$ credible intervals within that model. The reionization redshift is an effective midpoint in the fitted ionization history.[^ch16_planck]

| Quantity | Symbol | Planck 2018 |
| --- | --- | --- |
| Present expansion rate | $H_0$ | $67.36\pm0.54\ \mathrm{km\,s^{-1}\,Mpc^{-1}}$ |
| Dark energy density parameter | $\Omega_\Lambda$ | $0.6847\pm0.0073$ |
| Total matter density parameter | $\Omega_{\mathrm m}$ | $0.3153\pm0.0073$ |
| Age of the Universe | $t_0$ | $13.797\pm0.023\ \mathrm{Gyr}$ |
| Redshift of photon decoupling | $z_*$ | $1089.92\pm0.25$ |
| Effective redshift of reionization | $z_{\mathrm{re}}$ | $7.67\pm0.73$ |

```{figure} _static/_chapter16/cosmic_inventory.png
:width: 68%
:align: center
:alt: Two historical pie charts comparing estimated matter and dark energy fractions
:name: fig_ch16_cosmic_inventory

**Figure 16** Historical estimates of the present cosmic inventory before and after the first Planck results. The percentages illustrate the revision at that time. The table gives a subsequent fit from the 2018 release.
```

Modified Newtonian dynamics (MOND) is an example of a proposal motivated by galactic dynamics. To be tested as a cosmology it needs a relativistic formulation with predictions for lensing, the CMB and the growth of structure. These observations test the model across scales much larger than those of individual galaxy rotation curves.

## The Big Bang and the earliest epochs

The **hot Big Bang** describes an expanding Universe that was hotter and denser in the past. Extrapolating the classical homogeneous solutions of general relativity back to $a=0$ leads to a singularity. Near the Planck time, about $5\times10^{-44}\ \mathrm s$, quantum gravitational effects are expected to matter. The singularity therefore marks the limit of that classical extrapolation. A unified description of gravity and the other interactions at these energies remains hypothetical.[^ch16_textbooks]

**Inflation** is a proposed period of accelerated expansion at very early times. Timelines sometimes place its onset near $10^{-36}\ \mathrm s$, but the epoch and duration depend on the inflationary model. During inflation, distances can increase sufficiently fast for perturbation wavelengths to exceed the Hubble radius $c/H$. The amplitude of the primordial curvature perturbation then remains approximately constant on those scales in simple models. Regions seen far apart today could have had a common causal history before inflation stretched their separation. This mechanism seeds the perturbations that later contribute to the CMB anisotropies and the growth of structure. The hot plasma of the subsequent phase forms as energy in the inflationary sector is transferred to particles through **reheating**.[^ch16_textbooks][^ch16_planck]

```{figure} _static/_chapter16/inflation.png
:width: 74%
:align: center
:alt: Schematic sequence beginning with inflation and ending with galaxies
:name: fig_ch16_inflation

**Figure 17** An illustration of inflation followed by the hot expanding phase and the eventual formation of galaxies. The widths are schematic.
```

At temperatures corresponding to electroweak energies, the thermal plasma enters the phase in which the weak and electromagnetic interactions take their familiar distinct forms. Particles were already present in the hot plasma. The time at which dark matter acquired its relic abundance depends on its underlying physics. The inferred fraction of the matter budget in dark matter, about five sixths, gives no date for that process.

## The hadron and lepton epochs

In the hot plasma, reactions created and annihilated particle–antiparticle pairs. For example, two photons can produce an electron and a positron if their centre-of-mass energy reaches $2m_ec^2$. A thermal photon distribution contains a range of energies. As the temperature falls well below $m_ec^2/k_{\mathrm B}$, production becomes rare and the equilibrium abundance of pairs falls rapidly. The same distinction between a threshold for an individual reaction and a thermal abundance applies to heavier species.

As the Universe cooled through the transition governed by the strong interaction, quarks became confined into **hadrons**, including protons and neutrons. This occurred at temperatures of order $10^{12}\ \mathrm K$ and cosmic times of order $10^{-5}$–$10^{-4}\ \mathrm s$. Most baryons and antibaryons then annihilated in pairs. A small net excess survived. Its magnitude is expressed by the ratio of net baryon number density to relic photon number density after electron–positron annihilation, $\eta\simeq6\times10^{-10}$. The mechanism that produced the asymmetry, called **baryogenesis**, remains undetermined.[^ch16_bbn]

At temperatures of order a few MeV and times of order a second, weak reactions became too slow to keep neutrinos in thermal contact with the plasma. This **neutrino decoupling** left a relic neutrino background. The reactions interconverting protons and neutrons also became inefficient as the Universe expanded. The neutron-to-proton ratio then continued to fall, chiefly through the beta decay of free neutrons. Decoupling and weak freeze-out were related consequences of reaction rates falling relative to the expansion rate.

## The formation of helium

During the first few minutes, at temperatures of order $10^9\ \mathrm K$, protons and neutrons could assemble into light nuclei. The first step was radiative capture,

$$
p+n\longrightarrow{}^{2}\mathrm H+\gamma .
$$

At earlier times, photons in the high-energy tail of the photon distribution readily dissociated deuterium. Once this **deuterium bottleneck** lifted, reactions involving deuterium rapidly built helium-4. Most of the surviving neutrons ended up bound in helium-4. Deuterium and helium-3 remained in trace amounts. A small abundance of mass-seven nuclei was also produced, in part as beryllium-7 that later decayed to lithium-7.[^ch16_bbn]

The helium abundance can be estimated by taking approximately one neutron for every seven protons when efficient nucleosynthesis begins. Consider 14 protons and 2 neutrons. Two protons and both neutrons form one $^{4}\mathrm{He}$ nucleus, leaving 12 protons to become hydrogen nuclei. Neglecting small binding-energy corrections, four of the original 16 nucleons are in helium. Equivalently,

$$
Y_{\mathrm p}\simeq\frac{2(n/p)}{1+n/p}\simeq\frac{4}{16}=0.25 .
$$

This is a **mass fraction** of the baryonic matter. In this example the ratio by number of helium nuclei to hydrogen nuclei is $1:12$. The lack of stable nuclei with mass number 5 or 8, along with rapid cooling and dilution, suppressed the production of heavier nuclei. The calculated helium and deuterium abundances agree broadly with observations. The inferred primordial lithium-7 abundance remains lower than the standard prediction.[^ch16_bbn]

```{figure} _static/_chapter16/mass_gaps.png
:width: 70%
:align: center
:alt: Drawings of deuterium, helium-4 and the unstable mass-five nuclei lithium-5 and helium-5
:name: fig_ch16_mass_gaps

**Figure 18** Examples of stable light nuclei and unstable mass-five nuclei. The lack of a stable nucleus with five nucleons limits the reaction paths beyond helium-4.
```

## Radiation era, matter era and the formation of structure

The Universe is **radiation dominated** when $\rho_{\mathrm r}>\rho_{\mathrm m}$. Since $\rho_{\mathrm r}/\rho_{\mathrm m}$ falls as $a^{-1}$, the two densities eventually became equal. In the Planck cosmology, **matter–radiation equality** occurred near $z\simeq3400$, about $5\times10^4$ years into the expansion. The photon temperature was then about $9.3\times10^3\ \mathrm K$. The plasma was still ionized and photons scattered frequently from free electrons.[^ch16_planck]

**Recombination** came later, during the matter era. As the temperature fell to about $3000\ \mathrm K$, electrons and protons formed neutral hydrogen in large numbers. The decrease in the free-electron density made the medium transparent to the background photons. Most CMB photons observed today last scattered around $z\simeq1090$, approximately $380{,}000$ years after the Big Bang. The CMB is a record of this last-scattering epoch. The nuclei in these atoms had already formed during primordial nucleosynthesis.[^ch16_textbooks][^ch16_planck]

Before recombination, photons exerted pressure on the baryons through scattering from free electrons. Cold dark matter, which did not participate in this coupling, could begin to develop gravitational potential wells. Perturbations on scales within the Hubble radius grew only slowly during radiation domination and more efficiently during the matter era. After recombination the baryonic gas could fall more readily into these potential wells. The subsequent formation of stars and galaxies produced ultraviolet photons that gradually reionized the intergalactic hydrogen. The matter era was eventually followed by an epoch in which dark energy dominates.

```{figure} _static/_chapter16/matter_era.png
:width: 94%
:align: center
:alt: An illustrated timeline from inflation through CMB last scattering to present-day structures
:name: fig_ch16_matter_era

**Figure 19** Selected epochs in cosmic history. The sequence identifies photon decoupling near $380{,}000$ years and the later growth of the cosmic web. ESA.[^ch16_cosmic_history]
```

## The future of the Universe

The future expansion depends on the matter and dark energy densities, on spatial curvature, and on how dark energy evolves. If dark energy is a positive cosmological constant, as in the fitted flat $\Lambda$CDM model, expansion continues indefinitely. Matter becomes increasingly dilute, and $H$ approaches $H_0\sqrt{\Omega_\Lambda}$ as the scale factor grows. Gravitationally bound systems remain locally bound.

On stellar timescales the supply of cold gas for star formation declines as gas is consumed, heated or expelled. After $10^{11}$ years many of the stars shining today will have used up their nuclear fuel. The lowest-mass stars have predicted lifetimes that can exceed $10^{12}$ years. A cold, faint Universe is the long-term expectation in this model, with the transition to remnant populations taking place over a wide range of times.[^ch16_textbooks]

```{figure} _static/_chapter16/possible_futures.png
:width: 79%
:align: center
:alt: Four schematic expansion histories extending from the past into the future
:name: fig_ch16_possible_futures

**Figure 20** Schematic histories for a recollapsing universe, a critical matter-only model, a coasting model and a model with accelerated expansion. The horizontal line marks the present in each example. Pearson Education/Addison Wesley.
```

## The search for dark energy

The **expansion history** determines how distances depend on redshift. The **growth history** determines how the statistical amplitude of density fluctuations changes with time. A model of dark energy or a modification of general relativity can match one observable while giving distinct predictions for the other. Measuring both histories provides a test of the connection between the expansion and gravitational clustering.

NASA's **Nancy Grace Roman Space Telescope**, formerly called the Wide Field Infrared Survey Telescope (WFIRST), launched on 30 August 2026. Its wide-field near-infrared surveys are designed to study Type Ia supernova distances, weak lensing and galaxy clustering.[^ch16_roman]

```{figure} _static/_chapter16/roman.png
:width: 67%
:align: center
:alt: Artist’s impression of the Roman Space Telescope with the Galactic plane behind it
:name: fig_ch16_roman

**Figure 21** Artist’s impression of the Nancy Grace Roman Space Telescope, formerly WFIRST.[^ch16_roman]
```

ESA's **Euclid**, launched on 1 July 2023, uses galaxy shapes to study weak gravitational lensing and measures the distribution of galaxies through imaging and spectroscopy. The distortion of galaxy images traces the intervening matter. Spectroscopic redshifts allow measurements of galaxy clustering, including the characteristic separation associated with baryon acoustic oscillations. This separation provides a calibrated length scale for testing the expansion history.[^ch16_euclid]

```{figure} _static/_chapter16/euclid.png
:width: 71%
:align: center
:alt: Artist’s impression of Euclid against a field of galaxies
:name: fig_ch16_euclid

**Figure 22** Artist’s impression of ESA’s Euclid spacecraft.[^ch16_euclid]
```

Euclid and Roman access overlapping observables through different instruments and survey strategies. Their surveys allow comparisons of geometric and growth measurements and checks on observational systematics.

[^ch16_textbooks]: H. Karttunen et al. (eds.), *Fundamental Astronomy*, 6th ed. (Springer, 2017), [Chapter 20, Cosmology](https://doi.org/10.1007/978-3-662-53045-0_20). A. Hanslmeier, *Introduction to Astronomy and Astrophysics* (Springer, 2023), [Chapter 15, Cosmology](https://doi.org/10.1007/978-3-662-64637-3_15). M. A. Seeds, D. E. Backman and E. Wegryn, *Foundations of Astronomy*, 15th ed. (Cengage, 2026), Chapter 17, Modern Cosmology. C. Barbieri and I. Bertini, *Fundamentals of Astronomy*, 2nd ed. (CRC Press, 2021), Chapters 9 and 17.
[^ch16_deep_fields]: NASA, ESA and A. Feild (STScI), with G. Illingworth, R. Bouwens and the HUDF09 Team, [Hubble Probes the Early Universe](https://science.nasa.gov/asset/hubble/hubble-probes-the-early-universe/), 2011.
[^ch16_counts]: E. Hubble, [The Distribution of Extra-Galactic Nebulae](https://doi.org/10.1086/143517), *ApJ* **79**, 8 (1934).
[^ch16_key_project]: W. L. Freedman et al., [Final Results from the Hubble Space Telescope Key Project to Measure the Hubble Constant](https://doi.org/10.1086/320638), *ApJ* **553**, 47–72 (2001).
[^ch16_acceleration]: A. G. Riess et al., [Observational Evidence from Supernovae for an Accelerating Universe and a Cosmological Constant](https://doi.org/10.1086/300499), *AJ* **116**, 1009–1038 (1998). S. Perlmutter et al., [Measurements of $\Omega$ and $\Lambda$ from 42 High-Redshift Supernovae](https://doi.org/10.1086/307221), *ApJ* **517**, 565–586 (1999). [Nobel Prize in Physics 2011](https://www.nobelprize.org/prizes/physics/2011/summary/).
[^ch16_rubin]: D. Rubin et al., [Precision Measurement of the Most Distant Spectroscopically Confirmed Supernova Ia with the Hubble Space Telescope](https://arxiv.org/abs/1205.3494), *ApJ* **763**, 35 (2013).
[^ch16_cmb_history]: A. A. Penzias and R. W. Wilson, [A Measurement of Excess Antenna Temperature at 4080 Mc/s](https://doi.org/10.1086/148307), *ApJ* **142**, 419–421 (1965). [Nobel Prize in Physics 1978](https://www.nobelprize.org/prizes/physics/1978/summary/).
[^ch16_fixsen]: D. J. Fixsen, [The Temperature of the Cosmic Microwave Background](https://doi.org/10.1088/0004-637X/707/2/916), *ApJ* **707**, 916–920 (2009).
[^ch16_cmb_missions]: [Nobel Prize in Physics 2006](https://www.nobelprize.org/prizes/physics/2006/summary/). NASA, [Wilkinson Microwave Anisotropy Probe](https://map.gsfc.nasa.gov/). ESA, [Planck](https://www.esa.int/Science_Exploration/Space_Science/Planck).
[^ch16_planck]: Planck Collaboration, [Planck 2018 results. VI. Cosmological parameters](https://doi.org/10.1051/0004-6361/201833910), *A&A* **641**, A6 (2020), Table 2, column TT,TE,EE+lowE+lensing.
[^ch16_bbn]: B. D. Fields, P. Molaro and S. Sarkar, [Big Bang Nucleosynthesis](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-bbang-nucleosynthesis.pdf), *Review of Particle Physics* (2024).
[^ch16_cosmic_history]: ESA, [The history of the Universe](https://www.esa.int/media/the-history-of-the-universe).
[^ch16_euclid]: ESA, [Euclid](https://www.esa.int/Science_Exploration/Space_Science/Euclid) and [launch announcement](https://www.esa.int/Science_Exploration/Space_Science/Euclid/ESA_s_Euclid_lifts_off_on_quest_to_unravel_the_cosmic_mystery_of_dark_matter_and_dark_energy).
[^ch16_roman]: NASA, [Nancy Grace Roman Space Telescope](https://science.nasa.gov/mission/roman-space-telescope/) and [launch record](https://science.nasa.gov/mission/roman-space-telescope/roman-launch/).
