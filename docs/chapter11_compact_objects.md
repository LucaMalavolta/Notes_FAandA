(chapter11_compact_objects)=

# Compact Objects

:::{danger}
This page still needs substantial revision to match the content presented during the lectures
:::

> {sub-ref}`today` | {sub-ref}`wordcount-minutes` min read

When a star loses its envelope or its core collapses, the remnant can contain a mass comparable to the Sun's within a radius comparable to the Earth's, or even within the size of a city. We call white dwarfs, neutron stars, and black holes **compact objects**. In the first two, the pressure of dense matter supports a material star. A black hole is identified by its event horizon. The paths in {ref}`Figure 1 <fig_ch11_stellar_remnants>` show how these three outcomes fit into stellar evolution. The boundaries between them depend on what happens to the core and how much mass the star loses.[^ch11_remnants]

```{figure} _static/_chapter11/fig01_stellar_remnants.png
:width: 90%
:align: center
:name: fig_ch11_stellar_remnants
:alt: Paths from main-sequence stars to white dwarfs, neutron stars, and black holes

**Figure 1** Schematic stellar evolution. Low- and intermediate-mass stars can leave white dwarfs after shedding their envelopes. Massive stars can pass through a red or blue supergiant phase, a luminous blue variable phase, or a stripped Wolf–Rayet stage before core collapse. Credit Encyclopædia Britannica.
```

## Degenerate matter

In an ordinary, dilute gas the pressure depends on the number density and temperature, $P=nk_{\rm B}T$. Thermal motion supplies the momentum transferred across a surface within the gas. In stellar interiors atoms are largely ionised, so ions and free electrons both contribute to the gas pressure, and radiation supplies an additional pressure. Ionisation and degeneracy describe different properties. An ionised plasma can have classical electron statistics.

```{figure} _static/_chapter11/fig02_particles.png
:width: 47%
:align: center
:name: fig_ch11_particles
:alt: Electron, proton, and neutron with charges and masses relative to the electron

**Figure 2** Electric charges in units of the elementary charge and masses in units of the electron mass. Electrons, protons, and neutrons are spin-$1/2$ fermions.
```

Compression increases the number of electrons per unit volume. By the **Pauli exclusion principle**, two electrons cannot occupy the same quantum state. Even at zero temperature, the electrons therefore fill momentum states up to the **Fermi momentum**,

$$
p_{\rm F}=\hbar(3\pi^2 n_e)^{1/3},
\qquad n_e=\frac{\rho}{\mu_e m_{\rm u}},
$$

where $n_e$ is the electron number density, $m_{\rm u}$ is the atomic mass unit, and $\mu_e$ is the mean mass per free electron in units of $m_{\rm u}$. Compressing the gas forces electrons to occupy states of higher momentum. These momenta produce a pressure even in the cold limit. The electron gas is strongly degenerate when $k_{\rm B}T\ll E_{\rm F}$, where $E_{\rm F}$ is the kinetic energy at $p_{\rm F}$. In that limit the leading pressure depends on density and composition, with small thermal corrections.[^ch11_degeneracy]

```{figure} _static/_chapter11/fig03_matter_regimes.png
:width: 93%
:align: center
:name: fig_ch11_matter_regimes
:alt: Schematics of atoms, electrons and ions, and neutron-rich matter

**Figure 3** Three schematic particle pictures. From left to right, they show atoms in a gas, ions and electrons in an ionised plasma, and neutrons in dense matter. They illustrate the constituents. The criterion for degeneracy follows from the occupation of quantum states.
```

:::{note}
Degeneracy pressure is a consequence of quantum statistics and exists for a gas of non-interacting fermions. Coulomb forces affect charged matter, for example by ordering ions into a crystal. In neutron-star matter, the exclusion principle also applies to neutrons, and interactions between nucleons make a substantial contribution to the pressure.
:::

At sufficiently high density, electron capture converts protons into neutrons. A collapsing stellar core can thus reach a regime in which the electrons no longer provide the principal support and the dense matter is mostly neutron-rich. We first examine the objects in which electron degeneracy is sufficient to support the remnant.

## White dwarfs

### The discovery of white dwarfs

Sirius was known to have an unseen companion from the deviations of its proper motion. Alvan Graham Clark resolved **Sirius B** in 1862. It lies close on the sky to Sirius A and is about $10^4$ times fainter in visible light, a difference of roughly ten magnitudes. The contrast makes spectroscopy difficult. In {ref}`Figure 4 <fig_ch11_sirius>` the bright source is saturated, and the spikes and rings are diffraction features of the telescope. Sirius B is the small source below and to the left.[^ch11_sirius]

```{figure} _static/_chapter11/fig04_sirius.png
:width: 49%
:align: center
:name: fig_ch11_sirius
:alt: Sirius A with diffraction spikes and the much fainter Sirius B below and to the left

**Figure 4** Hubble visible-light image of Sirius A and B. The saturated image of Sirius A gives an apparent size set by the optics and detector. Credit NASA, ESA, H. Bond, and M. Barstow.
```

The spectrum obtained in 1915 showed that Sirius B was hot despite its faintness. Modern fits to its hydrogen Balmer lines give an effective temperature of roughly $24\,000$–$25\,000\ \mathrm{K}$. At a known distance, the bolometric luminosity and effective temperature give the radius through $L=4\pi R^2\sigma T_{\rm eff}^4$. A high temperature and low luminosity imply a small radiating area. The orbit gives a mass close to $1M_\odot$, so a radius comparable to the Earth's requires a very high mean density.

```{figure} _static/_chapter11/fig05_sirius_balmer_lines.png
:width: 80%
:align: center
:name: fig_ch11_sirius_balmer_lines
:alt: Optical spectrum of Sirius B with broad hydrogen lines and three model fits

**Figure 5** The Balmer absorption profiles of Sirius B constrain $T_{\rm eff}$ and surface gravity. The fits use different prescriptions for hydrogen line broadening in a dense atmosphere.
```

:::{note}
Light climbing out of Sirius B's gravitational field is shifted towards **longer** wavelengths. Adams attempted to measure this gravitational redshift in 1925. Modern Hubble spectroscopy yields an equivalent redshift velocity of about $80\ \mathrm{km\,s^{-1}}$, substantially above the early estimate. In the weak-field limit the fractional shift is $\Delta\lambda/\lambda\simeq GM/(Rc^2)$. The gravitational contribution is obtained after accounting for the systemic and orbital Doppler shifts.[^ch11_sirius_redshift]
:::

### Structure and the mass–radius relation

A white dwarf is the exposed core of a star that has lost most of its envelope. In its interior the ions supply nearly all the mass and the degenerate electrons supply most of the pressure. As in {ref}`chapter10_stellar_structure_and_evolution`, the pressure gradient balances gravity. In a white dwarf that gradient can persist as the object cools because the electrons remain degenerate. For a spherical object the mean density and the Newtonian escape speed are

$$
\bar\rho=\frac{3M}{4\pi R^3},
\qquad
v_{\rm esc}=\left(\frac{2GM}{R}\right)^{1/2}.
$$

```{figure} _static/_chapter11/fig06_white_dwarf_earth.png
:width: 69%
:align: center
:name: fig_ch11_white_dwarf_earth
:alt: Earth and a white dwarf drawn at comparable radii

**Figure 6** A white dwarf of $1M_\odot$ and radius $5\,800\ \mathrm{km}$ has a size comparable to the Earth's. The mass difference is about a factor of $333\,000$.
```

