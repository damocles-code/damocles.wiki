# About

Damocles is a 3D Monte Carlo line transfer code designed to model the effects of dust on line emission an expanding atmosphere. It is a grid-based code with a wide variety of variable parameters. It is suitable for modelling the presence of dust in supernovae or supernovae remnants, stellar winds, planetary nebulae and AGN. 

## Features

* Arbitrary emissivity and dust density distributions
* Built-in default distributions based on spherical shells and power-laws
* Power-law velocity distribution
* Any number of dust species with corresponding unique grain radius distributions
* Electron scattering

## Functionality

Damocles uses Mie theory to calculate the scattering and absorption opacities of the dust composition from optical constants (n and k values)  that must be provided. Packets are emitted according either an arbitrary distribution or a specified power-law and are advanced through a cartesian grid of dust. The paths of individual packets are determined stochastically using Monte Carlo. They advance through the grid experiencing repeated scattering events until they either escape or are absorbed.

## Limitations

Since a single line or doublet is modelled, Damocles does not solve the full radiative transfer equation (i.e. it does not iterate in order to determine gas/dust temperatures) since any re-emission by the dust would be outside the wavelength range of interest.



