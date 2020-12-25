This document describes the use of ERA-Interim data to run the MPTRAC model.

# Download of ERA-Interim data

* The first step is to download the ERA-Interim data from ECMWF's data archive.

# Interpolation from model levels to pressure levels

* The second step is to interpolate the ERA-Interim data from model levels to pressure levels and to convert from grib to netCDF file format.

* The script below has been used to prepare ERA-Interim files for MPTRAC:

```
#!/bin/bash

# Load modules...
module use /usr/local/software/jureca/OtherStages
module load Stages/2017a
module load Intel/2017.2.174-GCC-5.4.0 ParaStationMPI/5.1.9-1 CDO/1.7.2

# Loop over time steps...
for year in $(seq 2019 -1 1979) ; do
    for mon in 01 02 03 04 05 06 07 08 09 10 11 12 ; do
        for day in 01 02 03 04 05 06 07 08 09 $(seq 10 1 31) ; do
            for hour in 00 06 12 18 ; do

                # Write info...
                echo "Convert $year, $mon, $day, $hour ..."
                
                # Check if file exists...
                [ -s nc/$year/ei_${year}_${mon}_${day}_${hour}.nc ] && continue
                
                # Create directory...
                mkdir -p nc/$year
                
                # Remove temporary files...
                rm -f merge.grib
                
                # Set Olaf's hour...
                hour2=$(echo $hour | awk '{print $1*100}')
                
                # Check if files exist...
                [ -s ../grib_0.75deg/${year}/${mon}/${year}${mon}${day}${hour2}_ml.grb ] || continue
                [ -s ../grib_0.75deg/${year}/${mon}/${year}${mon}${day}${hour2}_sf.grb ] || continue

                # Merge grib files...
                cdo -P 8 merge ../grib_0.75deg/${year}/${mon}/${year}${mon}${day}${hour2}_sf.grb ../grib_0.75deg/${year}/${mon}/${year}${mon}${day}${hour2}_ml.grb merge.grib
                
                # Create netCDF file...
                cdo -P 8 -a -f nc -t ecmwf ml2pl,101325,101085,100726,100202,99474.7,98514,97298.7,95814.8,94055.1,92018.9,89711.2,87142,84326.3,81283,78034.6,74606.3,71026.3,67324,63530.6,59677.7,55797.3,51920.9,48079.1,44300.9,40613.3,37040.7,33604.4,30321.7,27205.9,24265.2,21502.5,18914.7,16508.9,14290.2,12261.4,10422.9,8772.74,7306.63,6018.02,4906.71,3960.29,3196.42,2579.89,2082.27,1680.64,1356.47,1094.83,883.66,713.22,575.65,464.62,373.97,298.5,234.78,180.58,134.48,95.64,63.65,38.43,20,10 merge.grib nc/$year/ei_${year}_${mon}_${day}_${hour}.nc
                
                # Remove temporary files...
                rm -f merge.grib
                
            done
        done
    done
done
```
# ERA-Interim data in Jülich

* ERA-Interim netCDF files for usage with MPTRAC can be found in the meteocloud data archive in Jülich:

```
/p/fastdata/slmet/slmet111/met_data/ecmwf/era_interim/pressure_0.75deg
```

* The netCDF files have been created from grib files in this directory:

```
/p/fastdata/slmet/slmet111/met_data/ecmwf/era_interim/grib_0.75deg
```