| Object | Mass | Radius | Mean density | Escape speed |
| --- | ---: | ---: | ---: | ---: |
| Earth | $3.0\times10^{-6}M_\odot$ | $6\,371\ \mathrm{km}$ | $5.51\times10^3\ \mathrm{kg\,m^{-3}}$ | $11.2\ \mathrm{km\,s^{-1}}\simeq 3.7\times10^{-5}c$ |
| White dwarf (example) | $1.0M_\odot$ | $5\,800\ \mathrm{km}$ | $2.4\times10^9\ \mathrm{kg\,m^{-3}}$ | $6\,800\ \mathrm{km\,s^{-1}}\simeq0.023c$ |

In the non-relativistic degenerate limit, $P_e\propto n_e^{5/3}$. Comparing a characteristic hydrostatic pressure $GM^2/R^4$ with $P_e\propto(M/R^3)^{5/3}$ at fixed composition gives $R\propto M^{-1/3}$. Adding mass makes a white dwarf smaller. Compression can still change its temperature, but the leading contribution to its pressure is set by the density. As $p_{\rm F}$ approaches $m_ec$, the electrons become relativistic and $P_e$ approaches a law proportional to $n_e^{4/3}$. Both the characteristic gravitational pressure and the electron pressure then scale as $R^{-4}$. Decreasing the radius ceases to provide additional support relative to gravity. The resulting ideal cold, non-rotating **Chandrasekhar limit** is

$$
M_{\rm Ch}\simeq \frac{5.83}{\mu_e^2} M_\odot.
$$

For carbon and oxygen, $\mu_e\simeq2$, which gives about $1.46M_\odot$ in this ideal formula. A commonly quoted value for the Chandrasekhar limit is $1.44M_\odot$. The physical threshold for instability or ignition in a particular object depends on its composition, temperature, and rotation.[^ch11_chandrasekhar]

### Cooling and composition

The white dwarfs left by most low- and intermediate-mass single stars contain predominantly carbon and oxygen. A thin atmosphere of hydrogen or helium shapes the emerging spectrum. Binary mass transfer can strip a red giant before helium ignition and leave a **helium-core white dwarf**, which may have a hydrogen surface layer. Some more massive progenitors can leave oxygen–neon cores after carbon burning.

A newly exposed core is hot because of its previous evolution. Its small surface area keeps the luminosity modest at a given $T_{\rm eff}$. Once residual burning becomes negligible, the star radiates stored heat and moves down a **white-dwarf cooling sequence**. Degenerate electrons conduct heat efficiently through the interior, while the outer layers regulate its escape. Cooling slows when additional energy is released, especially during crystallisation. A **black dwarf** is the hypothetical remnant after much longer cooling. The Universe is still too young for a white dwarf to have reached that endpoint.[^ch11_cooling]

```{figure} _static/_chapter11/fig07_white_dwarf_cooling.png
:width: 60%
:align: center
:name: fig_ch11_white_dwarf_cooling
:alt: Evolutionary track showing a hot white dwarf becoming cooler and less luminous

**Figure 7** Schematic HR diagram. Follow the track beyond envelope ejection to the lower left, then towards lower temperatures and luminosities along the white-dwarf cooling sequence.
```

### Crystallisation

As a carbon–oxygen white dwarf cools, the Coulomb interaction energy of neighbouring ions becomes large compared with their thermal energy. The ions can then form an ordered solid, starting in the dense central regions. The crystal consists of ions in a sea of degenerate electrons. A terrestrial diamond owes its structure to covalent bonds between carbon atoms. The analogy concerns crystallinity, while the bonding and composition differ. Latent heat and, in a mixture, the gravitational energy released by chemical redistribution slow the cooling.[^ch11_gaia]

```{figure} _static/_chapter11/fig08_gaia_crystallisation.png
:width: 76%
:align: center
:name: fig_ch11_gaia_crystallisation
:alt: Gaia colour–magnitude diagram with a white-dwarf pile-up near model crystallisation loci

**Figure 8** Gaia white dwarfs show a pile-up in colour and absolute magnitude where cooling slows. The orange loci highlight the crystallisation region. Credit ESA/Gaia/DPAC and P.-E. Tremblay and collaborators.
```

```{figure} _static/_chapter11/fig09_crystallised_core.png
:width: 52%
:align: center
:name: fig_ch11_crystallised_core
:alt: Artist's cutaway of a white dwarf with an ordered solid core

**Figure 9** An artist's representation of a partly crystallised white dwarf. The solid forms in the interior, while the outer layers remain fluid.
```

The pulsating hydrogen-atmosphere white dwarf **BPM 37093**, with mass about $1.1M_\odot$, offers a second test. Its mass is high enough for its core to begin crystallising while the star is still in the ZZ Ceti instability strip. The solid region restricts the propagation cavity of the gravity modes. Comparing observed periods and period spacings with models constrains the crystallised mass fraction. Other massive pulsating white dwarfs now provide similar tests. With Gaia, the complementary evidence comes from counting many stars at different places along the cooling sequence.[^ch11_crystallisation]

### Cataclysmic variables

In a close binary, a companion that fills its **Roche lobe** transfers gas through the inner Lagrange point. If angular momentum allows, the stream forms an **accretion disc** around the white dwarf. Transport of angular momentum through the disc allows some gas to accrete. Hydrogen can accumulate at the surface until its burning becomes thermally unstable. This thermonuclear runaway produces a **nova**, and the white dwarf survives. Astronomers call a nova **recurrent** when more than one eruption has been observed. A classical nova may also recur on a timescale much longer than the observing record.[^ch11_novae]

```{figure} _static/_chapter11/fig10_nova.png
:width: 79%
:align: center
:name: fig_ch11_nova
:alt: Artist's impression of a nova in a binary containing a white dwarf and an evolved donor

**Figure 10** A nova in an interacting binary. Gas from the companion can feed a disc and accumulate on the white dwarf, where an explosive ignition can eject part of the accreted envelope.
```

A **dwarf nova** brightens when a thermal and viscous instability associated with partial hydrogen ionisation changes the rate of flow through the disc. Its optical outburst is powered by accretion. In magnetic systems the field can channel gas towards the magnetic poles. Gas heated in the accretion shock can radiate in X-rays even between optical outbursts.

## Neutron stars

### When electron degeneracy is insufficient

The Chandrasekhar limit concerns the mass of a core supported by degenerate electrons. The initial mass of a star, the core mass before collapse, and the final remnant mass refer to different stages. Around $8M_\odot$ is a useful scale for the transition towards core collapse in single-star evolution. Metallicity, mass loss, internal mixing, and binary interaction affect that transition. Above it, a collapsing core can leave either a **neutron star** or a **black hole**. Its fate depends on how much material is expelled and how much falls back.[^ch11_collapse_paths]

In an iron core, compressional heating enables energetic photons to dissociate iron-group nuclei. **Photodisintegration** absorbs energy. At the same time, electron captures lower the electron fraction and reduce the pressure of degenerate electrons. Once the inner core reaches densities comparable to nuclear density, the pressure rises steeply. The shock generated as the inner core rebounds can stall. Energy deposited by neutrinos, together with fluid motions, can help revive it. When a neutron star remains, rapid neutrino cooling follows the release of gravitational binding energy during collapse.[^ch11_collapse]

