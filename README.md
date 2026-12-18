# Optical bench: lenses, paraxial conditions and laser diffraction

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/banc-optique/

![Image construction with the three principal rays, exact white-light ray tracing, Young's fringes with a red and a green laser](images/apercu.jpg)


## Background
In a **CPGE TSI** optics lab we worked on an optical bench: a lamp and an object, converging and diverging lenses we moved around, a screen, then a laser and slits for diffraction, always "in the small-angle approximation". I no longer have the photos or the measurements, so I **rebuilt the bench from scratch in 2026** and went further than the lab. This repository contains neither the lab handout, nor the course, nor the report.

## What the demo does (6 tabs)
1. **Optical bench**
   - Drag the source, up to 3 lenses and the screen with the mouse.
   - Construction with the 3 principal rays and the focal planes, or the real beam limited by the mounts.
   - Computed with transfer matrices and the Descartes relation.
   - Real blur and illuminance on the screen: illuminance varies as 1/m².
   - Eye mode (reduced eye accommodating from 25 cm to infinity): magnifier, Keplerian telescope, and the example of Mars seen through a 100 / 25 mm telescope, then held the wrong way round.
   - Gaussian laser: focusing and beam expander.
   - Focal-length measurement by Descartes (regression) and Bessel (Monte Carlo simulation of the depth of focus and of the mm reading).
2. **Diagrams to know**: the 26 constructions of the syllabus.
   - Converging and diverging lens for every object position.
   - Arbitrary incident and emerging rays.
   - Plane mirror, Snell's law and total internal reflection.
   - Prism, fibre, magnifier, telescope, normal, short-sighted and long-sighted eye, camera.
   - Each diagram is computed, then built step by step. There is a revision mode, a quiz on the nature of the image and a printable sheet.
3. **Paraxial conditions**: exact ray tracing (vector Snell law) through thick lenses.
   - N-BK7, F2, N-SF11 and silica glasses, indices from the Sellmeier formula.
   - Spherical aberration in h²: a plano-convex lens turned the wrong way has about 4 times more.
   - Best focus plane, compared with the Airy disc.
   - Chromatic aberration, and an achromatic doublet corrected with a thick trace.
   - sin θ ≈ θ table.
4. **Refraction, prism, fibre**
   - Plane interface: Fresnel coefficients Rs and Rp, critical angle, Brewster's angle.
   - Prism: D(i) curve, minimum deviation, index measurement, white light.
   - Step-index fibre: numerical aperture, acceptance cone, losses outside the cone. Modal dispersion limits the data rate, compared with a graded-index fibre.
5. **Laser, interference, diffraction**
   - Sources: 6 lasers (405 to 650 nm), a free wavelength, two superimposed lasers or a white lamp.
   - Slit, hair (Babinet's principle), hole (Bessel function J1), Young's slits and holes with I₂/I₁ and contrast Γ, grating.
   - Exact angles compared with small angles. Fresnel (Fresnel integrals) when the screen is close.
   - Measuring the diameter of a hair, with its uncertainty.
6. **Checks**: about twenty checks recomputed live in the browser.

## Files
| File | Contents |
|---|---|
| `demo/optique.js` | engine: glasses, matrices, exact tracing, refraction, diffraction |
| `demo/schemas.js` | the 26 diagrams, computed then split into steps (SVG) |
| `demo/index.html` | demo interface |
| `demo/tests/test.js` | 2,602 checks: `node demo/tests/test.js` |

Examples of checks:
- Descartes relation against transfer matrices, on 400 randomly drawn systems;
- thick lens formula;
- Snell's law, parallel-sided plate;
- aberration in h², doublet whose F and C foci coincide;
- tabulated values of the Fresnel integrals and zeros of J1;
- transition from Fresnel to Fraunhofer, shadow edge at 1/4;
- measured contrast equal to 2√r/(1 + r);
- prism minimum deviation, fibre numerical aperture;
- in every diagram, the 3 rays go through B′.

## Limits
- Bench: paraxial thin lenses.
- Exact tracing: meridional plane only, spherical surfaces.
- Ideal Gaussian laser (M² = 1).
- Fraunhofer diffraction with coherent illumination, and Fresnel only for the slit.
- Fibre: ray model, no chromatic dispersion (orders of magnitude).
- Eye: reduced eye model.

Not optical design software.

Data sources: Sellmeier coefficients from the Schott catalogue (N-BK7, F2, N-SF11) and Malitson (1965) for fused silica.

---

[← Back to the portfolio](https://valentin-auger-laboratoire.github.io/portfolio/)
