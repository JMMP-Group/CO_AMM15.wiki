# CO9-AMM15 Overview

## Background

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