```{figure} _static/_chapter11/fig11_cassiopeia_a.png
:width: 68%
:align: center
:name: fig_ch11_cassiopeia_a
:alt: Cassiopeia A supernova remnant with an illustration of the central neutron star

**Figure 11** Cassiopeia A, the expanding remnant of a core-collapse supernova, contains a central neutron star. The inset is an illustration of the compact object. [Chandra image record](https://www.chandra.si.edu/photo/2011/casa/).
```

A representative neutron star has $M=1.4M_\odot$ and $R=10\ \mathrm{km}$, giving $\bar\rho\simeq6.6\times10^{17}\ \mathrm{kg\,m^{-3}}$. This is of the same order as the density of atomic nuclei. Its surface escape speed is about $0.64c$ for a static, spherical exterior. In Schwarzschild spacetime this is the local speed of a marginally escaping massive particle, as measured by a stationary observer at the surface. The gravitational field is strong enough that relativistic stellar structure is required. The core of a young neutron star can still be at $10^9\ \mathrm{K}$ after its initial rapid cooling. Radio pulsars often have surface dipole fields of order $10^{12}\ \mathrm G$ ($10^8\ \mathrm T$), compared with about $10^2\ \mathrm G$ for a small ordinary magnet. The pulsar PSR J1748$-$2446ad spins at $716\ \mathrm{Hz}$, about $43\,000$ revolutions per minute.[^ch11_ns_scale]

```{figure} _static/_chapter11/fig12_padua.png
:width: 43%
:align: center
:name: fig_ch11_padua
:alt: Map of Padua and its surroundings as a scale comparison for a neutron star

**Figure 12** Padua and its surroundings give a familiar scale for a neutron star with a diameter of about $20\ \mathrm{km}$. Map data © Google.
```

### Neutronisation and the Urca process

In a dense core, electrons can be captured by nuclei. The corresponding beta decay can occur when the final electron state is available. If $(Z,A)$ denotes a nucleus with charge number $Z$ and mass number $A$, a pair of these weak reactions is

$$
\begin{aligned}
(Z,A)+e^- &\longrightarrow (Z-1,A)+\nu_e,\\
(Z-1,A) &\longrightarrow (Z,A)+e^-+\bar\nu_e .
\end{aligned}
$$

In an **Urca process** both directions can occur in layers where the electron chemical potential is near the threshold for a given nuclear pair. Escaping neutrinos and antineutrinos carry energy away. During compression, electron capture becomes favoured and beta decay can be suppressed by occupied electron states. The resulting net conversion towards neutron-rich nuclei is **neutronisation**. Related Urca processes can also operate among free nucleons in neutron-star matter when the relevant reactions are allowed.[^ch11_urca]

:::{note}
Carbon ignition in a dense carbon–oxygen core depends on its thermal history and composition. A carbon–oxygen core mass of about $1.06M_\odot$ is an illustrative ignition scale in some evolutionary models. There are several routes to a neutron star. A star can undergo iron-core collapse, an oxygen–neon core can collapse after electron captures, and accretion can induce the collapse of an oxygen–neon white dwarf. A type II supernova specifically shows hydrogen in its spectrum.[^ch11_collapse_channels]
:::

At around $4\times10^{14}\ \mathrm{kg\,m^{-3}}$, some neutrons are no longer bound to individual nuclei. This is **neutron drip**. Near $10^{17}\ \mathrm{kg\,m^{-3}}$, distinct nuclei give way to a more nearly uniform fluid, with the transition density set by the equation of state. Neutron degeneracy and nuclear interactions can halt collapse if the resulting star lies in the range of stable masses.

### The structure of neutron stars

The atmosphere is thin and can be composed of light elements, depending on the star's history. Beneath it, the **outer crust** contains a lattice of neutron-rich nuclei immersed in degenerate electrons. Free neutrons join this mixture in the **inner crust**, where they are expected to become superfluid at sufficiently low temperature. The **outer core** is expected to contain mostly neutrons and smaller fractions of protons and leptons. At greater depths the composition and pressure of matter are uncertain. A change in the high-density equation of state changes the radius and maximum mass that a neutron star can have.[^ch11_crust]

```{figure} _static/_chapter11/fig13_neutron_star_structure.png
:width: 67%
:align: center
:name: fig_ch11_neutron_star_structure
:alt: Layers of a neutron star from its atmosphere to its uncertain inner core

**Figure 13** Schematic neutron-star interior. The crust contains nuclei, and the deeper fluid contains free nucleons. The question mark marks the uncertain state of matter in the inner core. Credit Nature.
```

The solid crust can sustain elastic stresses. Sudden changes can excite oscillations or accompany bursts, especially in strongly magnetised stars. Quasi-periodic modulations observed during a giant magnetar flare can be interpreted as coupled magnetic and elastic oscillations. This is one of several probes of a neutron star's interior. The regular pulses of an ordinary radio pulsar trace the star's rotation.[^ch11_oscillations]

### Pulsars

Collapse reduces the moment of inertia of a stellar core. If it retains part of its angular momentum $J=I\Omega$, its angular speed $\Omega$ increases. Magnetic flux can be approximately conserved through the collapse, which strengthens the field as the surface area decreases. The remnant's spin and field also depend on torques, outflows, and magnetic amplification. Accretion in a binary can later spin a neutron star up to a millisecond period.

Rotation and a strong magnetic field produce electric fields that can accelerate charged particles along open magnetic field lines. Radio pulses arise from coherent emission in the magnetosphere. Their detailed production mechanism is still debated. Energetic particles can also emit at higher frequencies through processes such as curvature and synchrotron radiation. In the **lighthouse model**, the magnetic and rotation axes are inclined to one another. A distant observer detects a pulse each time a beam sweeps across their line of sight.[^ch11_pulsars]

```{figure} _static/_chapter11/fig14_pulsar_beams.png
:width: 65%
:align: center
:name: fig_ch11_pulsar_beams
:alt: Misaligned magnetic and spin axes with beams sweeping across space

**Figure 14** Lighthouse model of a pulsar. The magnetic field geometry sets the approximate beam direction and the rotation sets the repetition period. A wind of particles can flow away along open field lines. Credit Lorimer and Kramer.
```

Many rotation periods range from milliseconds to seconds, with longer-period examples known. The pulsar generally loses angular momentum through electromagnetic torques and its particle wind. Its period increases as rotational energy is lost. Gravitational radiation can contribute if the star has a time-varying mass quadrupole. Neutrino losses dominate the early cooling of a newborn neutron star.

### Pulsar timing

A pulse's time of arrival can be referred to the Solar System barycentre and compared with a model of the pulsar's rotation and motion. The difference is the **timing residual**. In a binary, the pulsar's displacement along the line of sight changes the light-travel time. Differentiating this delay with respect to time gives the orbital Doppler variation in the observed pulse rate. For a circular orbit the delay is sinusoidal, with amplitude $a_{\rm p}\sin i/c$, where $a_{\rm p}$ is the pulsar's orbital radius about the common centre of mass and $i$ is the orbital inclination. Precise timing of compact binaries can also reveal relativistic effects such as periastron advance and the **Shapiro delay**.[^ch11_timing]

