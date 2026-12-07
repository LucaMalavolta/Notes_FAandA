(chapter12_the_sun)=

# The Sun

:::{danger}
This page still needs substantial revision to match the content presented during the lectures
:::

> {sub-ref}`today` | {sub-ref}`wordcount-minutes` min read

The Sun is the nearest main-sequence star. We can resolve convection and magnetic activity across its disc, use its oscillations to probe the interior, and sample the plasma that escapes into interplanetary space. We can also integrate its light over the whole disc and observe it as we would a distant star. The combination lets us connect what we measure in an unresolved spectrum with the processes that produce it.

## Main properties of the Sun

The Sun is a **G2 V** star. The spectral type G2 describes its photospheric spectrum and the luminosity class V places it on the main sequence. Solar mass, radius, and luminosity provide convenient units for other stars. The table uses the nominal IAU radius and luminosity. The IAU also specifies a nominal solar mass parameter $(GM)_\odot^{\rm N}=1.3271244\times10^{20}\ \mathrm{m^3\,s^{-2}}$. The mass in kilograms is approximate because its conversion from $GM$ requires the measured gravitational constant $G$.[^ch12_constants]

| Quantity | Symbol | Representative value |
| --- | --- | ---: |
| Mass | $M_\odot$ | $1.9885\times10^{30}\ \mathrm{kg}$ |
| Nominal radius | $R_\odot^{\rm N}$ | $6.957\times10^8\ \mathrm{m}$ |
| Mean density | $\bar\rho_\odot$ | $1.41\times10^3\ \mathrm{kg\,m^{-3}}$ |
| Central density | $\rho_{\rm c}$ | $1.5\times10^5\ \mathrm{kg\,m^{-3}}$ |
| Nominal luminosity | $L_\odot^{\rm N}$ | $3.828\times10^{26}\ \mathrm{W}$ |
| Nominal effective temperature | $T_{\rm eff,\odot}^{\rm N}$ | $5\,772\ \mathrm K$ |
| Central temperature | $T_{\rm c}$ | $1.57\times10^7\ \mathrm K$ |
| Absolute bolometric magnitude | $M_{\rm bol,\odot}$ | $4.74$ |
| Absolute visual magnitude | $M_{V,\odot}$ | $\simeq 4.82$ |
| Johnson colours (Vega system) | $B-V$, $U-B$ | $\simeq 0.64$, $\simeq 0.17$ |
| Spectral class | | G2 V |
| Surface rotation period, sidereal | $P_{\rm sid}$ | $\sim25\ \mathrm d$ at the equator, $\sim31$–$32\ \mathrm d$ at $60^\circ$ |

The mean density follows from $\bar\rho_\odot=3M_\odot/(4\pi R_\odot^3)$. The central density and temperature are model estimates. The effective temperature is defined by the radiative flux $L_\odot/(4\pi R_\odot^2)=\sigma T_{\rm eff,\odot}^4$. It is a single temperature for the bolometric output, while the actual gas temperature varies with depth. Here and below we use $R_\odot$ and $L_\odot$ without the superscript for the corresponding solar scales.[^ch12_properties]

We write $X$, $Y$, and $Z$ for the mass fractions of hydrogen, helium, and elements heavier than helium, so that $X+Y+Z=1$. The last group is called **metals** in stellar astronomy. A present-day surface abundance determination gives approximately $(X,Y,Z)=(0.744,0.242,0.014)$. Abundance analyses and solar models give somewhat different values. In particular, the composition of the present surface and that inferred at the time of formation refer to different epochs.[^ch12_composition]

## Internal structure

A **standard solar model** evolves a star of solar mass to the solar age of about $4.57\ \mathrm{Gyr}$ using the stellar structure equations introduced in {doc}`chapter10_stellar_structure_and_evolution`. The usual calibration adjusts the initial helium and metal fractions and the efficiency of convection so that the model reproduces the present radius, luminosity, and surface metal-to-hydrogen ratio $Z/X$. Helioseismic measurements and neutrino fluxes then test the resulting interior. {ref}`Figure 1 <fig_ch12_interior>` shows how mass, temperature, density, pressure, and cumulative energy production vary with radius.[^ch12_interior]

```{figure} _static/_chapter12/fig01_interior.png
:width: 62%
:align: center
:name: fig_ch12_interior
:alt: Radial profiles of temperature, density, pressure, enclosed mass, and cumulative energy production in the Sun

**Figure 1** Radial structure of a solar model. Read the radius along the upper spoke, then follow a circle at that radius through the other sectors. The energy-production sector shows the fraction generated inside that radius. The values in each sector use the units printed on the figure. Credit Karttunen et al., *Fundamental Astronomy*, Fig. 13.1.
```

The **proton–proton chain** supplies about $99\%$ of the power of the present Sun. The CNO cycle supplies most of the remainder. Almost all nuclear energy is generated inside about $0.25R_\odot$. The net conversion uses four protons to make a helium-4 nucleus, with positrons and electron neutrinos among the products. The solar luminosity corresponds to a mass equivalent

$$
\frac{L_\odot}{c^2}\simeq 4.3\times10^9\ \mathrm{kg\,s^{-1}},
$$

or about four million tonnes per second. The nuclear mass deficit also supplies the energy carried by neutrinos. Keeping the present rate for $10\ \mathrm{Gyr}$ would give about $7\times10^{-4}M_\odot$. Thus $10^{-3}M_\odot$ is an order of magnitude for the main sequence, over which the luminosity evolves. The mass of hydrogen processed is larger because fusion converts only a fraction of the reactants' mass into energy.

Fusion raises the helium fraction and reduces $X$ in the centre. Present-day models give central $X$ near $0.34$, with the fraction increasing outwards through the nuclear-burning region. A few per cent of the Sun's original hydrogen has been processed so far. The convective envelope remains well mixed. Microscopic diffusion and gravitational settling have nevertheless changed its composition slowly since formation.[^ch12_interior]

Outside the burning core, energy is carried mainly by radiative diffusion out to about $0.713R_\odot$. In the outer envelope the temperature gradient required to carry the luminosity by radiation exceeds the adiabatic gradient. An upward-displaced parcel then stays warmer and less dense than its surroundings. Convection transports a substantial share of the flux from this boundary to near the surface.

:::{note}
The onset of convection follows from the temperature gradients. Gas near the base of the solar convection zone is still hot enough for hydrogen and helium to be essentially fully ionised. Their partial ionisation matters in the much cooler layers closer to the surface.
:::

