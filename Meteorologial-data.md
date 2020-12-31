# Meteorological data

## Introduction

* The MPTRAC model needs meteorological input data (winds, temperature, ...) to perform the trajectory calculations and for other tasks.
* The meteo data should be provided as netCDF files on a regular grid (pressure, longitude, latitude). Each time step of the reanalysis data should be provided as a separate netCDF file. The time step of the corresponding meteo data file is inferred from the filename following this naming convention:
```
     <basename>_<YYYY>_<MM>_<DD>_<HH>.nc
```
* At a minimum, MPTRAC needs temperature (T), zonal wind (U), meridional wind (V), and vertical velocity (W). Additionally, many applications need specific humidity (Q), ozone (O3), cloud liquid water content (CLWC), and cloud ice water content (CIWC).
* It is also necessary to download the surface pressure (PS or LNSP) and the surface geopotential height (Z).
* It is possible to provide meteo data on model levels rather than pressure levels. In this case, pressure (PL) on model levels is required as an additional input variable in order to perform a vertical interpolation from model levels to pressure levels.
* See the example/meteo/ directory in the MPTRAC repository for an example of the meteo data netCDF files.

## The ECMWF reanalyses

### Overview

* As an example, we discuss the use of [ERA-Interim](https://www.ecmwf.int/en/forecasts/datasets/reanalysis-datasets/era-interim) and [ERA5](https://www.ecmwf.int/en/forecasts/datasets/reanalysis-datasets/era5) reanalysis data provided by the European Centre for Medium-Range Weather Forecasts (ECMWF) to run the MPTRAC model.
* ERA-Interim is a global atmospheric reanalysis that is available from 1 January 1979 to 31 August 2019. The data assimilation system used to produce ERA-Interim is based on a 2006 release of the IFS (Cy31r2). The system includes a 4-dimensional variational analysis (4D-Var) with a 12-hour analysis window. The spatial resolution of the data set is approximately 80 km (T255 spectral) on 60 levels in the vertical from the surface up to 0.1 hPa.
* A first segment of the ERA5 dataset is now available for public use (1979 to within 5 days of real time). ERA5 provides hourly estimates of a large number of atmospheric, land and oceanic climate variables. The data cover the Earth on a 30 km grid and resolve the atmosphere using 137 levels from the surface up to a height of 80 km. ERA5 includes information about uncertainties for all variables at reduced spatial and temporal resolutions.

### Download of ERA-Interim data

* The first step is to download the ERA-Interim data from [ECMWF's data archive](https://apps.ecmwf.int/datasets/data/interim-full-daily). It is recommended to download data in grib file format at 0.75°x0.75° horizontal resolution, on all 60 model levels, and at 6-hourly time intervals.
* Alternatively, download ERA5 from the [Copernicus Climate Change Service (C3S) Climate Date Store](https://cds.climate.copernicus.eu/#!/search?text=ERA5&type=dataset). It is recommended to download the data in grib file format at 0.3°x0.3° horizontal resolution, on all 137 model levels, and at hourly time intervals.

### Interpolation to pressure levels

* The second step is to interpolate the ERA-Interim data from model levels to pressure levels. Here, a set of target pressure levels needs to be selected. It is recommended to use a set of 60 pressure levels that matches the vertical sampling of the model level data (as defined by a fixed surface pressure of 1013.25 hPa and [ECMWF's a and b level coefficients](https://www.ecmwf.int/en/forecasts/documentation-and-support/60-model-levels)).
* The CDO tools can be used to perform the vertical interpolation from model levels to pressure levels and to convert from grib to netCDF file format. For example:
```
    # load modules...
    module load Intel ParaStationMPI CDO

    # merge surface and model level grib files...
    cdo -P 8 merge 2020010100_sf.grb 2020010100_ml.grb merge.grib

    # interpolate to pressure levels and create netCDF file...
    cdo -P 8 -a -f nc -t ecmwf ml2pl,101325,101085,100726,100202,99474.7,98514,97298.7,95814.8,94055.1,92018.9,89711.2,87142,84326.3,81283,78034.6,74606.3,71026.3,67324,63530.6,59677.7,55797.3,51920.9,48079.1,44300.9,40613.3,37040.7,33604.4,30321.7,27205.9,24265.2,21502.5,18914.7,16508.9,14290.2,12261.4,10422.9,8772.74,7306.63,6018.02,4906.71,3960.29,3196.42,2579.89,2082.27,1680.64,1356.47,1094.83,883.66,713.22,575.65,464.62,373.97,298.5,234.78,180.58,134.48,95.64,63.65,38.43,20,10 merge.grib ei_2020_01_01_00.nc
```



## Meteoloud data archive in Jülich

* ERA-Interim netCDF files for usage with MPTRAC can be found in the meteocloud data archive in Jülich:
```
/p/fastdata/slmet/slmet111/met_data/ecmwf/era_interim/pressure_0.75deg
```
* The netCDF files have been created from grib files in this directory:
```
/p/fastdata/slmet/slmet111/met_data/ecmwf/era_interim/grib_0.75deg
```
* You need to register to get access to the meteocloud data archive, see [this web site](https://datapub.fz-juelich.de/slcs/meteocloud) for details.