```{figure} _static/_chapter11/fig15_pulsar_timing.png
:width: 78%
:align: center
:name: fig_ch11_pulsar_timing
:alt: Simulated residuals from spin-down, position, proper motion, and a Mars-like companion

**Figure 15** Illustrative timing residuals for a $3\ \mathrm{ms}$ pulsar. An incorrect spin-down rate gives a secular trend. A position error gives an annual variation, and a proper-motion error changes its amplitude with time. The bottom panel shows a theoretical Mars-like companion.
```

- **PSR B1257+12.** Wolszczan and Frail reported two planets around this $6.2\ \mathrm{ms}$ pulsar in January 1992. They were the first confirmed planets outside the Solar System. The original literature calls them B and C. Their modern archive designations are **c and d**. The smaller inner planet, currently designated **b**, was reported later.[^ch11_psr1257]
- **PSR J1719$-$1438 b.** The $2.2$-hour orbit discovered in 2011 limits the size of the companion, which must fit within its Roche lobe. The inferred lower bound on its mean density is about $23\ \mathrm{g\,cm^{-3}}$, several times the density of diamond. A stripped, carbon-rich stellar remnant is a possible interpretation. The density alone leaves the composition and degree of crystallisation uncertain.[^ch11_psr1719]
- **PSR J2222$-$0137.** Timing reveals a massive white-dwarf companion. Its absence from deep optical and near-infrared images implied an upper limit of about $3\,000\ \mathrm K$ on its effective temperature in the analysis by Kaplan and collaborators. Such a cold, massive white dwarf is expected to have a substantially crystallised core.[^ch11_psr2222]

### Magnetars

**Magnetars** are neutron stars whose magnetic energy can power persistent X-ray emission and bursts. Inferred surface dipole fields are often $10^{14}$–$10^{15}\ \mathrm G$, two or three orders of magnitude larger than the representative $10^{12}\ \mathrm G$ of an ordinary young pulsar. The changing field can stress the crust and reorganise the magnetosphere. The sudden release of magnetic energy produces bursts, often lasting a fraction of a second, and occasionally much brighter giant flares. Many magnetars have rotation periods of several seconds, consistent with rapid magnetic braking.

```{figure} _static/_chapter11/fig16_magnetar.png
:width: 69%
:align: center
:name: fig_ch11_magnetar
:alt: Artist's impression of a magnetar releasing a flare

**Figure 16** Magnetic stresses couple the crust and magnetosphere. A rapid rearrangement can release energy in a flare.
```

**Soft gamma repeaters** (SGRs) were identified through repeating bursts, and **anomalous X-ray pulsars** (AXPs) through persistent pulsed X-rays too luminous to be powered by their measured rotational energy loss. Observations of bursts from AXPs showed that these labels describe overlapping manifestations of magnetar activity. A rapidly rotating progenitor core could help generate very strong fields. The link between magnetar birth, progenitor mass, and rotation remains a question for models and observations.[^ch11_magnetars]

### Gamma-ray bursts

**Gamma-ray bursts** (GRBs) are brief flashes of high-energy photons. The first events were detected by the Vela satellites in the late 1960s and reported in 1973. The near-isotropic distribution of GRBs on the sky was an early clue that the population extends well beyond the Galactic disc. The bursts generally appear as individual transients. Historically, their short duration and uncertain positions made it hard to identify counterparts. The Italian–Dutch **BeppoSAX** mission located X-ray afterglows in 1997. Follow-up spectroscopy and the identification of host galaxies established cosmological distances. The **Swift** observatory can rapidly point its X-ray and optical/ultraviolet telescopes after detecting a burst.[^ch11_grb_history]

```{figure} _static/_chapter11/fig17_gamma_ray_observatories.png
:width: 79%
:align: center
:name: fig_ch11_gamma_ray_observatories
:alt: BeppoSAX and Swift space observatories

**Figure 17** BeppoSAX (left) and Swift (right) made rapid localisations and follow-up observations of gamma-ray bursts possible.
```

The conventional classification uses a division near two seconds, with short bursts tending to have harder prompt spectra. The duration boundary depends on the detector and the populations overlap. Many **long GRBs** accompany the collapse of a massive stripped star, sometimes with a broad-lined type Ic supernova often called a **hypernova**. Many **short GRBs** are associated with mergers of two neutron stars or of a neutron star and a black hole. A jet from the compact central engine can produce the prompt gamma rays. Interaction of the outflow with its surroundings produces the fading **afterglow**.

A **kilonova** is a distinct optical and infrared component, powered by the radioactive decay of nuclei synthesised in neutron-rich merger ejecta. It is often fainter and evolves more rapidly than a typical supernova. Hypernovae have unusually large kinetic energies among supernovae. These comparisons refer to different observables. A burst's isotropic-equivalent gamma-ray energy depends strongly on beaming and cannot be placed in a universal energy ranking with the light or kinetic energy of a kilonova or supernova. GRB 211211A had a long duration and an associated kilonova, illustrating why duration alone is insufficient to identify the progenitor.[^ch11_grbs]

### The Tolman–Oppenheimer–Volkoff limit

A cold, non-rotating neutron star can be described by a sequence of relativistic hydrostatic models at different central densities. For a given **equation of state**, the Tolman–Oppenheimer–Volkoff equations give a maximum gravitational mass on the stable branch, $M_{\rm TOV}$. The pressure includes the effects of matter at supranuclear density, especially interactions among nucleons. Unlike the ideal electron-degeneracy calculation for a white dwarf, there is no unique numerical value from the particle masses alone. Pulsar masses around $2M_\odot$ already require a sufficiently stiff equation of state. Values such as $2.3M_\odot$ describe a scale, with the precise limit dependent on the equation of state and on how the observations are interpreted.[^ch11_tov]

Rotation can support additional mass. A hot merger remnant may also be supported temporarily by thermal pressure and differential rotation. Collapse to a black hole can follow if this support is lost, or if further material accretes onto the remnant. The **event horizon** is the causal boundary of the region from which signals cannot reach distant observers. In the spherical, non-rotating, uncharged case it lies at the Schwarzschild radius,

$$
r_{\rm s}=\frac{2GM}{c^2}.
$$

Classical solutions of general relativity predict a singularity inside. Their continuation into that regime requires care because the classical theory itself ceases to describe the physics there.[^ch11_bh]

```{figure} _static/_chapter11/fig18_remnant_mass.png
:width: 75%
:align: center
:name: fig_ch11_remnant_mass
:alt: Model remnant and core masses as functions of initial mass at solar metallicity

**Figure 18** Illustrative outcomes at solar metallicity. Winds, ejection in the explosion, and fallback change the relation between the initial mass and the remnant mass. The diagram gives baryonic remnant masses, the sums of baryon rest masses. The gravitational masses used in observations also include the effects of binding energy.
```

## Black holes

### The escape-speed analogy

The Newtonian escape speed follows by setting the total energy of a projectile to zero at infinity. Setting that speed formally equal to $c$ gives the same length scale as the Schwarzschild radius,

$$
v_{\rm esc}=\sqrt{\frac{2GM}{R}},
\qquad
r_{\rm s}\simeq 2.95\left(\frac{M}{M_\odot}\right)\mathrm{km}.
$$

For $M=2.3M_\odot$, $r_{\rm s}\simeq6.8\ \mathrm{km}$. In general relativity the trapping of light follows from the geometry of spacetime. A freely moving photon always has speed $c$ locally. Inside the horizon even the outgoing future-directed light rays stay within the region that cannot communicate with infinity. Rotation changes the location and geometry of the horizon. The TOV limit applies to the stability of a cold neutron star. General relativity admits a Schwarzschild solution for any positive mass, independently of the formation channel.[^ch11_escape]

