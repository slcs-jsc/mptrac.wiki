Apps
====

Currently 17 apps are available:

-   `atm_conv <atm_conv>`{.interpreted-text role="ref"}
-   `atm_dist <atm_dist>`{.interpreted-text role="ref"}
-   `atm_init <atm_init>`{.interpreted-text role="ref"}
-   `atm_select <atm_select>`{.interpreted-text role="ref"}
-   `atm_split <atm_split>`{.interpreted-text role="ref"}
-   `atm_stat <atm_stat>`{.interpreted-text role="ref"}
-   `day2doy <day2doy>`{.interpreted-text role="ref"}
-   `doy2day <doy2day>`{.interpreted-text role="ref"}
-   `jsec2time <jsec2time>`{.interpreted-text role="ref"}
-   `met_map <met_map>`{.interpreted-text role="ref"}
-   `met_prof <met_prof>`{.interpreted-text role="ref"}
-   `met_sample <met_sample>`{.interpreted-text role="ref"}
-   `met_zm <met_zm>`{.interpreted-text role="ref"}
-   `time2jsec <time2jsec>`{.interpreted-text role="ref"}
-   `trac <trac>`{.interpreted-text role="ref"}
-   `tropo <tropo>`{.interpreted-text role="ref"}
-   `tropo_sample <tropo_sample>`{.interpreted-text role="ref"}

trac
----

The major app for calculating forward or backward trajectories is trac.
It is called with at least four (4) arguments:

``` {.sourceCode .bash}
# calling trac
$ trac  <dirlist> <ctl> <atm_in> <metbase>
```

The required arguments are:

-   *dirlist*: A file containing directories to be processed. Each
    directory has to have an own control parameter file and a starting
    point file.
-   *ctl*: In the control parameter file the configuration parameters
    can be set.
-   *atm\_in*: The starting point file contains a list of starting
    points for the trajectory calculation.
-   *metbase*: Here, the path to the meteorological data files and their
    basename shall be given.

Example from the repository:

``` {.sourceCode .bash}
# minimal required input to run trac
$ trac data/dirlist trac.ctl atm_split.tab meteo/ei
```

In addition it is possible to append control parameters, giving the flag
name first, followed by the parameter, all separated by a space.
Example:

``` {.sourceCode .bash}
#
$ trac data/dirlist trac.ctl atm_split.tab meteo/ei ATM_BASENAME atm_diff GRID_BASENAME grid_diff
```

The following `control parameters <config>`{.interpreted-text
role="doc"} are effective in trac:

::: {.todo}
add flaglist here \....
:::

atm\_conv
---------

Converts file format of air parcel data files.

``` {.sourceCode .bash}
# calling atm_conv
$ atm_conv  <ctl> <atm_in> <atm_in_type> <atm_out> <atm_out_type>
```

atm\_dist
---------

Calculate transport deviations of trajectories.

``` {.sourceCode .bash}
# calling atm_dist
$ atm_dist  <ctl> <dist.tab> <param> <atm1a> <atm1b> [<atm2a> <atm2b> ...]
```

atm\_init
---------

Create atmospheric data file with initial air parcel positions.

``` {.sourceCode .bash}
# calling atm_init
$ atm_init  <ctl> <atm_out>
```

atm\_select
-----------

Extract subsets of air parcels from
`atmospheric data files <atm_data_file>`{.interpreted-text role="ref"}.

The calling sequence is:

``` {.sourceCode .bash}
# calling atm_select
$ atm_select  <ctl> <atm_select> <atm1> [<atm2> ...]
```

The atmospheric data file(s) \<atm1\> \[\<atm2\> \...\] contain(s) a
list of data points with the structure:

`time altitude longitude latitude quantity_1 quantity_2 ...`

