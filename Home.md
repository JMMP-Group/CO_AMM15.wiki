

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

## P0.0 
The aim of CO9 P0.0 is replication of CO7 as close as possible in NEMO 4.0.4. The base revision of NEMO
4.0.4 is chosen to align with the global ocean configuration base revision of NEMO. The code base for CO9
P0.0 with some bug fixes is contained in the package:
* https://forge.ipsl.jussieu.fr/nemo/browser/NEMO/branches/UKMO/NEMO_4.0.4_CO9_package
The configuration is defined by the settings in the simplified physics only suite:
* https://code.metoffice.gov.uk/svn/roses-u/c/b/6/7/6/
We aim to replicate the simulations conducted in the CO7 GMD paper of Graham et al. [2018](https://gmd.copernicus.org/articles/11/681/2018/) and as
such use the same surface and lateral boundary conditions. For the surface boundary condition we use ERA-
Interim [Dee et al., 2011](https://doi.org/10.1002/qj.828) and for the Atlantic lateral boundary conditions we use GloSea5 [MacLachlan
et al., 2015](https://doi.org/10.1002/qj.2396)

. For the Baltic we use the GETM model data as in CO7 [Grawe et al., 2015](https://www.sciencedirect.com/science/article/pii/S1463500315000979). The open
boundaries are prescribed as in CO7 using the FRS scheme for 3D temperature and salinity and the Flather
radiation condition for SSH and barotropic U and V. The tidal forcing is also from the same TPXO derived
constituents as used in CO7. The river dataset is also identical to that used in CO7.
The 3D computational domain in NEMO4 is pre-computed in a domain cfg.nc file that is read in at the
start of a model run. This is unlike previous versions of NEMO that read in a bathymetry and then compute
the resulting 3D domain based on the NEMO namelist options. The process of creating the domain cfg file
is based on the 3.6 code that did the same processing, and we choose the same bathymetry as used in CO7
and the same vertical grid and enveloping as in in CO7 for the creation of the domain file used in CO9 P0.0.
Future versions of AMM15 will look to use updated vertical coordinates currently being tested in AMM7.
The bathymetry will also need to be updated to allow for wetting and drying but these are not considered
in P0.0

### Differences other than name changes in namelist options from CO7 to CO9
in P0.0
#### Bulk Forcing
The closest bulk formulation available in NEMO4 to what was used in CO7, ln blk core is the NCAR
formulation. It would appear that the NEMO 4 ECMWF bulk formulation should be the most appropriate
for use with ECMWF derived fluxes. However, changing to that bulk formulation has a large impact, and
the vertical mixing scheme needs to be modified to accommodate that change. That is the subject of further
configurations derived from P0.0. The corresponding namelist
option used for bulk formula is:

```fortran
ln_NCAR = .true. ! "NCAR" algorithm (Large and Yeager 2008)
```

#### Lateral Diffusion on Tracers
We retain the constant tracer diffusion option as in Co7. This is specified by the NEMO 4 option

```fortran
nn_aht_ihj_t=0
```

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







