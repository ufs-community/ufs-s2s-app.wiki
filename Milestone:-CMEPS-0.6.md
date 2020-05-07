## Overview

In this milestone, the Community Mediator for Earth Prediction Systems ([CMEPS](https://github.com/ESCOMP/CMEPS)) is used to couple the model components in NOAA's [Unified Forecast System (UFS)](https://www.weather.gov/sti/stimodeling_nggps_implementation) Subseasonal-to-Seasonal (S2S) application. The model components included are the UFS Atmosphere, the Modular Ocean Model ([MOM6](https://www.gfdl.noaa.gov/mom-ocean-model/)) and the Los Alamos sea ice model ([CICE5](https://buildmedia.readthedocs.org/media/pdf/cesmcice/latest/cesmcice.pdf)). 

## Updates Since CMEPS 0.5

A description of the previous milestone ([CMEPS 0.5](https://github.com/ESCOMP/UFSCOMP/wiki/Milestone:-CMEPS-0.5)) is available on the [UFSCOMP wiki](https://github.com/ESCOMP/UFSCOMP/wiki/Milestone:-CMEPS-0.5).  That site is not deprecated since it was set up for prototyping purposes before the UFS S2S was brought to GitHub.

This section lists the improvements since the previous milestone:

- FV3: 
   - fractional branch was merged into develop branch
   - no longer use mediator calculated fluxes - NEMS Mediator was giving mixed ocean/ice flux - this has been removed completely
   - 

- CMEPS:
   - application-specific fields exchange specification (esmFldsExchange_nems.F90) and YAML NUOPC field dictionary - this permits independent expression of coupling exchanges and mapping for each application using CMEPS - removed a lot of extra "if" logic when it was combined - easier to read and document



## Limitations/Known Bugs

- CMEPS is fully conservative, although this configuration has not been tested yet within S2S.


## Supported Platforms

## Download, Build, and Run

## Validation