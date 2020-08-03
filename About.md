# About

Damocles is a 3D Monte Carlo line transfer code designed to model the effects of dust on line emission in an expanding atmosphere. It is a grid-based code with a wide variety of variable parameters. It is suitable for modelling the presence of dust in supernovae or supernova remnants, stellar winds, planetary nebulae and AGN. 

## Features

* Arbitrary emissivity and dust density distributions
* Built-in default distributions based on spherical shells and power-laws
* Power-law velocity distribution
* Any number of dust species with corresponding grain radius distributions
* Henyey-Greenstein dust scattering approximation
* Electron scattering

## Functionality

Damocles uses Mie theory to calculate the scattering and absorption opacities of the dust composition from optical constants (_n_ and _k_ values) that must be provided. Packets are emitted according to either an arbitrary distribution or a specified power-law and are advanced through a cartesian grid of dust. The paths of individual packets are determined stochastically using Monte Carlo. They advance through the grid experiencing repeated scattering events until they either escape or are absorbed. Absorbed packets are not re-emitted but a replacement packet will be emitted (with initial position and velocity sampled from the specified emissivity distribution) in order to achieve the desired resolution.

## Limitations

Since a single line or doublet is modelled, Damocles does not solve the full radiative transfer equation (i.e. it does not iterate in order to determine gas/dust temperatures) since any re-emission by the dust would be outside the wavelength range of interest.