## Solar rotation

If we follow surface features at different heliographic latitudes, those near the equator complete a turn in about $25\ \mathrm d$. Those at higher latitudes rotate more slowly, with periods of about $34$–$35\ \mathrm d$ near the poles. The values depend on the tracer and the latitude. This is **differential rotation**. We can infer it from the passage of sunspots across the disc or measure it from the Doppler shifts of photospheric lines.[^ch12_rotation]

```{figure} _static/_chapter12/fig02_surface_rotation.png
:width: 49%
:align: center
:name: fig_ch12_surface_rotation
:alt: Schematic solar surface with rotation periods increasing from 25 days at the equator to about 35 days at high latitude

**Figure 2** Schematic sidereal periods at different latitudes. Each arrow marks a latitude circle. The longest period shown is near the pole.
```

The **sidereal period** is measured in an inertial frame. The **synodic period** is measured from Earth. As the Sun spins, Earth moves in the same sense around the Sun, so the feature must rotate farther to return to the same apparent longitude. For a circular Earth orbit the angular speeds give

$$
\frac{1}{P_{\rm syn}}=\frac{1}{P_{\rm sid}}-\frac{1}{P_\oplus},
$$

where $P_\oplus\simeq365.26\ \mathrm d$. The **Carrington rotation** adopts $P_{\rm sid}=25.38\ \mathrm d$, giving a mean $P_{\rm syn}\simeq27.28\ \mathrm d$. This fixed reference defines a longitude system and a sequence of numbered rotations. The latitude rotating at that rate depends on the rotation law or tracer used.

Helioseismology measures how rotation separates the frequencies of oscillation modes that would otherwise have the same frequency. Modes with different spatial structures sample different depths and latitudes. Their frequency splittings show that differential rotation persists throughout much of the convection zone, while much of the radiative interior rotates nearly uniformly. The narrow shear layer between them, near $0.70R_\odot$, is the **tachocline**. Constraints on the rotation of the deepest core are weaker.[^ch12_rotation]

```{figure} _static/_chapter12/fig03_tachocline.png
:width: 64%
:align: center
:name: fig_ch12_tachocline
:alt: Helioseismic rotation frequency as a function of radius for five solar latitudes

**Figure 3** Rotation frequency $\Omega/(2\pi)$ at latitudes from $0^\circ$ to $60^\circ$. At a given radius, higher frequency means a shorter period. The curves are close together in the radiative interior and separate near the base of the convection zone. A frequency of $430\ \mathrm{nHz}$ corresponds to about $27\ \mathrm d$. Credit NSO/NSF.
```

## The solar atmosphere

The solar atmosphere begins with the **photosphere**, a layer a few hundred kilometres thick from which most of the visible continuum emerges. Above it lies the **chromosphere**, which extends roughly $2\,000\ \mathrm{km}$ above the visible surface, with a height that varies across the Sun. A thin and irregular **transition region** brings the temperature up sharply towards the values of the **corona**. The corona is the outer atmosphere. It extends several solar radii and grades into the solar wind.[^ch12_atmosphere]

```{figure} _static/_chapter12/fig04_solar_layers.png
:width: 69%
:align: center
:name: fig_ch12_solar_layers
:alt: Cutaway of the Sun showing its core, radiative zone, convection zone, photosphere, chromosphere, and corona

**Figure 4** The main layers of the solar interior and atmosphere. The cutaway also shows examples of magnetic structures seen on or above the visible surface. Layer thicknesses are schematic.
```

:::{note}
The photosphere is at the outer boundary of the convective envelope, near $r=R_\odot$. The base of that envelope lies deep inside the Sun, near $0.713R_\odot$. The granular pattern at the visible surface traces the uppermost convection.
:::

In **granulation**, bright cells are associated with rising hot plasma. Gas cools near the surface and tends to sink in the darker intergranular lanes. Typical granules are about $1\,000\ \mathrm{km}$ across, roughly $1$–$2''$ as seen from Earth, and evolve over minutes. **Supergranulation** has a horizontal scale of about $30\,000\ \mathrm{km}$, or $40$–$60''$, and lasts about a day. It is most evident in horizontal velocities inferred from Doppler measurements and in the magnetic network at the cell boundaries.[^ch12_atmosphere]

```{figure} _static/_chapter12/fig05_granulation.png
:width: 86%
:align: center
:name: fig_ch12_granulation
:alt: Photospheric granulation with a 5000-kilometre scale and a side view of convection below the visible surface

**Figure 5** Solar granulation and a schematic vertical view. Compare the $5\,000\ \mathrm{km}$ scale bar with the width of a single bright cell. The vertical view relates the bright cells and dark lanes to overturning flows. Credit Pearson Education.
```

### Photosphere and limb darkening

Density rises rapidly with depth in the photosphere. The gas temperature also increases inwards, from roughly $4\,500\ \mathrm K$ near the upper photosphere to about $8\,000\ \mathrm K$ in deeper layers, depending on how the layer boundaries are defined. The continuum already shows this temperature stratification. The disc in {ref}`Figure 6 <fig_ch12_venus_transit>` is brightest near its centre and darkens towards the edge. The black silhouette of Venus during the transit of 5–6 June 2012 is near the upper limb. The smaller dark features on the disc are sunspots.[^ch12_limb]

```{figure} _static/_chapter12/fig06_venus_transit.png
:width: 61%
:align: center
:name: fig_ch12_venus_transit
:alt: Solar disc with a bright centre, darkened limb, sunspots, and Venus near the upper edge

**Figure 6** Venus in transit across the Sun on 5–6 June 2012. The photospheric brightness decreases from disc centre to limb.
```

Let $\theta$ be the angle from the local outward normal to the line of sight and put $\mu=\cos\theta$. In a locally plane-parallel atmosphere, the optical depth along the ray is $\tau_\lambda/\mu$, where $\tau_\lambda$ is the vertical optical depth at wavelength $\lambda$. The emergent continuum is most sensitive to a range of depths around $\tau_\lambda\simeq\mu$. At disc centre $\mu\simeq1$, so we sample deeper and warmer gas. Towards the limb, a smaller vertical column gives the same optical depth along the slanting ray. We see higher, cooler material and the emergent intensity is lower. The optical-depth-unity surface is an approximate formation depth. Contributions come from a finite range of depths.[^ch12_limb]