Black holes formed by stellar collapse can have masses of a few to several tens of solar masses. Mergers can build heavier black holes. **Supermassive black holes** in galactic nuclei commonly have millions to billions of solar masses, with a broader mass range in the observed population. **Microscopic black holes** are hypothetical. Searches at particle colliders have tested scenarios in which gravity becomes strong at teraelectronvolt (TeV) energies. For scale, $1\ \mathrm{TeV}/c^2\simeq9\times10^{-55}M_\odot$. The formation threshold depends on the assumed theory, and experiments have found no evidence for these objects.[^ch11_bh_mass]

```{figure} _static/_chapter11/fig19_cms.png
:width: 61%
:align: center
:name: fig_ch11_cms
:alt: The CMS particle detector at the Large Hadron Collider

**Figure 19** The CMS detector at CERN has searched for signatures of microscopic black holes in high-energy particle collisions.
```

```{figure} _static/_chapter11/fig20_stellar_black_hole.png
:width: 45%
:align: center
:name: fig_ch11_stellar_black_hole
:alt: An artist's impression of an accreting stellar-mass black hole with a disc and jets

**Figure 20** Artist's impression of a stellar-mass black hole. Hot orbiting gas and jets can make an accreting system bright.
```

```{figure} _static/_chapter11/fig21_m87.png
:width: 61%
:align: center
:name: fig_ch11_m87
:alt: Event Horizon Telescope image of the bright ring surrounding the central shadow of M87

**Figure 21** The Event Horizon Telescope image of M87*. The asymmetric radio ring is produced by plasma emission bent by gravity. The central brightness depression is associated with the black-hole shadow. The inferred mass of M87* is about $6.5\times10^9M_\odot$. Credit Event Horizon Telescope Collaboration.
```

### Black holes and spacetime

In general relativity, spacetime has one time dimension and three spatial dimensions. Its geometry is determined by the distribution and motion of mass and energy. Free particles and light follow geodesics of that geometry. The diagrams that represent gravity as the bending of a surface illustrate curvature in a reduced number of dimensions. Light deflection near a black hole allows photons from the far side of the accretion disc to reach the observer over and under the dark central region. The same flattened disc can thus appear to wrap around the black hole.[^ch11_lensing]

```{figure} _static/_chapter11/fig22_spacetime_curvature.png
:width: 55%
:align: center
:name: fig_ch11_spacetime_curvature
:alt: A schematic curved surface illustrating light deflection and trapping

**Figure 22** Schematic diagrams of light deflection around a massive body and near a black hole. The embedding surface represents curvature qualitatively. The event horizon is a causal boundary in spacetime.
```

```{figure} _static/_chapter11/fig23_black_hole_lensing.png
:width: 82%
:align: center
:name: fig_ch11_black_hole_lensing
:alt: Rendered image of an accretion disc and its strongly lensed far side

**Figure 23** In this visualisation, light from the far side of the disc bends around the black hole and appears above and below the direct image of the disc.
```

If the Sun were replaced by a spherical black hole of the same mass, with the replacement taken as instantaneous and with no accompanying mass loss or impulse, the exterior gravitational field at planetary distances would be the same. The planets would retain their orbits. The loss of solar radiation would have very different consequences for the planets' energy balance.

### The horizon, photon sphere, and accretion flow

For a Schwarzschild black hole three distinct radii help organise the geometry.[^ch11_bh_structure]

| Feature | Schwarzschild radius coordinate | Meaning |
| --- | ---: | --- |
| Event horizon | $r_{\rm s}=2GM/c^2$ | Causal boundary for escape to infinity |
| Photon sphere | $3GM/c^2=1.5r_{\rm s}$ | Sphere that admits unstable circular light trajectories |
| Innermost stable circular orbit (ISCO) | $6GM/c^2=3r_{\rm s}$ | Inner boundary of stable circular geodesics for massive test particles |

The black-hole **shadow** is an apparent feature on the observer's sky. Its size depends on photon capture and gravitational lensing, so its projected edge lies outside the apparent scale one would obtain from the horizon radius alone. The visible ring depends on how plasma emits and absorbs radiation. A thin accretion disc can extend near the ISCO, while matter and radiation can also be present inside that orbit. For a rotating black hole the ISCO depends on the spin and on the direction of orbital motion relative to the spin. A **relativistic jet** can be launched by magnetic fields in the disc and the region outside the horizon.

```{figure} _static/_chapter11/fig24_black_hole_anatomy.png
:width: 93%
:align: center
:name: fig_ch11_black_hole_anatomy
:alt: Conceptual illustration of the horizon, accretion disc, photon sphere, and jet

**Figure 24** Conceptual diagram of a black hole and its environment. The labels identify different features. In an observed image the shadow is set by photon propagation, and the singularity is hidden behind the horizon. [ESO illustration](https://www.eso.org/public/images/black_holes_infographic_notext/).
```

### Falling into a black hole

Each observer measures **proper time** along their own worldline. Consider an observer $A$ far from a non-rotating black hole and an observer $B$ who falls radially. As $B$ approaches the horizon, $A$ receives successive light signals at progressively longer intervals and lower frequencies. Both gravitational redshift and the emitter's motion contribute. The familiar gravitational redshift for a stationary emitter at $r>r_{\rm s}$ is

$$
\frac{\nu_\infty}{\nu_{\rm em}}=\sqrt{1-\frac{r_{\rm s}}{r}}.
$$

A freely falling emitter also moves relative to a local stationary observer. Light emitted just before the crossing reaches $A$ increasingly late and faint. Signals emitted at or after the crossing cannot reach $A$. Observer $B$ crosses the horizon after a finite interval on their own clock. The regularity of the horizon in a freely falling frame allows the local clock to tick normally there.[^ch11_infall]

```{figure} _static/_chapter11/fig25_infall_clocks.png
:width: 86%
:align: center
:name: fig_ch11_infall_clocks
:alt: Three frames illustrating the time recorded by a distant clock and by an infalling clock

**Figure 25** Successive views of an infalling clock as seen far away. The apparent slowing concerns the reception of signals. The clock itself records finite proper time to the horizon.
```

The stronger gravitational acceleration at the near end of an extended object stretches it radially and compresses it transversely. In the spherical case the radial differential acceleration over a short length $\ell$ is approximately $\Delta a\simeq2GM\ell/r^3$. At the horizon this scales as $M^{-2}$ for a fixed $\ell$. A stellar-mass black hole can therefore disrupt a falling body near or outside its horizon, whereas a supermassive black hole can have weak tidal gradients at the crossing. Tidal forces grow deeper inside. This stretching is informally called **spaghettification**.

```{figure} _static/_chapter11/fig26_tidal_stretching.png
:width: 81%
:align: center
:name: fig_ch11_tidal_stretching
:alt: Four stages of the radial stretching and transverse compression of an infalling block

**Figure 26** A body stretches along the radial direction and narrows in the transverse directions as it approaches regions of strong tidal gradients.
```

### Observing a black hole

In the classical stationary description, an isolated black hole is characterised by its mass $M$, angular momentum $J$, and electric charge $Q$. In astrophysical systems the net charge is usually taken to be negligible, because surrounding plasma can supply charges of the opposite sign. We observe the effects of the black hole on surrounding matter and light, and, in mergers, measure gravitational radiation.[^ch11_bh_parameters]

