# Tropopause data

* This wiki page provides some information on the methods used to calculate and extract tropopause data with MPTRAC.

## Determination of the tropopause

* In general, the tropopause data in MPTRAC are directly calculated from the given meteorological input data.

* The method used to extract the height level of the tropopause is selected by the parameter MET_TROPO.

* The following options to determine the tropopause have been implemented:

| Parameter MET_TROPO | Description       |
| ------------------- | ----------------- |
| 0           | no tropopause is calculated |
| 1           | use NCEP/NCAR reanalysis monthly mean zonal mean climatology |
| 2           | extract the cold point (temperature minimum) |
| 3 (default) | use WMO definition based on thermal lapse rate |
| 4           | extract location of the second tropopause |
| 5           | use dynamical definition (3.5 PVU in the extratropics and 380 K in the tropics) |