Following the selection criteria provided in the
`control file <control_file>`{.interpreted-text role="ref"} \<ctl\>
`atm_select` extracts a subset of the data points and writes them into a
new `atmospheric data file <atm_data_file>`{.interpreted-text
role="ref"} with the file name provided in \<atm\_select\>. The
following `atm_select` specific configuration parameters can be used:

  parameter        purpose                             default
  ---------------- ----------------------------------- ---------
  SELECT\_STRIDE   select every i-th data point        1
  SELECT\_IP0      set index range start               0
  SELECT\_IP1      set index range end                 0
  SELECT\_T0       set time range start \[s\]          0
  SELECT\_T1       set time range end \[s\]            0
  SELECT\_Z0       set altitude range start \[km\]     0
  SELECT\_Z1       set altitude range end \[km\]       0
  SELECT\_LON0     set longitude range start \[deg\]   0
  SELECT\_LON1     set longitude range end \[deg\]     0
  SELECT\_LAT0     set latitude range start \[deg\]    0
  SELECT\_LAT1     set latitude range end \[deg\]      0
  SELECT\_R0       set radius range start \[km\]       0
  SELECT\_R1       set radius range end \[km\]         0
  SELECT\_RLON     set station longitude \[deg\]       0
  SELECT\_RLAT     set station latitude \[deg\]        0

The parameters should be given as an indexed list in the control file
(`example<example_atm_select>`{.interpreted-text role="ref"}).

::: {.note}
::: {.admonition-title}
Note
:::

The parameters can also be appended to the function call, but they will
cause error messages, as a loop runs over all input parameters \>= 3 and
tries to read files named as the control parameters. Despite the
annoying error messages the app will create a correct output file.
:::

atm\_split
----------

Split air parcels into a larger number of parcels.

The calling sequence is:

``` {.sourceCode .bash}
# calling atm_split
$ atm_split  <ctl> <atm_in> <atm_out>
```

The atmospheric input data file \<atm\_in\> contains a list of data
points with the structure:

`time altitude longitude latitude quantity_1 quantity_2 ...`

Based on the locations provided in the input atmospheric data file
\<atm\_in\> `atm_split` generates a specified total number of data
points by generating new data points in a region defined by the
configuration parameters and stores the result in a new
`atmospheric data file <atm_data_file>`{.interpreted-text role="ref"}
with the file name provided in \<atm\_select\>.

The following `atm_split` specific configuration parameters can be used:

  parameter                                                                                                                                      purpose                                                                                                                                                                                                                                                                                                                                                                default
  ---------------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ---------
  SPLIT\_N                                                                                                                                       total number of data points to generate                                                                                                                                                                                                                                                                                                                                
  SPLIT\_M SPLIT\_DT SPLIT\_T0 SPLIT\_T1 SPLIT\_DZ SPLIT\_Z0 SPLIT\_Z1 SPLIT\_DX SPLIT\_LON0 SPLIT\_LON1 SPLIT\_LAT0 SPLIT\_LAT1 SPLIT\_KERNEL   total SO2 mass of all data points \[\] -99 delta time \[s\] 0 time window start \[s\] 0 time window end \[s\] 0 vertical radius \[km\] 0 altitude range start \[km\] 0 altitude range end \[km\] 0 horizontal radius \[km\] 0 longitude range start 0 longitude range end; LON0\<LON1 0 latitude range start 0 latitude range end; LAT0\<LAT1 0 kernel file name \--   9

If a range is provided the data points are distributed uniformly. If a
distance is provided (DT, DZ, DX), the data points are distributed with
a Gaussian random variate where e.g. \'distance\'/2.3548 = FWHM.

::: {.note}
::: {.admonition-title}
Note
:::

Instead of using the control file the configuration parameters can also
be appended to the function call.
:::

atm\_stat
---------

Calculate air parcel statistics.

``` {.sourceCode .bash}
# calling atm_stat
$ atm_stat  <ctl> <stat.tab> <param> <atm1> [<atm2> ...]
```

day2doy
-------

Convert date to day of year.

``` {.sourceCode .bash}
# calling day2doy
$ day2doy  <year> <mon> <day>
```