```{figure} _static/_chapter12/fig07_limb_darkening.png
:width: 44%
:align: center
:name: fig_ch12_limb_darkening
:alt: Rays at disc centre and near the limb reaching optical depth of order one in layers with different temperatures

**Figure 7** Formation of the visible continuum along a central ray (A) and an inclined ray (B). The ray near the limb samples a cooler layer at optical depth of order unity. The paths labelled $L$ are schematic.
```

Limb darkening depends on wavelength through the opacity and the temperature dependence of the source function. It must also be included when modelling exoplanet transits. For a planet of a given projected area, the loss of light is greater across a bright part of the stellar disc than across a dark part. The intensity profile therefore affects the shape of the transit and the radius inferred from the light curve.

### Chromosphere

Above the photospheric temperature minimum, the mean temperature rises through the **chromosphere** while the density continues to fall. The chromosphere is structured and time dependent. At the edge of a total solar eclipse it forms a thin reddish rim, largely due to hydrogen H$\alpha$ emission. The red structures projecting above it are prominences.

```{figure} _static/_chapter12/fig08_chromosphere_eclipse.png
:width: 58%
:align: center
:name: fig_ch12_chromosphere_eclipse
:alt: The pink chromospheric rim and prominences around the dark lunar disc during a total solar eclipse

**Figure 8** The Moon masks the photosphere during totality. The narrow red rim and prominences stand out against the dark lunar disc. The fainter, extended light comes from the corona.
```

At the beginning and end of totality, the photospheric continuum is briefly obscured while a thin arc of the chromosphere remains visible. A slitless spectrograph then shows bright arcs at the wavelengths of chromospheric emission lines. The result is a **flash spectrum**. Prominent lines include those of hydrogen, Ca II, and Mg II in their respective wavelength ranges. A yellow line near $587.6\ \mathrm{nm}$, observed during the 1868 eclipse, led to the identification of helium in the Sun. Modern narrowband imaging and spectroscopy can study the chromosphere outside eclipses.[^ch12_chromosphere]

```{figure} _static/_chapter12/fig09_flash_spectrum.png
:width: 91%
:align: center
:name: fig_ch12_flash_spectrum
:alt: An eclipsed Sun beside a dispersed flash spectrum with curved chromospheric emission lines

**Figure 9** Flash spectrum at a solar eclipse. The coloured arcs are images of the emitting limb dispersed to the wavelengths of individual spectral lines.
```

### Corona

The **corona** is a very dilute plasma, with typical temperatures of order $10^6\ \mathrm K$ and hotter structures in active regions. At visible wavelengths the **K corona** is produced by electron scattering of photospheric light. Thermal electron motions smear the Fraunhofer absorption lines. The **F corona** is sunlight scattered by interplanetary dust, so Fraunhofer lines remain detectable. These components overlap along the line of sight. The F component becomes relatively more important farther from the limb. A third component consists of emission lines from highly ionised atoms. Fe XIII, for example, has lost twelve electrons. A high temperature implies a large average thermal energy per particle, but the small number density keeps the thermal energy per unit volume low. How magnetic fields supply and dissipate the energy that heats the corona remains an active question.[^ch12_corona]

An eclipse suppresses the bright photospheric light and reveals white-light coronal streamers. A coronagraph provides an artificial occultation, while extreme-ultraviolet and X-ray imaging can trace hot coronal structures projected against the disc. The total solar eclipse of 21 August 2017 provided a test of a coronal model constrained by photospheric magnetic observations. The broad streamer pattern in {ref}`Figure 10 <fig_ch12_corona_prediction>` is present in both the prediction and the observation.[^ch12_eclipse]

```{figure} _static/_chapter12/fig10_corona_prediction.png
:width: 97%
:align: center
:name: fig_ch12_corona_prediction
:alt: Coronal model and white-light observation at the total solar eclipse on 21 August 2017

**Figure 10** Model prediction (left) and processed eclipse observation (right) for 21 August 2017. The coronal streamers trace the large-scale magnetic structure. Credits Predictive Science, Inc. (model) and Miloslav Druckmüller, Peter Aniol, and Shadia Habbal (observation).
```

## The solar magnetic field

The **solar dynamo** sustains the magnetic field through motions of electrically conducting plasma. Differential rotation shears a large-scale field with a component in meridional planes (**poloidal field**) and develops a component wrapped around the rotation axis (**toroidal field**). Convection and large-scale flows help redistribute magnetic flux. The systematic tilt, dispersal, and transport of emerging bipolar regions also help rebuild the poloidal field with reversed polarity. The sunspot cycle lasts about $11$ years. The large-scale magnetic field returns to the same polarity after two such cycles, about $22$ years.[^ch12_dynamo]

```{figure} _static/_chapter12/fig11_dynamo.png
:width: 88%
:align: center
:name: fig_ch12_dynamo
:alt: Three schematic stages of solar rotation winding a poloidal field and bringing magnetic loops to the surface

**Figure 11** Schematic winding of an initially poloidal field by differential rotation. Emerging loops can produce bipolar active regions. The drawing illustrates field amplification and emergence in one part of the magnetic cycle.
```

Magnetic pressure $B^2/(2\mu_0)$ contributes to the total pressure in a magnetised region. In approximate pressure balance with its surroundings the gas pressure can then be lower. A corresponding density deficit makes the structure buoyant. If a magnetic loop rises through the photosphere, its two legs can appear as regions of opposite magnetic polarity and may contain sunspots. The field above the surface can support a prominence. When the field is highly stressed, local **magnetic reconnection** can change its connectivity and release stored energy. The global polarity reversal involves the evolution and transport of flux over the cycle.[^ch12_dynamo]

## The Sun in H-alpha

The Balmer H$\alpha$ line at about 6562.8 Å in air corresponds to the hydrogen transition between levels $n=3$ and $n=2$. A solar filter with a passband of about 0.5–1.0 Å centred on the line suppresses most of the nearby photospheric continuum and makes chromospheric structures visible. On the disc, cool material held above the lower atmosphere can appear as dark **filaments**. At the limb the same kind of material can appear as bright **prominences** against space. Short, narrow jets called **spicules** give the limb a fine, irregular fringe. Plages and some flares also brighten in H$\alpha$.[^ch12_chromosphere]

```{figure} _static/_chapter12/fig12_halpha_sun.png
:width: 64%
:align: center
:name: fig_ch12_halpha_sun
:alt: Full solar disc in H-alpha with dark filaments, bright active regions, and fine structures at the limb

**Figure 12** The solar disc in H$\alpha$. Look for bright plages and dark filaments across the disc, bright prominences in projection beyond the limb, and a fine fringe of spicules along the edge.
```

