# Table of contents
   1. [ A record of tidal harmonics in AMM15 P0.x experiments](#Title)
      1. [Comparison of P0 with old equilibrium tide values and TPXO forcing against P0 with FES2014 forcing and updated equilibrium values](FES_V_P0.0)
      1. [Comparison of TPXO with old equilibrium tides versus TPXO with new equilibrium tides](#NEWQUIL_V_P0.0)



<a name="Title"></a>

# A record of tidal harmonics in AMM15 P0.x experiments
<a name="FES_V_P0.0"></a>
## Comparison of P0 with old equilibrium tide values and TPXO forcing against P0 with FES2014 forcing and updated equilibrium values.

**NOTE** we had a first run P0.1a that had problems with the equilibrium tidal values and was missing the Love number in the namelist.
These are now corrected for and use a Love number of 0.69 in P0.1b

Note the full set of plots for P.0.1b V P.0.0 can be found under:

http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/

The older plots with the bug are still available under

http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/BEFORE_BUG_PHASE_CORRECTION_AND_LOVE_NUMBER_FIX_P0_FES2014_V_P0_TPXO_PLOTS/

The Year labelling is the analysis done since the start of 2004 to the end of the year label, which gives an idea      
of how extra years of data effects the overall analysis.


The equivalent for CO7 3.6 V P0.0.0 can be found at 
http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/CO7_3.6_V_4.0.4_p0.0_PLOTS/

|  Constituent  | P0.1 (FES2014)  | P0.0 (TPXO)   | CO7 3.6 | FES V P0 PLOT(Clickable) | Comments |
|---------------|-----------------|---------------|---------|---------------|-------|
| Q1  Amp       | 0.88 cm         | 0.73 cm       |  0.76 cm |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_Q1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_Q1.png"  width=150 /> |  similar  |
| O1 Amp        |   1.06 cm       |  0.978 cm     | 0.95 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_O1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_O1.png"  width=150 /> |  Similar   |
| P1 Amp        |  1.32 cm        |  0.62 cm      | 0.63 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_P1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_P1.png"  width=150 /> |   Significant degredation in FES2014 Over doing Amplitude in North Sea, Compare with TPXO and new equitide..  |
| S1 Amp        | 0.74 cm         | 0.77 cm       | 0.73 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_S1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_S1.png"  width=150 /> |  At least some sort of correlation in FES case    |
| K1 Amp        | 4.06cm          | 1.36 cm       | 1.36 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_K1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_K1.png"  width=150 /> |    Again FES overdoing amplitude   |
| 2N2 Amp      | 1.19 cm         | 4.10 cm       | 4.1 cm |  <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_2N2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_2N2.png"  width=150 /> |   Not present in TPX case  |
| MU2 Amp      | 2.06 cm         | 4.69 cm       | 4.61 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_MU2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_MU2.png"  width=150 />  |   FES2014 significantly better  |
| N2 Amp        | 2.82 cm         | 2.34 cm       | 2.59 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_N2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_N2.png"  width=150 /> | Not much in it TPX slightly  better |
| NU2 Amp      | 0.92 cm         | 5.46 cm       | 5.48 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_NU2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_NU2.png"  width=150 />  |   FES much better   |
| M2 Amp        | 10.9 cm         | 10.8 cm       | 11.42 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_M2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_M2.png"  width=150 />| Hardly anything it overall     FES better in North Sea worse in Irish Sea|
| L2 Amp      | 2.00 cm         | 4.38 cm       | 4.39 cm |  <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_L2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_L2.png"  width=150 />   |  FES clearly better   |
| T2 Amp      | 0.87 cm         | 2.55 cm       | 2.56 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_T2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_T2.png"  width=150 />   | FES actually has this consitutent |
| S2 Amp        |  3.44 cm        | 3.90 cm       | 4.30 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_S2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_S2.png"  width=150 /> |  Not much in it FES slightly better, particularly North Sea coast   |
| K2 Amp       | 1.01 cm         | 0.94 cm       | 0.96 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_K2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_K2.png"  width=150 /> | Very similar    |
| M4 Amp       | 5.03 cm         | 5.10 cm       | 5.07 cm | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_M4.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2014_AMM15_M4.png"  width=150 /></a> | Not much in it   |




|  Constituent  | P0.1 (FES2014)  | P0.0 (TPXO)   | CO7 3.6 |FES V P0 PLOT(Clickable) |  Comments |
|---------------|-----------------|---------------|---------|-------------------------|-----------|
| Q1 Phase      | 29.1&deg;       | 29.8&deg;     | 30.0&deg; | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_Q1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_Q1.png"  width=150 /> |     |
| O1 Phase      |     19.2&deg;   |    12.1&deg;  | 12.2&deg; | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_O1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_O1.png"  width=150 /> |      |
| P1 Phase      | 21.1&deg;       | 18.4&deg;     | 18.4&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_P1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_P1.png"  width=150 /> |   Issues with P1 Phase in FES in North Sea seems to be a slight phase shift between FES and TPXO for P1   |
| S1 Phase      | 49.0&deg;       | 138.5&deg;    | 142.4&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_S1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_S1.png"  width=150 /> |  FES actually has some correlation with OBS   |
| K1 Phase      | 26.8&deg;       | 13.8&deg;     | 13.8&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_K1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_K1.png"  width=150 /> |  Simlar to P1, FES has a phase shift offset compared to obs and TPX of a few degrees.   |
| 2N2 Phase     | 28.1&deg;       | 152.6&deg;    | 155.7&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_2N2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_2N2.png"  width=150 /> | TPX clearly hasn't got this constituent    |
| MU2 Phase     | 36.5&deg;       | 73.8&deg;     | 72.9&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_MU2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_MU2.png"  width=150 /> |   FES much better  |
| N2 Phase      | 20.9&deg;       | 21.0&deg;     | 21.1&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_N2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_N2.png"  width=150 /> |   Like P1 K1 again slight offset in phase in N2   |
| NU2 Phase     | 12.1&deg;       | 58.0&deg;     | 57.3&deg; | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_NU2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_NU2.png"  width=150 /> |   TPX run looks like it hasn't got this constituent |
| M2 Phase      | 12.4&deg;       | 10.6&deg;     | 10.5&deg;  |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_M2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_M2.png"  width=150 /> | Phase offset again apparent particularly in North Sea and North of Scotland    |
| L2 Phase      | 38.8&deg;       | 45.9&deg;     | 45.2&deg; | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_L2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_L2.png"  width=150 /> | Much better in FES case |
| T2 Phase      | 26.4&deg;       | 151.3&deg;    | 152.9&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_T2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_T2.png"  width=150 /> |   Looks like TPX run does not have this constituent    |
| S2 Phase      |  13.5&deg;      | 12.9&deg;     | 12.7&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_S2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_S2.png"  width=150 /> |   As in other constituents again slight phase offset in FES   |
| K2 Phase      | 13.1&deg;       | 13.9&deg;     | 12.9&deg; | <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_K2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_K2.png"  width=150 /> |   Yet again slight phase offset in FES |
| M4 Phase      | 55.9&deg;       | 54.7&deg;     | 52.7&deg; |<a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_M4.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2014_AMM15_M4.png"  width=150 /> | Not much in it   |

<a name="NEWQUIL_V_P0.0"></a>
## Comparison of TPXO with old equilibrium tides versus TPXO with new equilibrium tides.
The FES run included not only extra constituents required by the FES tides, but updates to the equilibrium tidal values.

To get an idea of how much just the update tidal code effected the solution independent of the FES tidal forcing data set
the newer code is run with the existing TPX tidal constituents and compared to P.0.0


Full plots are here( this only goes up to 2009):

http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/UPDATED_EQUIL_V_P0_EQUIL_PLOTS/

picking out some constituents where FES had problems

For P1 Amplitude for FES struggled, but we also see the same degradation with TPXo used with the new code:
|   FES Comparison |  TPXO with newer NEMO tidal code comparison |
|------------------|---------------------------------------------|
| <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2009_AMM15_P1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/2009_AMM15_P1.png"  width=500 /></a>| <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/UPDATED_EQUIL_V_P0_EQUIL_PLOTS/2009_AMM15_P1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/UPDATED_EQUIL_V_P0_EQUIL_PLOTS//2009_AMM15_P1.png"  width=500 /></a> | 


Likewise for M2 Phase (and other constituents) for FES struggled, but we also see similar be it less, degradation with TPXO Phase used with the new code:
|   FES Comparison |  TPXO with newer NEMO tidal code comparison |
|------------------|---------------------------------------------|
| <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2009_AMM15_M2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2009_AMM15_M2.png"  width=500 /></a>| <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/UPDATED_EQUIL_V_P0_EQUIL_PLOTS/PHASE_2009_AMM15_M2.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/UPDATED_EQUIL_V_P0_EQUIL_PLOTS/PHASE_2009_AMM15_M2.png"  width=500 /></a> | 



K1 Phase for FES particularly struggled, ans there is very similar degradation with TPXO Phase used with the new code:
|   FES Comparison |  TPXO with newer NEMO tidal code comparison |
|------------------|---------------------------------------------|
| <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2009_AMM15_K1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/P0_FES2014_V_P0_TPXO_PLOTS/PHASE_2009_AMM15_K1.png"  width=500 /></a>| <a href=http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/UPDATED_EQUIL_V_P0_EQUIL_PLOTS/PHASE_2009_AMM15_K1.png><img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/AMM15TIDES/UPDATED_EQUIL_V_P0_EQUIL_PLOTS/PHASE_2009_AMM15_K1.png"  width=500 /></a> | 
More plots on this to follow