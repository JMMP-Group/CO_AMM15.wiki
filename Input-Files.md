There are some input files for this configuration in the shared directory on ARCHER2: `/work/n01/n01/shared/CO_AMM15/INPUTS`. 

** NOTE: Currently some files are on MONSOON, pending transfer to ARCHER2.

## Domain Info

### Domain_cfg

The most up to date domain file for this configuration is:

`/work/n01/n01/shared/CO_AMM15/INPUTS/domains/`

### Coordinates

Coordinate netCDF files can be found at `/work/n01/n01/shared/CO_AMM15/INPUTS/coordinates/` on ARCHER2. The files are `amm15.coordinates.nc` for grid coordinates, `coordinates.bdy.nc` for atlantic rim boundary and `coordinates.bdy_baltic.nc` for the baltic boundary.

### Bathymetry

The most up to date bathymetry file for this configuration is:

`/work/n01/n01/shared/CO_AMM15/INPUTS/bathy/ADD_NICO_BALTIC_BDY_RIM_SMOOTH_BDY_COPY_CUTAMM15_CORRECTED_EXPANDED_MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_amm15.bathydepth.co7.cs3x.cs20.nc'` 

You can use this to generate your own domain_cfg file (see `make domain cfg file` page). This file contains data derived from a combination of EMODNET and GEBCO as well as a smoothed baltic region. The baltic region was modified using approaches developed by Nico Bruneau, which is documented here:

## Atmospheric Forcing

### Weights

### ERAI

### ERA5

## Boundary Inputs

### T and S

### Tides