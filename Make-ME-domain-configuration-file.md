To create a new configuration a domain configuration file must be created that defines the grid. This only needs to be done once for a new configuration. This includes bathymetry, depth and horizontal grid discretisation.

Edit make_paths.sh as necessary
* . ./make_paths.sh
* . ./make_directories.sh

* . ./make_tools.sh

## Gather files 

### Coordinates

Start with an AMM15 coordinates file. This stores the horizontal grid information. This is copied to 'DOWNLOADS' for processing. E.g.

For example on ARCHER2:
```
scp /projectsa/NEMO/nibrun/ARCHER_DATA/INPUTS/AMM15/coordinates.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/CO9_AMM15/DOWNLOADS/coordinates_AMM15.nc
#scp /projectsa/NEMO/nibrun/ARCHER_DATA/INPUTS/AMM15/coordinates.nc archer2:/work/n01/n01/$USER/CO9_AMM15/DOWNLOADS/coordinates_AMM15.nc
```

### bathymetry
This is copied to 'DOWNLOADS' for processing. E.g.
```
scp /projectsa/NEMO/nibrun/ARCHER_DATA/INPUTS/AMM15/amm15_bathy.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/CO9_AMM15/DOWNLOADS/.
#scp /projectsa/NEMO/nibrun/ARCHER_DATA/INPUTS/AMM15/amm15_bathy.nc archer2:/work/n01/n01/$USER/CO9_AMM15/DOWNLOADS/.
```


### Make the domain configuration file

Generate the domain_cfg.nc file using the `coordinates.nc`, `bathy_meter.nc`. This is done in the tools directory using ``make_domain_cfg_AMM15.sh`` script in the SCRIPTS directory. The tools used are the DOMAINcfg and REBUILD_NEMO tools. The DOMAINcfg tool is submitted as a slurm job.

If making changes to the configuration, these are controlled by the namelist_cfg file. Ensure this has the appropriate parameters and number of lat,lon,depth levels etc set.

For example the lateral size of the domain can be extracted from `bathy_meter.nc` using `ncdump -h bathy_meter.nc`, then namelist can be edited accordingly e.g.:

```
vi namelist_cfg
   ...
   jpidta      =     1458   !  1st lateral dimension ( >= jpi )
   jpjdta      =     1345   !  2nd    "         "    ( >= jpj )
   jpkdta      =       51   !  number of levels      ( >= jpk )
   ...
```

When ready, run:
```
cd scripts
. ./make_domain_cfg_AMM15.sh
```
creating ``$DOMAIN/domain_cfg_AMM15.nc``

This script has a number of steps:
* sets some paths 
* obtains the NEMO and tools code (uses MO branch with Diego's ME tool)
* Compiles the tools on ARCHER2 
* submits a job to create the domain_cfg.nc on ARCHER2 (users might need to change the billing account)