```{figure} _static/_chapter12/fig13_halpha_instrument.png
:width: 65%
:align: center
:name: fig_ch12_halpha_instrument
:alt: Narrowband solar H-alpha filter and a dedicated solar telescope

**Figure 13** Examples of a solar H$\alpha$ filter and a dedicated telescope. Direct observation of the Sun requires a complete system designed for solar use, including the appropriate energy rejection and blocking components.
```

## Sunspots

Telescopic records began around 1610–1611, with observations by Thomas Harriot, Galileo Galilei, Johannes Fabricius, and Christoph Scheiner. Sunspots are dark photospheric structures with strong magnetic fields. The field reduces convective heat transport and the emergent intensity falls. A large spot has a dark central **umbra**, often around $4\,000\ \mathrm K$, and a surrounding filamentary **penumbra** at higher temperature. A temperature deficit of about $1\,500\ \mathrm K$ describes a representative umbra. The exact contrast depends on the spot and on wavelength.[^ch12_spots]

```{figure} _static/_chapter12/fig14_sunspots.png
:width: 96%
:align: center
:name: fig_ch12_sunspots
:alt: Sunspot groups showing dark umbrae, filamentary penumbrae, and an Earth disc for size comparison

**Figure 14** White-light sunspot groups. The darkest cores are umbrae and the lighter, radially structured regions are penumbrae. The Earth symbol gives an approximate comparison of sizes.
```

A diameter of $10\,000\ \mathrm{km}$ is comparable to Earth's $12\,742\ \mathrm{km}$ diameter. Spot sizes span a wide range. The optical surface inside a large spot lies geometrically below that of the quiet photosphere, a feature called the **Wilson depression**. Spots typically persist for days or weeks and some large active regions survive for more than one rotation. Like other identifiable surface features, they can be followed across the disc to estimate the solar rotation period.

## Sunspot cycles

The number of sunspots and sunspot groups rises and falls on a cycle of about eleven years. The period and amplitude both vary. Historical records show the **Maunder minimum**, roughly 1645–1715, the lower activity of the **Dalton minimum** around 1790–1830, and a period of elevated activity in the twentieth century often called the **Modern Maximum**. Counts from different epochs depend on the available observations and on how they are calibrated. Predictions use a physical or statistical model and can be evaluated against subsequent counts.[^ch12_cycles]

```{figure} _static/_chapter12/fig15_historical_sunspots.png
:width: 92%
:align: center
:name: fig_ch12_historical_sunspots
:alt: Reconstructed historical monthly and smoothed group sunspot numbers from the seventeenth through twentieth centuries

**Figure 15** Historical group sunspot number. Low activity in the second half of the seventeenth century marks the Maunder minimum. The weaker cycles around 1800 mark the Dalton minimum. Group numbers and the International Sunspot Number have different normalisations. Credit Clette et al. (2014), Fig. 9, using the Hoyt and Schatten series.
```

```{figure} _static/_chapter12/fig16_cycle25_forecast.png
:width: 65%
:align: center
:name: fig_ch12_cycle25_forecast
:alt: Observed and simulated sunspot cycles with a historical forecast range for cycle 25

**Figure 16** Historical example of a forecast for solar cycle 25. Grey shows the observed record available when the forecast was made. Red shows simulated or predicted cycles, and blue shows the range forecast for cycle 25. Credit Bhowmik and Nandy (2018).
```

The SILSO series places the observed maximum in October 2024, when the 13-month-smoothed sunspot number reached about 161. The forecast placed the peak around 2024 and underestimated its amplitude.[^ch12_cycle25]

Plotting the latitude of each sunspot group against time gives a **butterfly diagram**. At the beginning of a cycle, spots preferentially emerge around $30^\circ$–$40^\circ$ in both hemispheres. The belts of emergence move towards the equator as the cycle progresses. New-cycle spots can appear at higher latitude while the last groups of the previous cycle are still emerging at low latitude. The pattern describes where new groups emerge over years. Individual spots are much shorter lived.

```{figure} _static/_chapter12/fig17_butterfly_diagram.png
:width: 96%
:align: center
:name: fig_ch12_butterfly_diagram
:alt: Latitude and area of sunspots from about 1870 to 2020, with pairs of equatorward drifting belts

**Figure 17** Sunspot butterfly diagram. Each pair of wings traces the equatorward migration of the emergence belts. Colour encodes sunspot area in parts per million of the visible hemisphere. The equator is marked EQ.
```

:::{note}
In a bipolar group, the leading and following spots have opposite magnetic polarities. **Hale's polarity law** describes the statistical pattern of the leading polarity. It is opposite in the two hemispheres during a given cycle and reverses between successive cycles. The butterfly diagram shows preferred latitudes of emergence. Groups can emerge at a range of longitudes within each belt.
:::

## Loop prominences

An emerging magnetic loop can intersect the photosphere at two footpoints of opposite polarity. Plasma above the surface is constrained by the field and can trace arch-shaped structures. Cool, dense material on an arch can make a **loop prominence** visible in H$\alpha$. Bright loops in extreme ultraviolet can trace much hotter coronal plasma. An example is the active region studied in May 2018 with a rocket-borne High Resolution Coronal Imager (**Hi-C**). A loop's appearance depends on the emitting plasma and on the observing passband.[^ch12_prominences]

```{figure} _static/_chapter12/fig18_hic_loops.png
:width: 92%
:align: center
:name: fig_ch12_hic_loops
:alt: Full-disc extreme-ultraviolet image and a magnified view of fine coronal strands in a solar active region

**Figure 18** The box on the full-disc SDO image (left) identifies active region 12712, enlarged at right. The inset marks the location of fine coronal strands studied with Hi-C. These extreme-ultraviolet images show the hot corona. Credit NASA and the University of Central Lancashire.
```

## Prominences

Prominence material is comparatively cool, typically of order $10^4$–$2\times10^4\ \mathrm K$, and dense for its height in the corona. Magnetic forces can support the material, often in dips of field lines. Flow can occur along the field. A **quiescent prominence** can persist for days or much longer and often shows slowly moving threads. **Loop prominences** trace arch-shaped fields, especially near active regions. An **eruptive prominence** rises rapidly as its magnetic configuration loses stability. Some eruptions carry the prominence material away in a coronal mass ejection.[^ch12_prominences]