**Mass from orbits.** For a companion of negligible mass following a nearly Keplerian orbit of period $P$ and semimajor axis $a$, $M\simeq4\pi^2a^3/(GP^2)$. Astrometric angles and radial velocities can constrain the physical scale and orientation of the orbit. At the Galactic centre the star **S2** follows a highly eccentric orbit about Sagittarius A* (Sgr A*). Its positions and line-of-sight velocities show that about $4\times10^6M_\odot$ is concentrated within a small region. The orbital fit also detects the relativistic advance of pericentre.[^ch11_s2]

```{figure} _static/_chapter11/fig27_s2_astrometry.png
:width: 55%
:align: center
:name: fig_ch11_s2_astrometry
:alt: Astrometric positions and fitted apparent orbit of S2 with infrared flares near Sgr A*

**Figure 27** S2's measured positions trace its apparent orbit on the sky. The red crosses locate infrared flares associated with Sgr A*. Right ascension and declination are given in arcseconds. Credit GRAVITY Collaboration.
```

**Spin from accretion and relativistic spectra.** The dimensionless spin parameter is $a_\ast=cJ/(GM^2)$. Collapse can concentrate angular momentum, while torques, subsequent accretion, and mergers can change the final spin. A co-rotating equatorial disc around a spinning black hole can have an ISCO closer in than the non-rotating case. The profile of an iron fluorescence line reflected from the disc is modified by Doppler shifts, gravitational redshift, light bending, and the distribution of emission. Fitting the broadened profile or the thermal disc continuum yields spin estimates within the assumptions of the accretion model.[^ch11_spin]

```{figure} _static/_chapter11/fig28_spin_and_iron_line.png
:width: 94%
:align: center
:name: fig_ch11_spin_and_iron_line
:alt: Disc inner edges and iron-line profiles for retrograde, non-spinning, and prograde cases

**Figure 28** Schematic iron-line profiles for retrograde, zero, and prograde spin, from top to bottom. A smaller inner disc radius allows contributions from more strongly redshifted gas. The plotted shapes also depend on how the disc is viewed and illuminated.
```

### X-ray binaries

An **X-ray binary** contains an accreting neutron star or black hole and a companion that supplies gas, often through Roche-lobe overflow or a stellar wind. The available gravitational energy per unit mass is of order $GM/R$ near a compact star, or a fraction of $c^2$ in the inner disc of a black hole. Dissipation in the flow can produce X-rays in the hot disc, a corona, or the accretion column or surface of a neutron star. An accreting neutron star can show coherent X-ray pulsations or thermonuclear bursts from its surface. Dynamical masses and X-ray spectra help identify the compact object. **Cygnus X-1** is an example of a black hole that accretes from the wind of a massive companion.[^ch11_xray]

```{figure} _static/_chapter11/fig29_high_energy_binaries.png
:width: 85%
:align: center
:name: fig_ch11_high_energy_binaries
:alt: A pulsar wind interacting with a Be star and an accretion-powered microquasar with jets

**Figure 29** Two high-energy binary configurations. In the pulsar–Be star system, a pulsar wind interacts with material from the companion. In the microquasar, the compact object accretes and a jet can carry energy out of the system.
```

A **microquasar** is an accreting stellar-mass system with jets, analogous in some respects to an active galactic nucleus. High-energy binary emission can also come from a rotation-powered pulsar wind interacting with a massive star's outflow. Energy spectra and time series probe different parts of these systems. Eclipses reveal orbital geometry, pulsations trace rotation, and changes in the spectrum probe the temperatures and motions of the emitting gas. Space observatories such as ESA's **XMM-Newton** and NASA's **Chandra** are needed because the Earth's atmosphere absorbs astronomical X-rays.

```{figure} _static/_chapter11/fig30_xray_observatories.png
:width: 86%
:align: center
:name: fig_ch11_xray_observatories
:alt: XMM-Newton and Chandra X-ray observatories in orbit

**Figure 30** XMM-Newton (left) and Chandra (right) provide complementary observations of compact accretors. XMM-Newton has a large collecting area, and Chandra provides high angular resolution.
```

## Gravitational waves

**Gravitational waves** are propagating distortions of spacetime. They are produced when a source has a time-varying mass quadrupole. An orbiting compact binary radiates as its two components spiral towards each other. As the system loses orbital energy, the orbital frequency and wave amplitude increase, producing the rising signal called a **chirp**. The first direct detection, **GW150914**, reached the two Advanced LIGO detectors on 14 September 2015. The signal matched the inspiral, merger, and subsequent relaxation of two black holes with masses of about $36M_\odot$ and $29M_\odot$. Follow-up searches found no confirmed electromagnetic counterpart.[^ch11_gw150914]

```{figure} _static/_chapter11/fig31_gravitational_waves.png
:width: 73%
:align: center
:name: fig_ch11_gravitational_waves
:alt: An illustration of gravitational waves propagating away from an orbiting compact binary

**Figure 31** Illustration of the waves generated by a compact binary. Detectors measure a changing strain, the fractional change of length induced by the wave.
```

On 17 August 2017, **GW170817** was observed by the Advanced LIGO and Virgo network. The duration and frequency evolution of its inspiral signal were consistent with two neutron stars. **Fermi** and **INTEGRAL** detected the short gamma-ray burst **GRB 170817A** about $1.74\ \mathrm{s}$ after the merger time. Optical observations found the counterpart **AT 2017gfo** in the galaxy NGC 4993, about $40\ \mathrm{Mpc}$ away. This was the first established joint observation of gravitational waves and electromagnetic radiation from the same source.[^ch11_gw170817]

```{figure} _static/_chapter11/fig32_integral_light_curve.png
:width: 73%
:align: center
:name: fig_ch11_integral_light_curve
:alt: INTEGRAL gamma-ray count rate after the gravitational-wave merger time

**Figure 32** INTEGRAL count rate near the time of GW170817. The dashed marker locates the gravitational-wave event and the subsequent spike is the gamma-ray burst. [ESA image record](https://www.esa.int/ESA_Multimedia/Images/2017/10/Gamma-ray_burst_after_gravitational_waves).
```

### GW170817 as a multi-messenger event

**Virgo**, near Pisa, measures strain with a laser interferometer whose perpendicular arms are each $3\ \mathrm{km}$ long. A passing wave changes the lengths of the two arms differently. Measurements at geographically separated observatories constrain the source direction through arrival times and the detector responses. In GW170817 Virgo's comparatively weak response helped exclude regions of the sky where it would have seen a stronger signal.

```{figure} _static/_chapter11/fig33_virgo.png
:width: 72%
:align: center
:name: fig_ch11_virgo
:alt: Aerial view of Virgo's long perpendicular arms near Pisa

**Figure 33** The Virgo interferometer at Cascina, near Pisa. The perpendicular arms extend from the central station.
```

The electromagnetic observations followed the evolution of the kilonova. Its early emission was bright at optical wavelengths. Within days the emission faded and the relative contribution of the near infrared grew, as expected for expanding radioactive ejecta with wavelength-dependent opacity. The spectra and light curves can constrain the composition, temperature, and velocities of the ejecta. Together with the gravitational-wave signal, they establish compact binary mergers as a site of heavy-element production by rapid neutron capture.[^ch11_kilonova]

