

# CO9-AMM15 Overview

Coastal-Ocean version 9 Atlantic Margins Model.

## Background

CO9-AMM15 is is an upgrade from CO7-AMM15 detailed in "AMM15: a new high-resolution NEMO configuration for operational simulation of theEuropean north-west shelf, Graham et al.(2018)"(https://gmd.copernicus.org/articles/11/681/2018/)
AMM15 is a 1.5 km resolution regional impementation of NEMO for the North West European Shelf.

CO7-AMM15 ran a simulation covering 1990-2014, with ERAI surface forcing, TPXO tides, EMODNET bathymetry in version 3.6 of NEMO.

We start with the above experiment as our reference.

We then created a version of CO7 usign NEMO V40..4 that was a close to VN3.6 in terms of NEMO options as possible.

This we label as P0.0.

There after we add various updates to the configuration in a set of ensmeble experiments that can show the impact
of each change.

Below lists the changes we made.

## Changes Because of NEMO version Change

## Changes with respect to New Physics Choices

## Bathymetry Updates

## Forcing Fields 

## Restart Files

## Sample outputs and where to find the full dataset

## Ensemble Members

Each change brought into CO9-AMM15 was tested in a stand alone experiment to look directly at the impact of that change in isolation.

Key Experiments are listed here: https://github.com/JMMP-Group/CO_AMM15/wiki/Key_CO9_Experiments

The ensemble is split two broad parts P0.x:
* NEMO Version Change (3.6->4.04)
* Tide Forcing Change( TPXO -> FES) 
* open bdy changes for Baltic (SSH anomaly )
* Open bdy changes for Atlantic (3DUV+ interp on the fly)
* Change of EOS (1980->2010)
* Change of GLS options ( note these changes appear to be best with ERA5 not ERAI)
* Change of SBC forcing (ERA5->ERAI)

and a second part that looks at:
* Change of Bathymetry ( replace EMODNET with blend of updated GEBCO and EMODNET and remove 10m min depth)
* Addition of Wetting and drying functionality
* Change of Vertical Coordinate ( Trial of ME Coordinate, aim to  reduce HPGE, saw toothing)