```{figure} _static/_chapter12/fig19_prominences.png
:width: 91%
:align: center
:name: fig_ch12_prominences
:alt: Erupting prominence with extended arches and a quiescent prominence with many upright threads

**Figure 19** Examples of an eruptive prominence (left) and a quiescent prominence (right). The quiescent example has the appearance of a hedge of fine threads.
```

## Faculae and plages

**Faculae** are bright photospheric features associated with concentrations of magnetic flux. Near the limb, a ray can see into the hot walls around a small magnetic concentration, which accounts for much of the visible continuum contrast. Network faculae trace small magnetic concentrations in intergranular lanes and collect along supergranular boundaries. Active-region faculae accompany sunspots and may remain visible after a group decays. **Plages** are bright chromospheric regions associated with magnetic activity. They are conspicuous in the cores of Ca II H and K and in H$\alpha$.[^ch12_faculae]

```{figure} _static/_chapter12/fig20_faculae.png
:width: 62%
:align: center
:name: fig_ch12_faculae
:alt: Full-disc solar image with dark sunspots, bright active regions, and a fine bright network

**Figure 20** Bright active regions and the quieter network are visible alongside darker sunspots. The concentrated bright patches trace active regions and the finer pattern traces the network.
```

The **total solar irradiance** is the bolometric power received per unit area at a reference distance of $1\ \mathrm{au}$, about $1\,361\ \mathrm{W\,m^{-2}}$. A sunspot group can reduce the irradiance while it crosses the disc. Over a typical cycle, bright magnetic structures more than compensate, so the average irradiance is higher near maximum by about $0.1\%$ relative to minimum. The fractional change can be much larger in individual ultraviolet bands.[^ch12_faculae]

## Flares

A **solar flare** is a rapid increase in emission driven by the release of stored magnetic energy, generally through reconnection in an active region. Part of the energy heats the plasma, and part accelerates electrons and ions. These processes can produce optical and ultraviolet brightening, X-rays, and radio bursts. Fine impulsive structure can evolve within seconds. A flare can last minutes to hours, depending on its size, the wavelength, and which phase is being measured.[^ch12_eruptions]

```{figure} _static/_chapter12/fig21_flare_evolution.png
:width: 96%
:align: center
:name: fig_ch12_flare_evolution
:alt: Two extreme-ultraviolet views of a solar active region at lower and higher flare intensity

**Figure 21** An active region at two emission levels in an SDO extreme-ultraviolet sequence. The intense brightening at right marks the flare. Credit NASA/SDO.
```

```{figure} _static/_chapter12/fig22_flare_wavelengths.png
:width: 92%
:align: center
:name: fig_ch12_flare_wavelengths
:alt: A solar flare shown in six ultraviolet and extreme-ultraviolet passbands of the Solar Dynamics Observatory

**Figure 22** A flare observed by SDO in channels centred at 1600, 304, 171, 335, 94, and 131 Å. The channels have different temperature responses, so the flare and the surrounding loops look different from one panel to another. The colours identify the passbands. Credit NASA/SDO.
```

## Coronal mass ejections

A **coronal mass ejection** (CME) expels magnetised plasma from the corona into interplanetary space. A flare and a CME can accompany the same magnetic eruption. A flare is identified by its emission and a CME by the outward-moving plasma. A fast CME can drive a shock that accelerates particles. The accelerated particles and the bulk ejecta have very different speeds. Particles travelling at a substantial fraction of $c$ may be detected near Earth within minutes to hours. The bulk of an Earth-directed CME typically takes one to several days, depending on its speed and interaction with the solar wind. CME occurrence rises from roughly a few per week near solar minimum to several per day at active maximum, with observed rates depending on detection thresholds.[^ch12_eruptions]

```{figure} _static/_chapter12/fig23_cme_coronagraph.png
:width: 62%
:align: center
:name: fig_ch12_cme_coronagraph
:alt: Four coronagraph frames from 5 and 6 August 1999 showing an outward-expanding coronal mass ejection

**Figure 23** A CME leaving the Sun on 5–6 August 1999. Read from upper left to lower right. A coronagraph blocks direct sunlight. The white circle marks the position and apparent size of the photospheric disc. Credit SOHO/LASCO.
```

Flare X-rays and extreme-ultraviolet photons can promptly increase ionisation on Earth's sunlit side and disrupt shortwave radio. A CME that encounters Earth can disturb the magnetosphere, particularly if its field has a sustained southward component. Reconnection then couples the incoming flow to Earth's field. Energy deposited in the upper atmosphere can enhance the aurora. The delay between an eruption and the storm reflects the propagation time of the material, whereas the radiative effect follows the roughly eight-minute light travel time.[^ch12_eruptions]

```{figure} _static/_chapter12/fig24_cme_earth.png
:width: 90%
:align: center
:name: fig_ch12_cme_earth
:alt: A coronal mass ejection approaching Earth's magnetic field with oppositely directed field components

**Figure 24** Schematic Sun–Earth interaction. The orientation of the magnetic field carried by the CME helps determine how effectively the disturbance couples to Earth's magnetosphere. Distances and sizes are schematic.
```

## Radio and X-ray emission

The quiet Sun emits radio waves, including thermal free–free emission from the ionised atmosphere. Active regions can add gyroresonance emission and flares can produce strong bursts from accelerated particles and coherent plasma processes. The Sun is an exceptionally bright radio source from Earth. During some bursts the flux density in a given band can be orders of magnitude above its quiet value. An enhancement by a factor of $10^5$ describes an extreme frequency- and event-dependent ratio.[^ch12_radio]

Soft X-rays mainly trace hot coronal plasma. Active regions often contain bright loops. Smaller **X-ray bright points** can persist for hours and frequently overlie small magnetic bipoles. **Coronal holes** are relatively dark because they contain less emitting plasma along the line of sight. They are associated with open magnetic fields and can occur at low latitudes, although persistent polar holes are particularly prominent near solar minimum.[^ch12_radio]

```{figure} _static/_chapter12/fig25_radio_xray.png
:width: 93%
:align: center
:name: fig_ch12_radio_xray
:alt: False-colour solar radio map at 5 gigahertz and soft X-ray image of the solar corona

**Figure 25** The Sun at $5\ \mathrm{GHz}$ (left) and in X-rays (right). Bright structures mark emission from different atmospheric conditions in the two bands. The images use separate intensity scales.
```

## Solar wind

