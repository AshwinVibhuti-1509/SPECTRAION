# SPECTRAION | Virtual Lab

![Conceptual sample mixing and optical and electrical calibration pathways](docs/editorial/banner.svg)

[Open the virtual lab](https://ashwinvibhuti-1509.github.io/SPECTRAION/) · [Scientific scope](#scientific-scope)

*Conceptual illustration; no experimental readings are represented.*

**Detection of Beverage Dilution Using Optical Absorbance and Ionic Conductivity**

An offline, interactive analytical chemistry demonstration developed for a first-year engineering PBL. Prepare a 40 mL beverage sample, observe simulated responses, and record measurements to construct optical and electrical calibration curves point by point.

![SPECTRAION Virtual Lab](assets/preview.png)

## Features

- Interactive beverage and distilled-water mixing
- Separate simulation and manual instrument-reading sessions
- Live absorbance and conductivity plots, linear regression and R²
- Six-point experimental reference overlay
- Undo, reset and CSV export
- Responsive interface; no dependencies, backend or API keys

## Run locally

Open `index.html` in a modern browser. No build step or installation is necessary. Export CSV before closing or reloading the page; sessions are not persisted.

## Deploy with GitHub Pages

Upload the contents of this repository to the root of a GitHub repository. In **Settings > Pages**, select **Deploy from a branch**, `main`, and `/(root)`, then save. The site is static; `.nojekyll` disables Jekyll processing.

## Scientific scope

The simulator interpolates the six recorded 40 mL calibration standards for Gatorade Blue Bolt Zero Sugar. These are estimated responses, not live sensor readings. The original conductivity unit and colorimetric calibration wavelength are unconfirmed. The wavelength scan anomaly is documented in the app and is not used to simulate wavelength-dependent readings. R² describes calibration fit, not prediction accuracy. No food-safety or adulteration certification is implied.

## Attribution and publication

The laboratory experiment was a collaborative academic PBL; the website was an optional independent extension developed by Ashwin Vibhuti, the sole student software developer, with AI-assisted tools. Reference measurements were collected by the SPECTRAION team. The maintainer reports that the team has consented to portfolio sharing. Product names identify the experimental sample only and do not imply affiliation or endorsement; third-party rights remain applicable. Student identifiers, institutional templates and the poster are deliberately excluded from this package. No open-source license has been selected.
#