```{figure} _static/_chapter11/fig34_kilonova_spectra.png
:width: 51%
:align: center
:name: fig_ch11_kilonova_spectra
:alt: Successive optical and near-infrared spectra of the GW170817 kilonova

**Figure 34** Spectra of AT 2017gfo, labelled by days after the merger. The curves are offset vertically. The early blue component fades rapidly and broad features develop at longer wavelengths. [ESO spectral sequence](https://www.eso.org/public/images/eso1733j/).
```

```{figure} _static/_chapter11/fig35_gw170817_spectrogram.png
:width: 59%
:align: center
:name: fig_ch11_gw170817_spectrogram
:alt: Time–frequency spectrograms for LIGO Hanford, LIGO Livingston, and Virgo

**Figure 35** The rising track is the inspiral chirp, most readily seen in the LIGO panels. Time zero marks the merger. Virgo's comparatively weak signal is consistent with the direction of the source and Virgo's directional response. Credit LIGO and Virgo Collaborations.
```

:::{note}
The inspiral gives a **total pre-merger gravitational mass** of about $2.74M_\odot$ under the low-spin assumption. Matter and energy were lost during and after the merger. No post-merger gravitational-wave signal was detected that fixes the remnant's nature. A short-lived neutron star followed by collapse is one interpretation. The often quoted $2.17M_\odot$ comes from a model-dependent **upper bound** on the maximum gravitational mass of a cold, non-rotating neutron star, inferred from the combined observations and assumptions about the remnant. The observations leave room for different estimates under different assumptions.[^ch11_gw_tov]
:::

### The orbit of S2 revisited

The orbit of S2 is another test of general relativity, on a very different timescale. Its period of about $16$ years has allowed observers to compare successive passages near Sgr A*. At the 2018 pericentre the separation was only about $120\ \mathrm{au}$, and the star moved at more than $7\,000\ \mathrm{km\,s^{-1}}$. Spectroscopy near this high-speed passage detects the combined gravitational redshift and transverse Doppler shift. Tracking the orbit over a longer interval reveals its Schwarzschild precession. The spectroscopic and astrometric measurements thus test two different predictions of the same theory.[^ch11_s2_pericentre]

```{figure} _static/_chapter11/fig36_s2_orbit.png
:width: 88%
:align: center
:name: fig_ch11_s2_orbit
:alt: Illustration of S2 at several points on its orbit around the Galactic Centre black hole

**Figure 36** Schematic view of the orbit of S2 around the roughly $4\times10^6M_\odot$ black hole at the Galactic centre. The star moves fastest at pericentre, where the orbit approaches within about $120$ times the Earth–Sun distance. The drawn black-hole image and orbit are on different scales.
```