The **solar wind** is the continuous outflow of ionised gas from the corona. It consists mainly of electrons and protons, with helium nuclei and trace heavier ions. Near Earth a typical proton density is $5$–$10\ \mathrm{cm^{-3}}$, with substantial fluctuations. Slow streams often travel at $300$–$500\ \mathrm{km\,s^{-1}}$, while fast streams from coronal holes can reach $600$–$800\ \mathrm{km\,s^{-1}}$. The rotating Sun carries open magnetic flux into interplanetary space. The outward motion and rotation give the field an approximate spiral shape. The associated solar mass-loss rate is of order $2$–$3\times10^{-14}M_\odot\,\mathrm{yr^{-1}}$.[^ch12_wind]

**Space weather** concerns changes in the radiation, particle, and magnetic environment from the Sun to Earth and elsewhere in the heliosphere. Both disturbed solar wind streams and episodic eruptions can affect the magnetosphere, the ionosphere, and the upper atmosphere. Solar irradiance variability also changes the radiative forcing of the atmosphere. This is a separate process from the immediate geomagnetic response to a solar wind disturbance.

```{figure} _static/_chapter12/fig26_space_weather.png
:width: 87%
:align: center
:name: fig_ch12_space_weather
:alt: The solar wind and solar radiation interacting with Earth's space environment and technological systems

**Figure 26** Solar activity affects satellites, communications, navigation, and the upper atmosphere through several channels. The schematic distinguishes radiation, energetic particles, and the magnetised solar wind. Credit ESA.
```

## The Sun as a star

The Sun is the reference case for studying stellar observables such as magnitude, colour, spectral activity indices, and apparent radial velocity. Its proximity allows spatially resolved measurements that can be compared with the light integrated over the disc. Other stars can be studied with asteroseismology and, in favourable cases, spatially resolved imaging. On the Sun we can relate these techniques to measurements of individual structures.

At the **Telescopio Nazionale Galileo**, a small solar telescope feeds disc-integrated sunlight to the **HARPS-N** spectrograph. The measured $R'_{\rm HK}$ index estimates the chromospheric emission in the cores of Ca II H and K relative to the bolometric flux after subtracting the photospheric contribution. A *filling factor* is the fraction of the disc covered by a particular class of feature. In {ref}`Figure 27 <fig_ch12_harpsn>`, $R'_{\rm HK}$ tracks the coverage of bright magnetic regions more closely than the sunspot coverage. There is also a radial-velocity consequence. As active features cross a rotating disc, they change the weights of the approaching and receding sides and alter the contribution of convective flows to the spectral lines. The apparent velocities matter when we look for the small Doppler shifts of planets around other stars.[^ch12_harps]

```{figure} _static/_chapter12/fig27_harpsn.png
:width: 95%
:align: center
:name: fig_ch12_harpsn
:alt: HARPS-N calcium activity index and magnetic filling factors in the Sun observed as a star

**Figure 27** Top, solar $\log R'_{\rm HK}$ (red) and the total magnetic filling factor (black) versus time in days. Bottom, the index versus total, bright-region, and sunspot filling factors. The bright-region area shows a clear correlation with the chromospheric index. Data from Milbourne et al. (2019), Fig. 2.
```

For solar twins, chromospheric emission generally declines with age as magnetic braking slows rotation. {ref}`Figure 28 <fig_ch12_activity_age>` shows one calibration with a temperature-corrected index scaling approximately as $\mathrm{age}^{-0.52}$. Stellar activity cycles and differences between stars introduce scatter, so the relation gives an age estimate with finite precision.[^ch12_age]

```{figure} _static/_chapter12/fig28_activity_age.png
:width: 65%
:align: center
:name: fig_ch12_activity_age
:alt: Chromospheric calcium H and K index decreasing with stellar age for solar twins

**Figure 28** An age–activity relation for solar twins. The vertical axis is the logarithm of the temperature-corrected chromospheric index. The red marker identifies the Sun. Credit Lorenzo-Oliveira et al. (2018).
```

## The solar neutrino problem

The proton–proton chain produces **electron neutrinos**. The Sun is nearly transparent to them, so they provide a direct probe of nuclear reactions now occurring in the core. Experiments respond to different parts of the solar neutrino spectrum. The initial result from the **Homestake** chlorine experiment was published in 1968. After extended observations, the capture rate was about one third of the rate predicted with the assumption that all neutrinos reached Earth as electron neutrinos. The chlorine reaction has an energy threshold of about $0.814\ \mathrm{MeV}$. Its signal was dominated by higher-energy $^8\mathrm B$ neutrinos and included contributions from other sources, such as the upper $^7\mathrm{Be}$ line. The abundant low-energy neutrinos of the primary pp reaction lay below threshold.[^ch12_neutrinos]

The gallium experiments GALLEX and SAGE reached lower energies in the 1990s and were sensitive to pp neutrinos. Their radiochemical capture rates combined contributions from several reactions. The measured-to-predicted ratios in chlorine and gallium were therefore ratios of detector-specific rates, with different energy weightings. Borexino later measured the pp component spectroscopically through neutrino–electron scattering.[^ch12_neutrinos]

The decisive comparison came from the **Sudbury Neutrino Observatory** (SNO). In heavy water, a charged-current reaction on deuterium detects electron neutrinos, while a neutral-current reaction detects all three active flavours with approximately equal sensitivity. In the $^8\mathrm B$ energy range, the electron-neutrino component was much smaller than the total active flux, and that total agreed with solar-model predictions within the uncertainties. Electron neutrinos produced in the Sun can arrive as muon or tau neutrinos. This is **neutrino oscillation**. The flavour states are mixtures of mass states with non-zero mass-squared differences. Interactions with matter inside the Sun help determine the energy dependence of the flavour conversion.[^ch12_sno]

```{figure} _static/_chapter12/fig29_neutrino_nobels.png
:width: 96%
:align: center
:name: fig_ch12_neutrino_nobels
:alt: Nobel laureates Raymond Davis Jr., Masatoshi Koshiba, Riccardo Giacconi, Takaaki Kajita, and Arthur B. McDonald

**Figure 29** Physics Nobel laureates for 2002 (left group) and 2015 (right group). In 2002 Raymond Davis Jr. and Masatoshi Koshiba shared half the prize for cosmic neutrino detection. Riccardo Giacconi received the other half for work leading to the discovery of cosmic X-ray sources. In 2015 Takaaki Kajita and Arthur B. McDonald shared the prize for neutrino oscillations, with evidence from atmospheric and solar neutrinos, respectively. Portrait credits appear below the photographs.
```

