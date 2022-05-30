There are some input files for this configuration in the shared directory on ARCHER2: `/work/n01/n01/shared/CO_AMM15/INPUTS`. 

These probably need moving to JASMIN as well at some point...

** NOTE: Currently some files are on MONSOON, pending transfer to ARCHER2.

## Domain Info

### Domain_cfg

The most up to date domain file for this configuration is:

`/work/n01/n01/shared/CO_AMM15/INPUTS/domains/`

The CO7 config file is:

`/work/n01/n01/shared/CO_AMM15/INPUTS/domains/CO7_EXACT_CFG_FILE.nc`

### Coordinates

Coordinate netCDF files can be found at `/work/n01/n01/shared/CO_AMM15/INPUTS/coordinates/` on ARCHER2. The files are `amm15.coordinates.nc` for grid coordinates, `coordinates.bdy.nc` for atlantic rim boundary and `coordinates.bdy_baltic.nc` for the baltic boundary.

### Bathymetry

The most up to date bathymetry file for this configuration is:

`/work/n01/n01/shared/CO_AMM15/INPUTS/bathy/ADD_NICO_BALTIC_BDY_RIM_SMOOTH_BDY_COPY_CUTAMM15_CORRECTED_EXPANDED_MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_amm15.bathydepth.co7.cs3x.cs20.nc'` 

You can use this to generate your own domain_cfg file (see `make domain cfg file` page). This file contains data derived from a combination of EMODNET and GEBCO as well as a smoothed baltic region. The baltic region was modified using approaches developed by Nico Bruneau, which is documented here:

## Atmospheric Forcing

### ERAI

(MONSOON)

Data:
`/projects/ocean/nemo/AMM15/CO7_INPUT_DATA/SBC/ERAI_CUTOUT_NOINTERP/`

LSM:
`/projects/ocean/nemo/AMM7/CO6_INPUT_DATA/Nemo_Inputs/CUT_ERAI_LSM.nc`

Weights:
Bicubic: `/projects/ocean/nemo/AMM15/CO7_INPUT_DATA/Nemo_Inputs/weights_erai_amm15_bicubic.nc`
Bilinear: `/projects/ocean/nemo/AMM15/CO7_INPUT_DATA/Nemo_Inputs/weights_erai_amm15_bilin.nc`

### ERA5

(ARCHER2)

Data:
`/work/n01/n01/shared/CO_AMM15/INPUTS/forcing/era5/`

LSM:
`/work/n01/n01/shared/CO_AMM15/INPUTS/forcing/era5/ERA5_LSM.nc`

Weights:
`/work/n01/n01/shared/CO_AMM15/INPUTS/forcing/era5/weights_era5_bicubic.nc`
`/work/n01/n01/shared/CO_AMM15/INPUTS/forcing/era5/weights_era5_bilin.nc`

## Boundary Inputs

### T and S

You can find some boundary inputs for both boundaries in:

`/work/n01/n01/shared/CO_AMM15/INPUTS/bdy/baltic`

and

`/work/n01/n01/shared/CO_AMM15/INPUTS/bdy/atlantic`

### Tides

(MONSOON)

FES: `/projects/jmmp/fred/FESAMM15_TIDES`

(ARCHER2)

FES: `/work/n01/n01/shared/CO_AMM15/OTHER_INPUTS/tides/FESAMM15_TIDES/`

TPXO: `/work/n01/n01/shared/CO_AMM15/OTHER_INPUTS/tides/tpxo/`

## Restart Files

A useable restart file:

(MONSOON)

`/projects/jmmp/fred/RESTART_FROM_U-BP634_BASED_TEST_NEMO4.0.2_CO7_MATCH_SAFEBUILD_TIDE_V1_GLS_EN_BUG_FIX_HALF_MASK/20040101/co8_20040101_restart.nc`

(ARCHER2)

`/work/n01/n01/shared/CO_AMM15/OTHER_INPUTS/RESTART/co8_20040101_restart.nc`