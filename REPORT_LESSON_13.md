# Lesson 13 — Scientific review and implementation report

## Corrections and qualifications

| Slide | Original issue | Treatment in chapter |
|---|---|---|
| 2 | 51 Peg b mass described as true mass | Specifies minimum mass; first confirmed planet around a Sun-like main-sequence star. |
| 4 | Solar System IAU definition applied directly to exoplanets | Distinguishes the formal Solar System definition from extrasolar working definitions. |
| 4 | Ice giants defined by a freezing-point threshold | Describes relative heavy-element enrichment and formation materials instead. |
| 5 | Super-Earths necessarily rocky, mini-Neptunes necessarily H–He rich | Ranges are illustrative; mass and radius alone do not uniquely establish composition. TOI-561 description attributed to discovery analysis rather than a current census. |
| 6 | HB typo; greenhouse effects excluded | Uses HZ; explicitly distinguishes climate-dependent HZ limits from actual habitability. |
| 7 | Letters strictly assigned in discovery order | Qualifies as usual discovery/announcement convention. |
| 8–9 | Transit effective only from space; underlying distribution unknown | Explains ground-based discoveries and statistical correction for selection effects. |
| 10 | RV mass product presented without approximation | Gives exact semi-amplitude and planetary limit; distinguishes mass function. Assumes edge-on circular orbits and solar-mass host for table. Neptune at 0.1 AU gives about 4.85 m/s and at 1 AU 1.53 m/s using standard masses. |
| 11 | Pixel scale 0.016 Å | Recalculated as 0.0145 Å at 5500 Å, 1 m/s corresponds to 1.83e-5 Å and about 1/790 pixel. Environmental and aperture limits described as instrument-dependent. |
| 12–14 | Transit probability fixed at 1–5%; small planets only detectable from space | Gives geometric expression and contrasting Earth/hot Jupiter examples; acknowledges small-star ground observations. Period accuracy depends on baseline and cycle assignment. |
| 15 | Validation/confirmation thresholds treated as universal | Clarifies catalogue-dependent terminology and statistical assumptions. |
| 16 | TTVs require resonance and >1 minute amplitude | Distinguishes near-commensurability from dynamical resonance; detectability depends on precision, and non-resonant TTVs exist. Standard name is transit timing variations. |
| 17 | Two HZ planets in TRAPPIST-1 | Notes common classification of e, f, g as temperate candidates, dependent on HZ limits. Distinguishes initial ground discoveries from establishment of seven planets. |
| 18 | HD 8799 | Corrected to HR 8799. HWO date not treated as guaranteed; concept art not finalized design. |
| 19–20 | Thermal and reflected light always separable; atmosphere absorbs only at specific wavelengths | Clarifies model dependence, continuum opacity, brightness temperature and wavelength-dependent effective radius. |
| 21 | Faculae produce nearly random RVs because ubiquitous; duplicated text | Corrected to rotation/evolution-dependent activity and convective blueshift suppression. |
| 22 | K2 until 2019 | Science observations ended in 2018. |
| 23 | TESS periods <27 d as an absolute limit | Distinguishes sector duration from achievable period range. |
| 24 | Ariel launch in 2032 as fixed | Retains science objective, omits unverified schedule. |
| 25 | JWST near and far IR; NASA/ESA | Corrected to near and mid IR, includes CSA. |
| 26 | HARPS ranking and precision claims without epoch or metric | Describes historical role and ESPRESSO development rather than unsupported absolute rankings. |

## Implementation and limitations

- English prose and MyST syntax follow the public repository chapters 9 and 10; local WSL checkout was not accessible. The public index currently ends at chapter 10. No remote commits were made.
- 61 embedded picture objects were extracted as PNG using Pillow; animated images use their first frame. The chapter references a subset; unused graphics (including duplicates and decorative elements) remain in the image directory. Figures are original embedded assets, not newly generated illustrations. Native PowerPoint overlays, cropping, and any video-only content are not reproduced. Figure credits and exact scientific identifications require a final author review.
- `FONTI.md` was inspected, but the four local textbook PDFs listed there were unavailable. No textbook pages have been invented. Bibliographic links are provided as reference leads; external references and mission schedules have not been independently checked in this session.
- The requested `notes_FAandA` environment is inaccessible. Static checks do not constitute a Sphinx build. Run the supplied installation script locally, then run a full build and inspect the rendered chapter.