## Studying the Sun

Different spacecraft answer complementary questions about the Sun and its environment. A disc imager tracks the evolution of a source region. A coronagraph follows material as it leaves the Sun. An in situ instrument measures the local particles and fields when the flow reaches the spacecraft.[^ch12_missions]

The **Solar Dynamics Observatory** (SDO, NASA) monitors the Sun from Earth orbit. HMI maps the photospheric velocity and magnetic field for helioseismology and magnetic studies. AIA images the disc and inner corona in several ultraviolet and extreme-ultraviolet bands. EVE measures the Sun's extreme-ultraviolet irradiance.

```{figure} _static/_chapter12/fig30_sdo.png
:width: 60%
:align: center
:name: fig_ch12_sdo
:alt: Artist's view of the Solar Dynamics Observatory spacecraft in Earth orbit

**Figure 30** Solar Dynamics Observatory. Credit NASA.
```

**Parker Solar Probe** (NASA) makes in situ measurements of particles and electromagnetic fields near the Sun. Successive close approaches allow it to sample the corona and the young solar wind before the flow has evolved far from its source.

```{figure} _static/_chapter12/fig31_parker.png
:width: 62%
:align: center
:name: fig_ch12_parker
:alt: Artist's view of Parker Solar Probe and its heat shield near the Sun

**Figure 31** Parker Solar Probe. Its heat shield protects the spacecraft and instruments during close passes. Credit NASA/Johns Hopkins APL.
```

**Solar Orbiter** (ESA with NASA participation) combines remote sensing of the solar surface and corona with in situ sampling of the solar wind. Its increasingly inclined orbit makes it possible to observe the polar regions from higher heliographic latitudes than near-Earth missions can reach.

```{figure} _static/_chapter12/fig32_solar_orbiter.png
:width: 64%
:align: center
:name: fig_ch12_solar_orbiter
:alt: Artist's view of Solar Orbiter with solar panels extended in front of the Sun

**Figure 32** Solar Orbiter. Credit ESA.
```

The **Solar and Heliospheric Observatory** (SOHO, ESA/NASA) observes from an orbit around the Sun–Earth $L_1$ point. Its measurements link the solar interior, the corona, and the solar wind. The LASCO coronagraphs monitor outward-moving material and supply sequences such as {ref}`Figure 23 <fig_ch12_cme_coronagraph>`.

```{figure} _static/_chapter12/fig33_soho.png
:width: 46%
:align: center
:name: fig_ch12_soho
:alt: Illustration of the Solar and Heliospheric Observatory spacecraft

**Figure 33** Solar and Heliospheric Observatory. Credit ESA/NASA.
```

The **Solar Terrestrial Relations Observatory** (STEREO, NASA) was launched as a pair. The Ahead (A) spacecraft moved ahead of Earth in its orbit and Behind (B) fell behind. Separated observing longitudes made it possible to view the same event from different directions and reconstruct the three-dimensional geometry of CMEs, reducing ambiguities from projection onto a single sky plane.

```{figure} _static/_chapter12/fig34_stereo.png
:width: 88%
:align: center
:name: fig_ch12_stereo
:alt: The two STEREO spacecraft viewing the active Sun from different directions

**Figure 34** The STEREO mission's original two-spacecraft configuration. Credit NASA.
```

## References

- Barbieri, C., and Bertini, I. (2021), *Fundamentals of Astronomy*, 2nd ed., §§15.3 and 16.4, printed pp. 227–231 and 252–254 (PDF pp. 246–250 and 271–273).
- Hanslmeier, A. (2023), *Introduction to Astronomy and Astrophysics*, §§7.1–7.6, printed pp. 251–300 (PDF pp. 268–317).
- Karttunen, H., et al. (eds., 2017), *Fundamental Astronomy*, 6th ed., §§13.1–13.4, printed pp. 283–297 (PDF pp. 289–303).
- Seeds, M. A., Backman, D. E., and Wegryn, E. J. (2026), *Foundations of Astronomy*, 15th ed., Chapter 8, §§8-1–8-3, printed pp. 154–179 (PDF pp. 175–200).

