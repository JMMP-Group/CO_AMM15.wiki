# Keeping Track of AMM15 CO9 P0.x Experiments

# Table of Contents
1. [Overview of the trial CO9 AMM15 NEMO 4 run](#Overview)
1. [Reference 3.6 Long Run AMM15](#REF)
   1. [Forcing Data](#REF_FORCE)
      1. [Open Boundaries](#REF_BDY)
      1. [Surface Boundaries](#REF_SBC)
      1. [Tides](#REF_TIDE)
   1. [Data Archive](#REF_ARCHIVE)
1. [Initial 402 run covering 1990-onward](#402_RUN)
1. [404 runs 2004-2014 Runs ](#404_RUNS)
   1. [P0.0 CO9 AMM15 NEMO 404 (u-cb676) (_done_) ](#P0.0)
   1. [With FES Tides (u-cb907) ](#P0.1)
      1. [P0.1a CO9 AMM15 NEMO 404 With FES Tides (u-cb907) (_done_) *This had issues with Love Number and Equilibrium tide* ](#P0.1a)
      1. [P0.1b CO9 AMM15 NEMO 404 With FES Tides (u-ce198)  *Corrected version* ](#P0.1b)
   1. [P0.2 CO9 AMM15 NEMO 404 Baltic SSH ON (u-cc161) ](#P0.2)
   1. [P0.3 CO9 AMM15 NEMO 404 Baltic SSH **OFF** (u-cc447) (_done_) ](#P0.3)
   1. [P0.4 CO9 AMM15 NEMO 404 Change EOS to **2010** (u-cc321) (short run just as sanity check)](#P0.4)
   1. [P0.5 CO9 AMM15 NEMO 404 Add Nicos Baltic Bdy](#P0.5)
      1. [P0.5.a Atlantic 3D UV zerograd,Tra FRS (u-cc606),  **this is unstable**](#P0.5.a)
      1. [P0.5.b Atlantic 3D UV specified,Tra specified,LN_FULL_TRUE (u-cd097)](#P0.5.b)
      1. [P0.5.c Atlantic 3D UV specified,Tra *FRS* ,LN_FULL_TRUE (u-cd223)](#P0.5.c)
   1. [P0.6 CO9 AMM15 NEMO 404 update GLS options (u-cc776) (_done_) ](#P0.6)
   1. [P0.7 CO9 AMM15 NEMO 404 ERA5 (u-cc945) (**_done_**) ](#P0.7)
      1. [P0.7b CO9 AMM15 NEMO 404 ERA5 **NCAR** (u-cc708)  ](#P0.7b)
   1. [P0.8 CO9 AMM15 NEMO 404 ERA5+update GLS options (u-cd400) (**_done_**) ](#P0.8)
   1. [All combined](#P0.9)
      1. [**Unstable** P0.9a CO9 AMM15 NEMO 404 ERA5+update GLS options +  Atlantic 3D UV specified,Tra specified,LN_FULL_TRUE +FES2014 (u-cd513) ](#P0.9a)
      1. [P0.9b CO9 AMM15 NEMO 404 ERA5+update GLS options +  Atlantic 3D UV specified,Tra specified,LN_FULL_TRUE +TPXO (u-cd611)(**_done**) ](#P0.9b)
1. [NATL12 BDYS Operrestart 2016,2017](#NATL)
   1. [NATL ATLANTIC BDY, ERA5 SBC, OLD GLS P0.0_OP_FORCE( u-cd014, done)](#P0.0_OP_FORCE)
   1. [NATL ATLANTIC BDY, ERA5 SBC, **NEW** GLS P0.0_OP_FORCE_GLS( u-cd101, done)](#P0.0_OP_FORCE_GLS)
   1. [NATL ATLANTIC BDY, **ERAI** SBC, OLD GLS P0.0_OP_FORCE_ERAI (u-cd044, done)](#P0.0_OP_FORCE_ERAI)
   1. [GLOSEA TS BDY, Barotropic NATL ATLANTIC BDY, ERA5 SBC, OLD GLS P0.0_OP_FORCE_GLOSEA_TSBDY( u-cd224, done)](#P0.0_OP_FORCE_GLOSEA_TSBDY)
   1. [NATL ATLANTIC BDY, ERA5 SBC, OLD GLS P0.0_OP_FORCE NCAR BLK FORMULAE ( u-cd399, done)](#P0.0_OP_FORCE_ECMWF_BLK)
<a name="Overview"></a>
# Overview the trial CO9 AMM15 NEMO 4 runs 


We start from a base of replicating the NEMO3.6 AMM15 run documented in the GMD paper:

https://doi.org/10.5194/gmd-11-681-2018

"AMM15: a new high-resolution NEMO configuration for operational simulation of the European north-west shelf
Graham et al. 2018"

This long run was split into 3 sections covering 1985-1989(spin up), 1990-2003, 2004-2014 the split was representative of changing of GLOSEA runs
used for the open boundaries on the Atlantic.

<a name="REF"></a>
# Reference 3.6 Long Run AMM15

<a name="REF_FORCE"></a>
## Forcing data
we re-use in our base NEMO4 runs the  exact same input data as used in the NEMO 3.6 run.
Specifics follow

<a name="REF_BDY"></a>
### Open Boundaries
   * Atlantic: Barotropic U,V, SSH, TS Rims 15 from GLOSEA data sets SPJZA and SPJZD **Note** no baroclinic UV not even zerograd.
   * Baltic: IOW GETM derived data covers up until 2014

<a name="REF_SBC"></a>
### Surface Boundaries
   * ERAI projects data contains up to 2014, but have extended to 2017.

<a name="REF_TIDE"></a>
### Tides
    TPXO derived data with just 11 constituents: M2, S2, N2, K2, K1, O1, P1, Q1, M4, MS4, MN4

<a name="REF_ARCHIVE"></a>
## Data Archive
The relevant data is under devfc suites we are interested in start in 1990:

   * mi-an561_1990
      * 1989-12-30 - 2003-12-31
   * mi-ao113_2004
      * 2003-12-30 - 2014-12-31

<a name="402_RUN"></a>
# Initial 402 run covering 1990-onwards
    
We have an initial 402 run based on the suite, this was not run on monsoon and archived to devfc:
   * u-cb854 (archived under :/devfc/rosie_U-BP634_BASED_TEST_NEMO4.0.2_CO7_MATCH_SAFEBUILD_TIDE_V1_GLS_EN_BUG_FIX_HALF_MASK)
      * Started from restart of mi-an561_1990 in the 10th of January 1990  (restarts were dumped in that run on mod 10 days)
      * Has run with a rdt of 60 seconds up to 2008-04-19 at time of writing
      
From this 402 run we have derived 404 runs to represent our based 404 AMM15 p0 run starting from January-1st 2004.
<a name="404_RUNS"></a>
# 404 Runs

Note the following 404 suites are all run on monsoon and are archived under:
:/crum/x{suite_id}
<a name="P0.0"></a>
## P0.0 CO9 AMM15 NEMO 404 

This is as close to the reference 3.6 suite as possible at NEMO 404. It starts from the 402 run from January  1st 2004

NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/b/6/7/6/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cb676 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW, Note SSH is applied, should have same large bias in N. Trench as Ref 3.6 |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides | TPXO 11 Constit | 
| RDT | 90 (3.6 ref for 60) |
| EOS | 1980 |
| Completed | *Yes* |

(may extend this over 2015 gap year to start of operational data in 2016)
<a name="P0.1"></a>
##  CO9 AMM15 NEMO 404 With FES Tides
The first run below P0.1a had some problems.
The First was that the Love number was not specified in the namelist. In the older code it was hardwired as 0.7.
In the new code it needs to be read in from the namelist. If it is not set it is defaulted to 0.
The second problem concerns the equitide for K1. It appears that it has a negative value, which appears to 
degrade the phase considerably. If we revert it to the original positive value it performs much more as expected.
In P0.1b the experiment is repeated with these corrections.

<a name="P0.1a"></a>
### P0.1a CO9 AMM15 NEMO 404 With FES Tides
This suite picks up on Nico's code and has 34 tidal constituents.

: SA,SSA,MM,MF,MTM,MSF,MSQM,K1,O1,Q1,P1,S1,J1,M2,N2,S2,K2,L2,T2,R2,MU2,2N2,MKS2,LA2,EPS2,M3,M4,M6,M8,N4,S4,MN4,MS4

Note this code also allows for the specification of the boundary SSH
to be used  or not. The Operational suite also has this option and chooses not to apply SSH on the Baltic boundary.
In this suite we only test the Addition of tides not the switching no or off of the Baltic

This run crashed with checker-board pattern in velocities during 20070301
It was restarted with reduced time step of 80 s instead of 90 s and that month remains stable.
Will see how long it remains stable at this time step.


NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/b/9/0/7/trunk/app/nemo_cice/rose-app.conf

| Suite ID | u-cb907 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | **NERC/NEMO_4.0.4_CO9_package_tides@r14364** | 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW, Note SSH is applied, should have same large bias in N. Trench as Ref 3.6 |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides | **FES2014** 34 constituents  | 
| RDT | 90s Until 20070201, **80s from 20070301 onwards** |
| EOS | 1980 |
| Completed | *Done* | 

<a name="P0.1b"></a>
### P0.1b CO9 AMM15 NEMO 404 With FES Tides (u-ce198)
This is as in P0.1a but we have update the code now are revision number 14746.
This brings in the K1 equilibrium correction to the sign.

It also sets the Love number in the namelist. In particular, it is set as 0.69 as set out by Nico in his FES2014 trials.


NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/e/1/9/8/trunk/app/nemo_cice/rose-app.conf

| Suite ID | u-ce198 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | **NERC/NEMO_4.0.4_CO9_package_tides@r14746** | 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW, Note SSH is applied, should have same large bias in N. Trench as Ref 3.6 |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides | **FES2014** 34 constituents  | 
| RDT | 90 s |
| EOS | 1980 |
| Completed | *Not yet* | 
<a name="P0.2"></a>
## P0.2 CO9 AMM15 NEMO 404 Baltic SSH ON

This run uses the updated Tide code and the option to switch on/off SSH BDYS But
in this case the Baltic SSH bdy is still on . In effect it is only difference from P0
in testing the updated tidal code with TPXO forcing instead of FES

NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/c/1/6/1/trunk/app/nemo_cice/rose-app.conf

| Suite ID |u-cc161|
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | **NERC/NEMO_4.0.4_CO9_package_tides@r14364** | 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW,**SSH is applied**  |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides |TPXO 11 constit | 
| RDT | 90 s |
| EOS | 1980 |
| Completed | ran 2004/01-2010/04 | 

<a name="P0.3"></a>
## P0.3 CO9 AMM15 NEMO 404 Baltic SSH OFF

This run is the same as p0.2 except it turns the baltic SSH OFF.

NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/c/4/4/7/trunk/app/nemo_cice/rose-app.conf

| Suite ID |u-cc447|
|---|--|
| Period | 2004-01-01 -> 2010-04-01 (may fill out to 2014 if required) |
| NEMO CODE  | **NERC/NEMO_4.0.4_CO9_package_tides@r14364** | 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW,**SSH is not applied**  |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides |TPXO 11 constit | 
| RDT | 90 s |
| EOS | 1980 |
| Completed | *Done* | 


<a name="P0.4"></a>
## P0.4 CO9 AMM15 NEMO 404 Change EOS to 2010 (u-cc321)

This is exactly the same as P0.0 but we change the EOS used in the namelist.
This did **not** change the initial state used form pot temp to conservative temperature nor practical salinity to absolute.
Likewise it did not update the Boundary conditions

It only changes the namelist eos option to eos2010. It in effect is a functional test rather than an absolute test.


NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/c/3/2/1/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cc321 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW, Note SSH is applied, should have same large bias in N. Trench as Ref 3.6 |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides | TPXO 11 Constit | 
| RDT | 90 (3.6 ref for 60) |
| EOS | **2010** |
| Completed | *not yet* |



<a name="P0.5"></a>
## P0.5 CO9 AMM15 NEMO 404 Add Nicos Baltic Bdy

Set of experiments to test  Nico's Baltic boundaries, Note Atlantic boundary options are also changed hence the set.

<a name="P0.5.a"></a>
### P0.5.a Atlantic 3D UV zerograd,Tra FRS(u-cc606)

This run is similar to P0.0 but uses Nicos Baltic boundary condition.
Nico modified the bathymetry, and thus we need to generate a domain cfg file based on that bathymetry
as we do not have the config file.

We then interpolated the 402 2004-01-01 restart file to this domain.

The initial month is ran with rdt=80 to make sure it stays stable for the initial interpolation.

Nico uses 3D U and V on the Baltic boundary, In fact he also uses them on the Atlantic boundary.
But here we want to isolate just the effect of the Baltic, We do however use the zerograd option to reduce
w velocities as in the operational run.

Nico uses specified instead of FRS on the Atlantic but here we keep it as FRS as in the operational run

**This particular configuration of Atlantic boundaries was unstable as so we have a b run where we use conditions as set**
**in Nico's original experiment. **

NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/c/6/0/6/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cc606 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | Nicos 3D UV and SSH are applied, Temperature is Specified option not FRS |
| Bdy  | 2D Flather, 3D T FRS(atlantic) Specified Baltic , zerograd 3D UV atlantic, specified 3D baltic UV |
| bdy offset | 0 for atlantic, 0.05 for Baltic |
| Tides | TPXO 11 Constit | 
| RDT | 90 (80s for month 1) |
| EOS | **1980** |
| Completed | *not yet* |

<table bgcolor="#000000" cellPadding=0><tr><td><font color="#ffffff">
<font face="monospace">
<font color="#00ffff">[namelist:nambdy_ssh]</font><br>
ln_ssh_bdy=<font color="#00ff00">.true.,.true.&nbsp;</font><br>
rn_ssh_shift=<font color="#00ff00">0,0.05</font><br>
</font>
</font></td></tr></table>
<!-- vim: set foldmethod=manual : -->

<table bgcolor="#000000" cellPadding=0><tr><td><font color="#ffffff">
<font face="monospace">
<font color="#00ffff">[namelist:nambdy]</font><br>
ln_bdy=<font color="#00ff00">&nbsp;.true.</font><br>
cn_coords_file=<font color="#00ff00">'coordinates.bdy.nc','coordinates.skagbdy.nc'</font><br>
cn_dyn2d=<font color="#00ff00">'flather','flather'</font><br>
cn_dyn3d=<font color="#00ff00">&nbsp;&nbsp;'zerograd','specified'&nbsp;&nbsp;&nbsp;</font><br>
cn_tra=<font color="#00ff00">&nbsp;'frs','specified'&nbsp;&nbsp;</font><br>
ln_coords_file=<font color="#00ff00">.true.,.true.</font><br>
ln_mask_file=<font color="#00ff00">.false.</font><br>
nb_bdy=<font color="#00ff00">2</font><br>
nn_dyn2d_dta=<font color="#00ff00">3,1</font><br>
nn_dyn3d_dta=<font color="#00ff00">1,1</font><br>
nn_rimwidth=<font color="#00ff00">15,9</font><br>
nn_tra_dta=<font color="#00ff00">1,1</font><br>
</font>
</font></td></tr></table>
<!-- vim: set foldmethod=manual : -->


<a name="P0.5.b"></a>
## P0.5.b Atlantic 3D UV specified,Tra specified, LN_FULL_TRUE (u-cd097)

This run is  is as in P0.5.a but the Atlantic boundaries are changed.
The 3DUV boundaries are wit the specified option instead of zerograd, the 
tracer Atlantic boundaries are with specified instead of FRS.

This model run appears stable.


We then interpolated the 402 2004-01-01 restart file to this domain.


https://code.metoffice.gov.uk/svn/roses-u/c/d/0/9/7/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cd097 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | Nicos 3D UV and SSH are applied, Temperature is Specified option not FRS |
| Bdy  | 2D Flather, 3D T **specified**(Atlantic) Specified Baltic , **specified** 3D UV Atlantic LN_FULL TRUE, specified 3D Baltic UV |
| bdy offset | 0 for Atlantic, 0.05 for Baltic |
| Tides | TPXO 11 Constit | 
| RDT | 90 (80s for month 1) |
| EOS | **1980** |
| Completed | *not yet* |

<a name="P0.5.c"></a>
## P0.5.c Atlantic 3D UV specified,Tra **FRS**, LN_FULL_TRUE (u-cd223)

This run is  is as in P0.5.b but the Atlantic boundaries are changed.
The 3DUV boundaries are with the specified option, but the 
tracer Atlantic boundaries are with FRS instead of specified.

The specified boundaries make quite large changes.
We'd liek to isolate that change alone. Also would be nice to isolate changes due to 3D UV alone.



We then interpolated the 402 2004-01-01 restart file to this domain.


https://code.metoffice.gov.uk/svn/roses-u/c/d/2/2/3/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cd223 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | Nicos 3D UV and SSH are applied, Temperature is Specified option not FRS |
| Bdy  | 2D Flather, 3D T **FRS**(Atlantic) Specified Baltic , **specified** 3D UV Atlantic LN_FULL TRUE, specified 3D Baltic UV |
| bdy offset | 0 for Atlantic, 0.05 for Baltic |
| Tides | TPXO 11 Constit | 
| RDT | 90 (80s for month 1) |
| EOS | **1980** |
| Completed | *not yet* |

<a name="P0.6"></a>
## P0.6 CO9 AMM15 NEMO 404 update GLS options (u-cc776) (#P0.6)

This run is the same as P0.0 except that we use a set up updated options to GLS.

https://code.metoffice.gov.uk/svn/roses-u/c/c/7/7/6/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cc776 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides | TPXO 11 Constit | 
| RDT | 90 (3.6 ref for 60) |
| EOS | 1980 |
| Completed | *Yes* |

Change in GLS options are as below

| Option       | P0.0    | P0.6   | Information  on Option                 |
|--------------|---------|--------|----------------------------------------|
| nn_stab_func | 2       | 1      | Was CanutoA changed to KC94            |
| nn_z0_met_2  | 2       | 1      | Method of Surface Roughness Computation|
| rn_epsmin    | 1.0e-12 | 1.0e-9 | minimum value of eps [m2/s3]           |
| rn_hsro      | 0.02    | 0.003  | minimum surface roughness              |


Note there was also the option to change nn_bc_surf from 1 to 0  that is 
from Neumann to Dirichlet but it proves unstable at the given time step so 
had had to revert to Neumann.


<a name="P0.7"></a>
## P0.7 CO9 AMM15 NEMO 404 ERA5 SBC

This is the same as P0.0 but switches to using ERA5 sufrface fluxes.

Note the TYPE of core bulk forcing is also changed to ECMWF.

* ln_NCAR=.true. --> _**False**_  !"NCAR"      algorithm   (Large and Yeager 2008)
* ln_ECMWF= .false. --> _**True**_   ! "ECMWF"     algorithm   (IFS cycle 31)



NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/c/9/4/5/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cc945 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW, Note SSH is applied, should have same large bias in N. Trench as Ref 3.6 |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides | TPXO 11 Constit | 
| RDT | 90 (3.6 ref for 60) |
| EOS | 1980 |
| SBC | ERA5 |
| Completed | **YES** |

<a name="P0.7b"></a>
## P0.7b CO9 AMM15 NEMO 404 ERA5 **NCAR** SBC

Exactly as PO7 but with NCAR BLK FORCING as has been used to date with ERAI forcing.



* ln_NCAR=.true. --> _**True**_  !"NCAR"      algorithm   (Large and Yeager 2008)
* ln_ECMWF= .false. --> _**False**_   ! "ECMWF"     algorithm   (IFS cycle 31)



NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/d/7/0/8/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cd708 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW, Note SSH is applied, should have same large bias in N. Trench as Ref 3.6 |
| Bdy  | 2D Flather, 3D T FRS, **NO** 3D UV |
| Tides | TPXO 11 Constit | 
| RDT | 90 (3.6 ref for 60) |
| EOS | 1980 |
| SBC | ERA5 |
| Completed | Nope |


<a name="P0.8"></a>
## P0.8 CO9 AMM15 NEMO 404 ERA5 SBC + Updated GLS Options (u-cd400)

This is a combination of P0.6 and P0.7, that is to both change the GLS options and the SBC to ERA5.

It has been found in shorter runs that changing to ECMWF bulk formulae substantially changes stratification,
in the opposite direction to the changes from GLS. Nico used both these changes in hiss AMM15 trial runs
and it might be required to use both to have sensible stratification.

NEMO_RUN options in details under:

https://code.metoffice.gov.uk/svn/roses-u/c/d/4/0/0/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cd400 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | UKMO/NEMO_4.0.4_CO9_package@r14250   | 
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | IOW, Note SSH is applied, should have same large bias in N. Trench as Ref 3.6 |
| Bdy  | 2D Flather, 3D T Specified,  3D UV |
| Tides | TPXO | 
| RDT | 90 (3.6 ref for 60) |
| EOS | 1980 |
| SBC | *ERA5* |
| GLS | *Updated Options* |
| Completed | *Yes* |

<a name="P0.9"></a>
## Here we attempt to combine all the changes in one run. As i turns out the run with FES2014 included was unstable (run a),
so we have a separate run with TPX but all the other changes added  (run b)

<a name="P0.9a"></a>
### P0.9a CO9 AMM15 NEMO 404 ERA5+update GLS options +  Atlantic 3D UV specified,Tra specified,LN_FULL_TRUE +FES2014 (u-cd513) 

This Run combines ERA5+GLS (P0.8) with New baltic bdys using specified TS, UV 3D Both Atlantic and Baltic and uses FES2014 tides
this run should be analogous to all the changes brought in by NICO.
It turned out to be unstable to run be is exactly the same but reverting tides to TPXO which appears more stable

https://code.metoffice.gov.uk/svn/roses-u/c/d/5/1/3/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cd513 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | **NERC/NEMO_4.0.4_CO9_package_tides@r14364* |
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | Nico Baltic BDY Specified TS 3DUV specified, SSH ON |
| Bdy  | 2D Flather, 3D T Specified, 3D UV Specified |
| Tides | *FES2014*  | 
| RDT | 80 (3.6 ref for 60) |
| EOS | 1980 |
| SBC | *ERA5* |
| GLS | *Updated Options* |
| Completed | *No* |

<a name="P0.9b"></a>
### P0.9b CO9 AMM15 NEMO 404 ERA5+update GLS options +  Atlantic 3D UV specified,Tra specified,LN_FULL_TRUE +FES2014 (u-cd513) **Done**

This Run combines ERA5+GLS (P0.8) with New baltic bdys using specified TS, UV 3D Both Atlantic and Baltic and uses TPXO tides
this run should be analogous to all the changes brought in by NICO except for the tides

https://code.metoffice.gov.uk/svn/roses-u/c/d/6/1/1/trunk/app/nemo_cice/rose-app.conf


| Suite ID | u-cd611 |
|---|--|
| Period | 2004-01-01 -> 2014-12-31 |
| NEMO CODE  | **NERC/NEMO_4.0.4_CO9_package_tides@r14364* |
| Atlantic BDY | GLOSEA (SJPZA/D) |
| Baltic BDY | Nico Baltic BDY Specified TS 3DUV specified, SSH ON |
| Bdy  | 2D Flather, 3D T Specified, 3D UV Specified |
| Tides | *TPXO*  | 
| RDT | 80 (3.6 ref for 60) |
| EOS | 1980 |
| SBC | *ERA5* |
| GLS | *Updated Options* |
| Completed | *Yes* |

<a name="NATL"></a>
# NATL12 BDYS Oper restart 2016,2017

Here we have a series of short runs spanning 2016,2017 (runs with purely oper forcing also cover 2018
Note the default Atlantic boundaries are from NATL12 (North Atlantic 1/12th degree)
We pick up on the ERA5 data for this period as used in the op suite and a restart for JAN 02 2016.

We run with existing GLS options and those proposed by Maria.
We run with ERAI forcing as in the longer runs.
We also have a run using GLOSEA TS data for the boundaries.
Yet to do full run with Barotropic GLOSEA data)

<a name="P0.0_OP_FORCE">


## NATL ATLANTIC BDY, ERA5 SBC, OLD GLS P0.0_OP_FORCE( u-cd014, done)
https://code.metoffice.gov.uk/svn/roses-u/c/d/0/1/4/trunk/app/nemo_cice/rose-app.conf
Starts from operational restart 20160101
Uses same settings as in P0.0 BUT uses operational SBC and BDY forcing:
| Suite ID | u-cd014 |
|----------|---------|
| SBC | ERA5+ECMWF |
| Atlantic BDY | NATL12 (FRS,2DUV)|
| GLS | Old Options |

 Completed (2016,2017,2018)


<a name="P0.0_OP_FORCE_GLS"></a>
## NATL ATLANTIC BDY, ERA5 SBC, **NEW** GLS P0.0_OP_FORCE_GLS( u-cd101, done)
https://code.metoffice.gov.uk/svn/roses-u/c/d/1/0/1/trunk/app/nemo_cice/rose-app.conf
Starts from operational restart 20160101
Uses same settings as in P0.0_OP_FORCE BUT uses update GLS options:

| Suite ID | u-cd101 |
|----------|---------|
| SBC | ERA5+ECMWF BLK |
| Atlantic BDY | NATL12 (FRS,2DUV)|
| GLS | Updated Options |

 Completed (2016,2017,2018)


<a name="P0.0_OP_FORCE_ERAI"></a>
## NATL ATLANTIC BDY, **ERAI** SBC, OLD GLS P0.0_OP_FORCE_GLS( u-cd044, done)
https://code.metoffice.gov.uk/svn/roses-u/c/d/0/4/4/trunk/app/nemo_cice/rose-app.conf
Starts from operational restart 20160101
Uses same settings as in P0.0_OP_FORCE BUT uses uses ERAI SBC instead of ERA5

| Suite ID | u-cd044 |
|----------|---------|
| SBC | ERAI+NCAR |
| Atlantic BDY | NATL12 (FRS,2DUV)|
| GLS | Old Options |

 Completed (2016,2017) [ don't have 2018 ERAI data to hand]



<a name="P0.0_OP_FORCE_GLOSEA_TSBDY"></a>
## GLOSEA TS BDY, Barotropic NATL ATLANTIC BDY, ERA5 SBC, OLD GLS P0.0_OP_FORCE_GLOSEA_TSBDY
https://code.metoffice.gov.uk/svn/roses-u/c/d/2/2/4/trunk/app/nemo_cice/rose-app.conf
Starts from operational restart 20160101
Uses same settings as in P0.0_OP_FORCE BUT uses uses GLOSEA TS data on the open Atlantic bdy

| Suite ID | u-cd224 |
|----------|---------|
| SBC | ERAI |
| Atlantic BDY | NATL12 (FRS,2DUV)|
| GLS | Old Options |

 Completed (2016,2017) [ no GLOSEA data for 2018 ]




<a name="P0.0_OP_FORCE_ECMWF_BLK"></a>
## NATL ATLANTIC BDY, ERA5 SBC, OLD GLS P0.0_OP_FORCE NCAR BLK FORMULAE ( u-cd399, done)
https://code.metoffice.gov.uk/svn/roses-u/c/d/3/9/9/trunk/app/nemo_cice/rose-app.conf
Starts from operational restart 20160101
Uses same settings as in P0.0 BUT uses operational SBC and BDY forcing AND uses NCAR BLK formula not ECMWF
| Suite ID | u-cd014 |
|----------|---------|
| SBC | ERA5+NCAR |
| Atlantic BDY | NATL12 (FRS,2DUV)|
| GLS | Old Options |

 Completed (2016,2017,2018)


# CO7 GMD paper profile plots against EN4

Just a quick replication of Figure 6 from the original CO7 GMD paper against profiles:

   * <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15_EN4_PLOTS/TS_profiles_CO7_P00_P03_P06_P07_EN4_mask-1_region02_jja.html>2004-2014 JJA Outer Shelf</a>
   * <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15_EN4_PLOTS/TS_profiles_CO7_P00_P03_P06_P07_EN4_mask-1_region03_jja.html>2004-2014 JJA Northern North Sea </a>
   * <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15_EN4_PLOTS/TS_profiles_CO7_P00_P03_P06_P07_EN4_mask-1_region04_jja.html> 2004-2014 JJA Nowegian Trench </a>
   * <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15_EN4_PLOTS/TS_profiles_CO7_P00_P03_P06_P07_EN4_mask-1_region02_djf.html> 2004-2014 DJF Outer Shelf</a>
   * <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15_EN4_PLOTS/TS_profiles_CO7_P00_P03_P06_P07_EN4_mask-1_region03_djf.html> 2004-2014 DJF Northern North Sea </a>
   * <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15_EN4_PLOTS/TS_profiles_CO7_P00_P03_P06_P07_EN4_mask-1_region04_djf.html>2004-2014 DJF Nowegian Trench </a>