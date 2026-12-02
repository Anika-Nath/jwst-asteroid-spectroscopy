# Serendipitous Asteroid Spectroscopy with JWST

MIT Department of Earth, Atmospheric and Planetary Sciences | Master's Research, 2025–2026

Research Advisors: Julien de Wit and Artem Burdanov

## Scientific Background

Many asteroids preserve material from the early Solar System. Since temperatures decreased with distance from the young Sun, different minerals and ices were stable in different regions. The composition of these bodies was further modified by processes such as heating, interactions with water, and collisions. Therefore, studying their surface compositions can help us understand the formation and evolution of the Solar System.

Asteroids sometimes pass through regions of the sky that the James Webb Space Telescope (JWST) is already observing. JWST can also capture light from these asteroids, providing an opportunity to study them without dedicated telescope time. Reflectance spectra reveal how much light an asteroid reflects at different wavelengths, providing information about its surface composition.

The goals of this project were to investigate whether archival JWST observations could be systematically searched for moving objects without prior knowledge of their locations and develop methods for extracting their spectra.

## My Contributions

I began by identifying known asteroids in archival JWST observations and developing Python code to isolate their spectral signals from surrounding stars and galaxies. I extracted their spectra, converted them to reflectance, and compared them with reference spectra of different asteroid classes.

To extend this approach to a larger number of asteroids, I worked on automating and validating the extraction procedure. I investigated sources of error in the recovered spectra and designed tests to evaluate alternative methods.

Then I developed a systematic search of archival observations that identifies moving spectral traces without prior knowledge of asteroid positions. I evaluated candidate detections using their motion, consistency across images, and visual inspection.

## Key Findings

During my master's thesis, I recovered preliminary reflectance spectra for four moving objects. However, uncertainties in spectral calibration and limited wavelength coverage prevented reliable conclusions about their surface compositions.

The subsequent systematic search of 368 JWST exposures, totaling 232.54 hours of observations, identified 12 distinct moving objects. Seven matched known asteroids, while five had no catalog matches. We extracted preliminary spectra for all 12 objects. Based on the observed detection rate, extending the search to 1,000 hours of comparable JWST observations per year could yield approximately 500 asteroid recoveries over a decade, without requiring dedicated telescope time.

Publication: [Nath, Burdanov, & de Wit (2026), Serendipitous Asteroid Spectroscopy in Archival JWST/NIRISS Slitless Observations](https://doi.org/10.3847/2515-5172/aec55f)

Master's Thesis: [Serendipitous Spectral Characterizations of Asteroids with JWST](https://anikanath.com/wp-content/uploads/2026/09/Serendipitous_Spectral_Characterizations_of_Asteroids_with_JWST_Thesis.pdf) (MIT, 2026)

## Data Availability

The original JWST observations are publicly available through the Mikulski Archive for Space Telescopes (MAST).

This repository contains selected code, figures, and intermediate data products illustrating the methods developed throughout this project, rather than the complete processing pipeline.

See the [notebook](jwst_asteroid_spectroscopy.ipynb) for a detailed walkthrough of my research.

Observational Dataset: [MAST Data Collection](https://doi.org/10.17909/ahee-mc70)
