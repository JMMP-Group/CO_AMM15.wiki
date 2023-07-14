# NEMO 4.2.0 upgrade
This page describes the process of upgrading from NEMO 4.0.4_CO9_tides to NEMO 4.2.0. The focus is on upgrading P2.0 and additional changes could be required for other revisions. For now this outlines changes required to have a running case. However, it omits many changes to the NEMO code that are potentially important. NEMO code changes will be reviewed and incorporated at a later date.

## Compiling
### ARCHER2 - recomended
* Compiler: Cray
* XIOS: version 2.5

Compiling fails with Cray + XIOS3. Compliing is successful when using a Gnu compiler with XIOS2, but there are some issues that arrise with reading the runoff file. THe read issues are ARCHER2 specific and there is a potential resolution in the upcoming memory leak patching of ARCHER2.

## Namelist changes

### Renaming
* nn_euler > ln_lst_euler
* rn_rdt > rn Dt
* nn_baro > nn_e
* clname(x) > sn_tide_cnames(x)
* rdttideramp > rn_tide_ramp_dt
* dn_love_number > rn_tide_gamma (added by DB to sbctide.F90, now in main code in tide_mod.F90)

### Removed
Was default, but not a 4.2.0 change
* ln_COARE_3p0
* ln_Cd_L12

Was default 
* ln_COARE_3p5
* ln_bdytime_conj
* ln_ctl
* nn_print
* rn_vfac
* ls_rst_eos

Not default
* ls_rstdate


# 4.0.4 - 4.0.4_CO9_tides - 4.2.0
There are number of discrepancies between the CO9_tides branch and the central code. These need mapping and important differences added to the 4.2.0 MY_SRC.
