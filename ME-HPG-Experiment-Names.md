# Test Summary:

## Bath01 (Reference bathy)

### REF: 
Rose: u-cg649

WAD: off

coords: SF12

bathymetry: amm15.bathydepth.nc

domain_cfg.nc: CO7_EXACT_CFG_FILE.nc

Envelope input file:


### me_r10_r07_bath01: 
Rose: u-cg649

WAD: off

coords: SF12

bathymetry: bathymetry.amm15_MEs_2env_0.1_0.07.nc

domain_cfg.nc: domain_cfg_bathymetry.amm15_MEs_2env_0.1_0.07.nc

Envelope input file: amm15_MEs_2env_10_07.inp

### me_r10_r07_bath01_refined: 
Rose: u-cg649

WAD: off

coords: SF12

bathymetry: amm15.bathy.2ME.refined.01.04.24.07.nc

domain_cfg.nc: domain_cfg_2ME_r10_r07_bath01_refined.nc 

Envelope input file:

## Bath02

### wad_sf12_bath02:
Rose: u-cg995

WAD: on

coords: ME

bathymetry: MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_amm15.bathydepth.co7.cs3x.cs20_zeros.nc

domain_cfg.nc: PRODUCE_CFG_FILE_EMODNET_2020_SIMLAR_TO_WAD_PAPER_ZENV_ALL_domain_cfg.nc

Envelope input file:

### wad_me_r10_r07_bath02:
Rose: u-cg995

WAD: on

coords: ME

bathymetry: MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_amm15.bathydepth.co7.cs3x.cs20_zeros.nc

domain_cfg.nc: domain_cfg_2ME_r10_r07_bath02_wad.nc

Envelope input file:

## Bath03

### wad_sf12_bath03
Rose: u-cg995

WAD: on

coords: SF12

bathymetry: BDY_COPY_CUTAMM15_TESTT.ncS23TT_MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_amm15.bathydepth.co7.cs3x.cs20.nc

domain_cfg.nc: PRODUCE_CFG_FILE_SMAG_ORDER_2_PASS_3_MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_domain_cfg.nc

Envelope input file:

### wad_me_r10_r07_bath03
Rose: u-cg995

WAD: on

coords: ME

bathymetry: BDY_COPY_CUTAMM15_TESTT.ncS23TT_MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_amm15.bathydepth.co7.cs3x.cs20_zeros.nc

domain_cfg.nc: domain_cfg_BDY_COPY_CUTAMM15_TESTT.ncS23TT_MERGE_GEBCO_DEEP_TO_200-100_EMODNET_TO_10-5_GEBCO_TO_COAST_amm15.bathydepth.co7.cs3x.cs20_zeros.nc

Envelope input file: amm15_MEs_2env_10_07.inp