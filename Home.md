Welcome to the ASDI-CMIP6-DCPP-hindcast wiki!

# met-office-cmip6 data on ASDI:

This data is a replica of hindcast data published for the Decadal Climate Prediction Project by the Met Office data to CMIP6 via [ESGF](https://esgf-ui.ceda.ac.uk/search). Data is stored in collections of netCDF4 files structured and organised according to the Directory Reference Syntax recorded in the [Global Attributes documentation for CMIP6](https://zenodo.org/records/15670624).

The directory structure is illustrated below
```
CMIP6/
    CMIP/MOHC/HadGEM3-GC31-MM/piControl/
        r1i1p1f1/
            fx/
                [variable name]/
                    gn/vYYYYMMDD/
                        [files]
            Ofx/
                [variable name]/
                    gn/vYYYYMMDD/
                        [files]
    DCPP/MOHC/HadGEM3-GC31-MM/dcppA-hindcast/
        s<start year>-r<ensemble index>i1p1f2/
            [table id]/
                [variable name]/
                    gn/vYYYYMMDD/
                        [files]
```
The "fixed" variables, i.e. those that do not vary in time, included from the HadGEM3-GC31-MM piControl (pre-industrial control) simulation include [orography (fx/orog)](https://met-office-cmip6.s3-eu-west-2.amazonaws.com/CMIP6/CMIP/MOHC/HadGEM3-GC31-MM/piControl/r1i1p1f1/fx/orog/gn/v20200108/orog_fx_HadGEM3-GC31-MM_piControl_r1i1p1f1_gn.nc) and [land-sea mask](https://met-office-cmip6.s3-eu-west-2.amazonaws.com/CMIP6/CMIP/MOHC/HadGEM3-GC31-MM/piControl/r1i1p1f1/fx/sftlf/gn/v20200108/sftlf_fx_HadGEM3-GC31-MM_piControl_r1i1p1f1_gn.nc).

The hindcast data includes simulations starting each year between 1960 and 2018, with 10 ensemble members for each year. For example to obtain the monthly mean surface temperature for the seventh simulation starting in 1998 look [here](https://met-office-cmip6.s3.eu-west-2.amazonaws.com/index.html#CMIP6/DCPP/MOHC/HadGEM3-GC31-MM/dcppA-hindcast/s1961-r1i1p1f2/Amon/tas/gn/v20200417/).

Files are named using the following naming convention (see link to Global Attributes document above for full details);

```
<variable name>_<table id>_HadGEM3-GC31-MM_dcppA-hindcast_s<start-year>-r<ensemble index>i1p1f2_gn_<start date>-<end date>.nc
```

Data for each year is stored separately and the start and end date format is YYYYMM for most files with the exception of those in the day table (daily frequency) for which the format is YYYYMMDD.