doy2day
-------

Convert day of year to date.

``` {.sourceCode .bash}
# calling doy2day
$ doy2day  <year> <doy>
```

jsec2time
---------

Convert Julian seconds to date.

``` {.sourceCode .bash}
# calling jsec2time
$ jsec2time  <jsec>
```

met\_map
--------

Extract map from meteorological data.

``` {.sourceCode .bash}
# calling met_map
$ met_map  <ctl> <map.tab> <met0> [<met1> ...]
```

met\_prof
---------

Extract vertical profile from meteorological data.

``` {.sourceCode .bash}
# calling met_prof
$ met_prof  <ctl> <prof.tab> <met0> [<met1> ...]
```

met\_sample
-----------

Sample meteorological data at given geolocations.

``` {.sourceCode .bash}
# calling met_sample
$ met_sample  <ctl> <sample.tab> <metbase> <atm_in>
```

met\_zm
-------

Extract zonal mean from meteorological data.

``` {.sourceCode .bash}
# calling met_zm
$ met_zm  <ctl> <zm.tab> <met0> [<met1> ...]
```

time2jsec
---------

Given a date and time this app returns the julian seconds since
01.01.2000.

``` {.sourceCode .bash}
# calling time2jsec
$ time2jsec  <year> <month> <day> <hour> <minute> <second> <remain>
```

The required arguments are:

-   *year*: The year, e.g. 2020.
-   *month*: Valid parameters for month are 1\--12.
-   *day*: Valid values for day are 1\--31.
-   *hour*: Valid values for hour are 0\--23.
-   *minute*: Valid values for minute are 0\--59.
-   *second*: Valid values for second are 0\--59.
-   *remain*: Can be used add milliseconds, e.g. 0.111. If this value is
    set to 1, a second is added.

::: {.note}
::: {.admonition-title}
Note
:::

This app also accepts values outside the valid value range whithout any
warning.
:::

tropo
-----

Create tropopause climatology from meteorological data.

``` {.sourceCode .bash}
# calling tropo
$ tropo  <ctl> <tropo.nc> <met0> [<met1> ...]
```

tropo\_sample
-------------

Sample the tropopause height from
`tropopause data file <tropopause_data_file>`{.interpreted-text
role="ref"} \<tropo.nc\> created by e.g.
`tropo <tropo>`{.interpreted-text role="ref"} at given time, latitude,
and longitude provided in the
`atmosphere data file <atm_data_file>`{.interpreted-text role="ref"}
\<atm\_in\>. The tropopause data files may contain snapshots at a
certain time or climatologies. The results in terms of tropopause
geometric height, pressure, temperature, and water vapour volume mixing
ratio are written to the
`tropopause sample output file <tropo_sample_file>`{.interpreted-text
role="ref"} \<sample.tab\>.

``` {.sourceCode .bash}
# calling tropo_sample
$ tropo_sample  <ctl> <sample.tab> <tropo.nc> <var> <atm_in>
```

The type of tropopause information to be extracted is selected with the
\<var\> argument. The following options are provided by the data files
generated by `tropo <tropo>`{.interpreted-text role="ref"}:

  parameter   description
  ----------- ---------------------------------
  clp         cold point tropopause
  dyn         dynamical tropopause
  wmo\_1st    WMO first lapse rate tropopause
  wmo\_2nd    WMO secon lapse rate tropopause

The following configuration parameters are effective in `tropo_sample`:

  parameter                                         purpose                                                                                                default
  ------------------------------------------------- ------------------------------------------------------------------------------------------------------ ---------
  TROPO\_LON0 TROPO\_LON1                           minimum longitude maximum longitude 180                                                                -180
  TROPO\_DLON TROPO\_LAT0 TROPO\_LAT1 TROPO\_DLAT   distance between longitudes minimum latitude -90 maximum latitude 90 distance between latitudes -999   -999
  TROPO\_H2O                                        extract water vapor mixing ratio at tropopause                                                         1