[^ch12_constants]: Hanslmeier (2023), §§7.1.1 and 7.1.4–7.1.7, pp. 252 and 254–256 (PDF pp. 269 and 271–273). [Prša et al. (2016), IAU 2015 Resolution B3](https://doi.org/10.3847/0004-6256/152/2/41). [IAU Resolution B2 on bolometric magnitudes](https://arxiv.org/abs/1510.06262). [Willmer (2018), solar photometry](https://doi.org/10.3847/1538-4365/aabfdf) and [Johnson passband table](https://mips.as.arizona.edu/~cnaw/sun.html).

[^ch12_properties]: Karttunen et al. (2017), §13.1, pp. 283–285 (PDF pp. 289–291). Barbieri and Bertini (2021), §16.4, pp. 252–254 (PDF pp. 271–273). [Vinyoles et al. (2017), standard solar models](https://doi.org/10.3847/1538-4357/835/2/202).

[^ch12_composition]: [Asplund, Amarsi, and Grevesse (2021), present-day solar abundances](https://arxiv.org/abs/2105.01661). [Vinyoles et al. (2017), model calibration and diffusion](https://doi.org/10.3847/1538-4357/835/2/202).

[^ch12_interior]: Hanslmeier (2023), §7.2.2, pp. 260–261 (PDF pp. 277–278). Karttunen et al. (2017), §13.1, pp. 283–285 (PDF pp. 289–291). Seeds et al. (2026), §8-3, pp. 172–179 (PDF pp. 193–200). [Vinyoles et al. (2017), structure and composition](https://doi.org/10.3847/1538-4357/835/2/202).

[^ch12_rotation]: Hanslmeier (2023), §§7.1.1 and 7.5, pp. 252 and 287–293 (PDF pp. 269 and 304–310). Karttunen et al. (2017), §13.1, pp. 285–286 (PDF pp. 291–292). [Schou et al. (1998), helioseismic measurements of solar rotation](https://doi.org/10.1086/306146).

[^ch12_atmosphere]: Hanslmeier (2023), §7.2, pp. 259–266 (PDF pp. 276–283). Karttunen et al. (2017), §13.2, pp. 286–289 (PDF pp. 292–295). Seeds et al. (2026), §8-1, pp. 154–160 (PDF pp. 175–181).

[^ch12_limb]: Hanslmeier (2023), §7.2.3, pp. 261–264 (PDF pp. 278–281). Seeds et al. (2026), §8-1, pp. 154–156 (PDF pp. 175–177). [NASA Earth Observatory, the 2012 transit of Venus](https://science.nasa.gov/earth/earth-observatory/viewing-the-transit-of-venus-from-space-78196/).

[^ch12_chromosphere]: Hanslmeier (2023), §7.2.4, p. 264 (PDF p. 281). Karttunen et al. (2017), §13.2, pp. 287–289 (PDF pp. 293–295). [NASA, solar science timeline](https://www.nasa.gov/history/spots-waves-and-wind-a-solar-science-timeline-full-text/).

[^ch12_corona]: Barbieri and Bertini (2021), §15.3, pp. 227–231 (PDF pp. 246–250). Hanslmeier (2023), §7.2.5, pp. 264–266 (PDF pp. 281–283). Karttunen et al. (2017), §13.2, pp. 289–290 (PDF pp. 295–296).

[^ch12_eclipse]: [Mikić et al. (2018), prediction and observations of the 2017 eclipse corona](https://doi.org/10.1038/s41550-018-0562-5). [NASA, eclipse comparison and credits](https://science.nasa.gov/solar-system/skywatching/scientists-use-nasa-data-to-predict-solar-corona-before-eclipse/).

[^ch12_dynamo]: Hanslmeier (2023), §§7.4.1 and 7.6, pp. 281–282 and 293–300 (PDF pp. 298–299 and 310–317). Karttunen et al. (2017), §13.3, pp. 292–294 (PDF pp. 298–300). Seeds et al. (2026), §8-2, pp. 161–168 (PDF pp. 182–189).

[^ch12_spots]: Hanslmeier (2023), §7.3.1, pp. 266–270 (PDF pp. 283–287). Karttunen et al. (2017), §13.3, pp. 290–292 (PDF pp. 296–298). [High Altitude Observatory, early telescopic records](https://www2.hao.ucar.edu/education/solar-physics-timeline/1600-1799).

[^ch12_cycles]: Hanslmeier (2023), §§7.3.1 and 7.4.1–7.4.3, pp. 266–270 and 281–284 (PDF pp. 283–287 and 298–301). Karttunen et al. (2017), §13.3, pp. 290–293 (PDF pp. 296–299). [Clette et al. (2014), historical sunspot counts](https://arxiv.org/abs/1407.3231). [Bhowmik and Nandy (2018), cycle 25 forecast](https://doi.org/10.1038/s41467-018-07690-0). [NOAA, observed and predicted cycle progression](https://www.spaceweather.gov/products/solar-cycle-progression).

[^ch12_cycle25]: [SILSO, observed maxima and minima of the solar cycles](https://www.sidc.be/SILSO/cyclesminmax).

[^ch12_prominences]: Hanslmeier (2023), §7.3.3, pp. 271–272 (PDF pp. 288–289). Karttunen et al. (2017), §13.3, pp. 293–295 (PDF pp. 299–301). [NASA, Hi-C observations of 29 May 2018](https://www.nasa.gov/solar-system/rocket-borne-telescope-detects-super-fine-strands-on-the-sun/).

[^ch12_faculae]: Hanslmeier (2023), §§7.3.2 and 7.4.3, pp. 270–271 and 283–284 (PDF pp. 287–288 and 300–301). Karttunen et al. (2017), §13.3, pp. 293–294 (PDF pp. 299–300). [Kopp and Lean (2011), total solar irradiance](https://doi.org/10.1029/2010GL045777).

[^ch12_eruptions]: Hanslmeier (2023), §§7.3.4 and 7.4.1, pp. 272–276 and 281–282 (PDF pp. 289–293 and 298–299). Karttunen et al. (2017), §§13.3–13.4, pp. 295–297 (PDF pp. 301–303). [NOAA, Space Weather FAQ](https://www.spaceweather.gov/content/space-weather-faq-frequently-asked-questions).

[^ch12_radio]: Hanslmeier (2023), §§7.3.5–7.3.6, pp. 276–280 (PDF pp. 293–297). Karttunen et al. (2017), §13.3, pp. 295–296 (PDF pp. 301–302).

[^ch12_wind]: Hanslmeier (2023), §§7.4 and 7.6, pp. 281–287 and 299–300 (PDF pp. 298–304 and 316–317). Karttunen et al. (2017), §13.4, pp. 296–297 (PDF pp. 302–303). Seeds et al. (2026), §8-2, pp. 168–170 (PDF pp. 189–191).

[^ch12_harps]: [Dumusque et al. (2015), HARPS-N observes the Sun as a star](https://arxiv.org/abs/1511.02267). [Milbourne et al. (2019), magnetic filling factors and solar radial velocities](https://arxiv.org/abs/1902.04184).

[^ch12_age]: [Lorenzo-Oliveira et al. (2018), age–chromospheric activity of solar twins](https://doi.org/10.1051/0004-6361/201629294).

[^ch12_neutrinos]: Karttunen et al. (2017), §13.1, pp. 284–285 (PDF pp. 290–291). [Davis, Harmer, and Hoffman (1968), Homestake](https://doi.org/10.1103/PhysRevLett.20.1205). [GALLEX Collaboration (1992), gallium capture rates](https://doi.org/10.1016/0370-2693%2892%2991521-A). [Borexino Collaboration (2014), spectroscopy of pp neutrinos](https://doi.org/10.1038/nature13702).

[^ch12_sno]: [SNO Collaboration (2002), neutral-current evidence for neutrino flavour conversion](https://doi.org/10.1103/PhysRevLett.89.011301). [The Nobel Prize in Physics 2002](https://www.nobelprize.org/prizes/physics/2002/summary/). [The Nobel Prize in Physics 2015](https://www.nobelprize.org/prizes/physics/2015/summary/).

[^ch12_missions]: [NASA, missions exploring the Sun](https://science.nasa.gov/sun/exploration/). [NASA, Solar Dynamics Observatory](https://science.nasa.gov/mission/sdo/). [NASA, Parker Solar Probe](https://science.nasa.gov/mission/parker-solar-probe/). [ESA, Solar Orbiter](https://www.esa.int/Science_Exploration/Space_Science/Solar_Orbiter). [NASA, SOHO](https://science.nasa.gov/mission/soho/). [NASA, STEREO](https://science.nasa.gov/mission/stereo/).