[^ch11_remnants]: Hanslmeier (2023), §§11.2–11.5, pp. 420–435 (PDF pp. 434–449). Karttunen et al. (2017), §§12.5–12.6 and 15.1–15.2, pp. 271–274 and 313–320 (PDF pp. 278–281 and 318–325). [Heger et al. (2003), outcomes of massive single stars](https://arxiv.org/abs/astro-ph/0212469).

[^ch11_degeneracy]: Hanslmeier (2023), §§11.3.1 and 11.4.1, pp. 422–424 and 426 (PDF pp. 436–438 and 440). Karttunen et al. (2017), §§15.1–15.2, pp. 313–315 and 319–320 (PDF pp. 318–320 and 324–325). Seeds et al. (2026), §13-1, pp. 285–289 (PDF pp. 306–310).

[^ch11_sirius]: Barbieri and Bertini (2021), §9.1, p. 128 (PDF p. 147). Hanslmeier (2023), §§11.3.1–11.3.2, pp. 423–425 (PDF pp. 437–439). [Bond et al. (2017), the Sirius system](https://doi.org/10.3847/1538-4357/aa6af8). [Hubble image record](https://science.nasa.gov/asset/hubble/the-dog-star-sirius-and-its-tiny-companion/).

[^ch11_sirius_redshift]: Barbieri and Bertini (2021), §9.1, p. 128 (PDF p. 147). [Joyce et al. (2018), Hubble measurement of the gravitational redshift](https://doi.org/10.1093/mnras/sty2404).

[^ch11_chandrasekhar]: Hanslmeier (2023), §11.3.1, pp. 422–424 (PDF pp. 436–438). Karttunen et al. (2017), §15.1, pp. 313–315 (PDF pp. 318–320).

[^ch11_cooling]: Karttunen et al. (2017), §15.1, pp. 313–315 (PDF pp. 318–320). Seeds et al. (2026), §13-1, pp. 285–289 (PDF pp. 306–310). [Istrate et al. (2016), evolution of low-mass helium white dwarfs](https://doi.org/10.1051/0004-6361/201628874).

[^ch11_gaia]: [Tremblay et al. (2019), core crystallisation and the cooling sequence](https://doi.org/10.1038/s41586-018-0791-x). [ESA Gaia diagram](https://www.esa.int/ga/media/white-dwarf-cooling-sequence-and-crystallisation).

[^ch11_crystallisation]: [Kanaan et al. (2005), Whole Earth Telescope observations of BPM 37093](https://bearworks.missouristate.edu/articles-cnas/1697/). [Kilic et al. (2023), a massive pulsating white dwarf](https://academic.oup.com/mnras/article/522/2/2181/7129018).

[^ch11_novae]: Karttunen et al. (2017), §§12.6 and 15.1, pp. 273–274 and 314–315 (PDF pp. 280–281 and 319–320). Seeds et al. (2026), §13-2, pp. 289–292 (PDF pp. 310–313).

[^ch11_collapse_paths]: Karttunen et al. (2017), §§12.5–12.6, pp. 271–274 (PDF pp. 278–281). [Fryer et al. (2012), remnant masses, metallicity, and the explosion mechanism](https://doi.org/10.1088/0004-637X/749/1/91).

[^ch11_collapse]: Hanslmeier (2023), §§11.4.1 and 11.5, pp. 426 and 432–435 (PDF pp. 440 and 446–449). Karttunen et al. (2017), §§12.5 and 15.2, pp. 271–272 and 315–316 (PDF pp. 278–279 and 320–321).

[^ch11_ns_scale]: Hanslmeier (2023), §§11.4.1–11.4.2, pp. 426–431 (PDF pp. 440–445). Seeds et al. (2026), §14-1, pp. 308–313 (PDF pp. 329–334). [Hessels et al. (2006), the 716 Hz pulsar](https://doi.org/10.1126/science.1123430).

[^ch11_urca]: Hanslmeier (2023), §11.4.1, p. 426 (PDF p. 440). [Gamow and Schoenberg (1941), weak interactions and stellar collapse](https://doi.org/10.1103/PhysRev.59.539). [Lattimer et al. (1991), direct Urca in neutron stars](https://doi.org/10.1103/PhysRevLett.66.2701).

[^ch11_collapse_channels]: [Nomoto (1984), evolution of oxygen–neon cores](https://scixplorer.org/abs/1984ApJ...277..791N/abstract). [Nomoto and Kondo (1991), accretion-induced collapse](https://ntrs.nasa.gov/citations/19910037171).

[^ch11_crust]: Karttunen et al. (2017), §15.2, pp. 315–318 (PDF pp. 320–323). Hanslmeier (2023), §11.4.1, pp. 426–427 (PDF pp. 440–441).

[^ch11_oscillations]: [Israel et al. (2005), oscillations in a magnetar giant flare](https://arxiv.org/abs/astro-ph/0505255).

[^ch11_pulsars]: Hanslmeier (2023), §11.4.2, pp. 427–431 (PDF pp. 441–445). Karttunen et al. (2017), §15.2, pp. 316–318 (PDF pp. 321–323). Seeds et al. (2026), §14-1, pp. 310–318 (PDF pp. 331–339).

[^ch11_timing]: Hanslmeier (2023), §11.4.2, pp. 429–431 (PDF pp. 443–445). Seeds et al. (2026), §14-1, pp. 314–318 (PDF pp. 335–339).

[^ch11_psr1257]: [Wolszczan and Frail (1992), discovery of two pulsar planets](https://doi.org/10.1038/355145a0). [NASA Exoplanet Archive, PSR B1257+12](https://exoplanetarchive.ipac.caltech.edu/overview/lich).

[^ch11_psr1719]: [Bailes et al. (2011), inference from the short-period binary](https://doi.org/10.1126/science.1208890).

[^ch11_psr2222]: [Kaplan et al. (2014), optical and infrared limits on the companion](https://doi.org/10.1088/0004-637X/789/2/119). [Guo et al. (2021), updated timing solution](https://www.aanda.org/articles/aa/pdf/2021/10/aa41450-21.pdf).

[^ch11_magnetars]: Karttunen et al. (2017), §15.2, pp. 318–319 (PDF pp. 323–324). Seeds et al. (2026), §14-2, p. 326 (PDF p. 347). [Gavriil, Kaspi, and Woods (2002), bursts from an AXP](https://doi.org/10.1038/nature01011). [Hurley et al. (2005), the giant flare of SGR 1806–20](https://doi.org/10.1038/nature03519).

[^ch11_grb_history]: Hanslmeier (2023), §11.7, pp. 442–443 (PDF pp. 456–457). [Klebesadel, Strong, and Olson (1973), discovery of cosmic GRBs](https://doi.org/10.1086/181225). [Metzger et al. (1997), redshift constraints for GRB 970508](https://doi.org/10.1038/43132).

[^ch11_grbs]: Hanslmeier (2023), §11.7, pp. 442–444 (PDF pp. 456–458). Seeds et al. (2026), §14-2, pp. 325–327 (PDF pp. 346–348). [Rastinejad et al. (2022), kilonova associated with GRB 211211A](https://doi.org/10.1038/s41586-022-05390-w).

[^ch11_tov]: Karttunen et al. (2017), §§15.2–15.3, pp. 315–316 and 320–321 (PDF pp. 320–321 and 325–326). [Oppenheimer and Volkoff (1939), relativistic neutron cores](https://doi.org/10.1103/PhysRev.55.374). [Antoniadis et al. (2013), a two-solar-mass pulsar](https://doi.org/10.1126/science.1233232).

[^ch11_bh]: Hanslmeier (2023), §11.6, pp. 436–442 (PDF pp. 450–456). Karttunen et al. (2017), §15.3, pp. 320–322 (PDF pp. 325–327). Seeds et al. (2026), §14-2, pp. 318–322 (PDF pp. 339–343).

[^ch11_escape]: Hanslmeier (2023), §11.6, pp. 436–438 (PDF pp. 450–452). Seeds et al. (2026), §14-2, pp. 318–321 (PDF pp. 339–342).

[^ch11_bh_mass]: Karttunen et al. (2017), §15.3, pp. 320–322 (PDF pp. 325–327). [Event Horizon Telescope Collaboration (2019), the shadow of M87*](https://arxiv.org/abs/1906.11238). [CMS Collaboration, searches for microscopic black holes](https://cms-results.web.cern.ch/cms-results/public-results/publications/EXO-24-028/).

[^ch11_lensing]: Hanslmeier (2023), §11.6, pp. 437–439 (PDF pp. 451–453). [Event Horizon Telescope Collaboration (2019), the shadow of M87*](https://arxiv.org/abs/1906.11238).

[^ch11_bh_structure]: Karttunen et al. (2017), §§15.3–15.4, pp. 321–325 (PDF pp. 326–330). [Bardeen, Press, and Teukolsky (1972), Kerr orbits](https://doi.org/10.1086/151796). [Event Horizon Telescope Collaboration (2019), the shadow of M87*](https://arxiv.org/abs/1906.11238).

[^ch11_infall]: Hanslmeier (2023), §11.6, p. 438 (PDF p. 452). Karttunen et al. (2017), §15.3, pp. 320–321 (PDF pp. 325–326). Seeds et al. (2026), §14-2, pp. 321–322 (PDF pp. 342–343).

[^ch11_bh_parameters]: Karttunen et al. (2017), §15.3, pp. 321–322 (PDF pp. 326–327). Hanslmeier (2023), §11.6.2, p. 439 (PDF p. 453).

[^ch11_s2]: Barbieri and Bertini (2021), §9.1, p. 128 (PDF p. 147). Hanslmeier (2023), §13.6.2, pp. 507–508 (PDF pp. 521–522). [GRAVITY Collaboration (2020), Schwarzschild precession of S2](https://doi.org/10.1051/0004-6361/202037813).

[^ch11_spin]: [Bardeen, Press, and Teukolsky (1972), Kerr orbits](https://doi.org/10.1086/151796). [Fabian et al. (1989), iron-line profiles from an accretion disc](https://doi.org/10.1093/mnras/238.3.729).

[^ch11_xray]: Karttunen et al. (2017), §15.4, pp. 322–325 (PDF pp. 327–330). Seeds et al. (2026), §§14-1 and 14-2, pp. 315–317 and 322–325 (PDF pp. 336–338 and 343–346). [Miller-Jones et al. (2021), dynamical mass of Cygnus X-1](https://arxiv.org/abs/2102.09091).

[^ch11_gw150914]: Hanslmeier (2023), §15.3.8, pp. 576–577 (PDF pp. 589–590). [LIGO and Virgo Collaborations (2016), GW150914](https://doi.org/10.1103/PhysRevLett.116.061102).

[^ch11_gw170817]: [LIGO and Virgo Collaborations (2017), the binary neutron-star inspiral](https://doi.org/10.1103/PhysRevLett.119.161101). [Abbott et al. (2017), joint gamma-ray and gravitational-wave observations](https://doi.org/10.3847/2041-8213/aa920c). [Abbott et al. (2017), multi-messenger observations of GW170817](https://doi.org/10.3847/2041-8213/aa91c9).

[^ch11_kilonova]: Barbieri and Bertini (2021), §17.5, p. 291 (PDF p. 310). [Pian et al. (2017), spectroscopic evidence of rapid neutron capture in the ejecta](https://doi.org/10.1038/nature24298).

[^ch11_gw_tov]: [Margalit and Metzger (2017), model-dependent upper bound on the maximum neutron-star mass](https://arxiv.org/abs/1710.05938). [LIGO and Virgo Collaborations (2019), search for post-merger gravitational waves](https://ligo.org/science-summaries/GW170817PostMergerLong/).

[^ch11_s2_pericentre]: [GRAVITY Collaboration (2018), redshift at S2’s pericentre](https://doi.org/10.1051/0004-6361/201833718). [ESO, observations of S2 in 2018](https://www.eso.org/public/news/eso1825/).
