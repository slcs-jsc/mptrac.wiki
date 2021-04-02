Global Configuration Parameters
===============================

To control and customize the simulations a set of parameters is
available. These parameters can be set in the so-called
`control file <control_file>`{.interpreted-text role="ref"}. The full
list of available parameters, their default value, a short description
and occansionally some hints are given below. Not all parameters are
required by each app.

::: {.todo}
are there mandatory parameters? What are the defaults? What are the
options?
:::

Atmospheric quantities
----------------------

The atmospheric quantities are parameters that are calculated and stored
along the trajectory.

### NQ

Number of atmopheric quantities.

**maximum:** 28

**default:** 0

### QNT\_NAME

Atmospheric quantity. Possible values are:

  identifier   quantity
  ------------ ---------------------------------------------
  t            temperature in K
  u zona       l wind speed in m/s
  v            meridional wind speed in m/s
  w            vertical wind speed in hPa/s
  z            geopotential height in km
  pv           potential vorticity in PVU
  ps           surface pressure in hPa
  pt           tropopause pressure in hPa
  m            mass in kg
  ens          ensemble ID \[-\]
  r repr       esentative particle dimension (radius) in m
  rho in k     g/m³
  p            pressure in hPa
  h2o          water vapour volume mixing ratio in ppv
  o3           ozone mixing volume ratio in ppv
  lwc          cloud liquid water content in kg/kg
  iwc          cloud ice water content in kg/kg
  pc           cloud top pressure in hPa
  hno3         nitric acid volume mixing ratio in ppv
  oh           OH radical concentration in molec/cm³
  rh           relative humidity in %
  theta        potential temperature in K
  vh           horizontal wind speed in m/s
  vz           vertical wind speed in m/s
  tice         ice existence temperature in K
  tsts         STS PSC formation temperature in K
  tnat         NAT PSC existence temperature in K
  stat         station flag \[-\]

The quantities are given as an indexed list. Example:

    NQ = 2
    QNT_NAME[0] = t
    QNT_NAME[1] = u

### QNT\_FORMAT

Format of the quantity.

**Default**: %g, which accepts both, float or exponential notation

### QNT\_UNIT

If the quantity name in QNT\_NAME does not match any of the listed
strings, a string can be given.

::: {.todo}
Is this for additional values or shall this specify an unit of a
quantity?
:::

Simulation time step
--------------------

The temporal direction of the trajectory, end time, and the internal
time step (to obey the CFL criterion and to reduce the truncation error)
can be controlled.

### DIRECTION

Flag for forward or backward (in time) trajectory. The options are:

  option   description
  -------- --------------------
  1        forward direction
  -1       backward direction

**Default:** 1, for forward direction

### T\_STOP

End time of the simulation in Julian seconds. To convert a given date
use the app `time2jsec <time2jsec>`{.interpreted-text role="ref"} .

**Default:** 1e100 s

### DT\_MOD

Internal time step of the simulation. The optimal time step depends on
the selected integration scheme and the reanalysis data. Meaningful
values for the 4th-order Runge--Kutta method are 600 s with ERA-Interim
and 240 s for ERA5. Further discussions and recommendations for
appropriate values are given in
`Rößler et al., GMD, 2018 <roessler2018>`{.interpreted-text role="ref"}.

**Default:** 600 s

Meterological data
------------------

### DT\_MET

Time step of meteorological data \[s\].

**Default:** 21600 s

### MET\_DX

Stride for longitudes.

**Default:** 1

Values larger than 1 can be used to e.g. downsample the meteorological
input data.

### MET\_DY

Stride for latitudes.

**Default:** 1

Values larger than 1 can be used to e.g. downsample the meteorological
input data.

### MET\_DP

Stride for pressure levels.

**Default:** 1

Values larger than 1 can be used to e.g. downsample the meteorological
input data.

### MET\_SX

Smoothing for longitudes.

**Default:** 1

### MET\_SY

Smoothing for latitudes.

**Default:** 1

### MET\_SP

Smoothing for pressure levels.

**Default:** 1

### MET\_NP

Number of target pressure levels.

**Default:** 0

### MET\_P

Target pressure levels \[hPa\].

### MET\_TROPO

Tropopause definition. The options are:

  option   description
  -------- -------------
  0        none
  1        clim
  2        cold point
  3        WMO\_1st
  4        WMO\_2nd

**Default:** 3

### MET\_STAGE

Command to stage meteo data.

### MET\_DT\_OUT

Time step for sampling meteo data along trajectories \[s\].

**Default:** 0.1 s

Isosurface parameters
---------------------

### ISOSURF

Isosurface parameter. The options are:

  option   description
  -------- -------------
  0        none
  1        pressure
  2        density
  3        theta
  4        balloon

**Default:** 0

### BALLOON

Balloon position filename.

Diffusion Parameters
--------------------

### TURB\_DX\_TROP

Horizontal turbulent diffusion coefficient in the free troposphere
\[m\^2/s\].

**Default:** 50 m2/s

### TURB\_DX\_START

Horizontal turbulent diffusion coefficient in the stratosphere
\[m\^2/s\].

**Default:** 0

### TURB\_DZ\_TROP

Vertical turbulent diffusion coefficient in the free troposphere
\[m\^2/s\].

**Default:** 0

### TURB\_DZ\_STRAT

Vertical turbulent diffusion coefficient in the stratosphere \[m\^2/s\].

**Default:** 0.1 m\^2/s

### TURB\_MESOX

Horizontal scaling factor for mesoscale (subgrid scale) wind
fluctuations.

**Default:** 0.16 -\>40%

### TURB\_MESOZ

Vertical scaling factor for mesoscale (subgrid scale) wind fluctuations.

**Default:** 0.16 -\>40%

Species Parameters
------------------

### SPECIES

### MOLMASS

Molar mass \[g/mol\].

**Default:** -999

### TDEC\_TROP

Life time of particles (troposphere) \[s\].

**Default:** 0

### TDEC\_STRAT

Life time of particles (stratosphere) \[s\].

**Default:** 0

### OH\_CHEM

**Default:** 0

### WET\_DEPO

**Default:** 0

PSC analysis
------------

### PSC\_H2O

H2O volume mixing ratio for PSC analysis. ???unit???

**Default:** 4e-6

### PSC\_HNO3

HNO3 volume mixing ratio for PSC analysis. ???unit???

**Default:** 9e-9

Output of atmospheric data
--------------------------

The locations of the Lagrangian trajectories can be stored at individual
time steps.

**Example:** See example from repository.

### ATM\_BASENAME

String defining the basename of the output file for the atmospheric
data.

**Default:** -

### ATM\_GPFILE

String defining the basename for a GNUPLOT data file.

**Default:** -

### ATM\_DT\_OUT

Defines the output time step in seconds.

**Default:** 86400 s

### ATM\_FILTER

::: {.todo}
find out what this is for\...
:::

**Default:** 0

### ATM\_STRIDE

Integer defining the i-th data point to be written.

**Default:** 1; write every data point

### ATM\_TYPE

Flag indicating the file type of the atmospheric data. This flag affects
reading and writing of the data. The options are:

    0 - ascii data file
    1 - binary data file
    2 - netCDF data file

**Default:** 0

Output of CSI data
------------------

### CSI\_BASENAME

Basename of CSI data files

**Default:** -

### CSI\_DT\_OUT

Time step for CSI data output.

**Default:** 86400 s

### CSI\_OBSFILE

Observation data file for CSI analysis.

**Default:** -

### CSI\_OBSMIN

Minimum observation index to trigger detection.

**Default:** 0

### CSI\_MODMIN

Minimum column density to trigger detection \[kg/m\^2\].

**Default:** 0

### CSI\_Z0

Lower altitude of gridded CSI data \[km\].

**Default:** 0

### CSI\_Z1

Upper altitude of gridded CSI data \[km\].

**Default:** 100

### CSI\_NZ

Number of altitudes of gridded CSI data.

**Default:** 1

### CSI\_LON0

Lower longitude of gridded CSI data \[degree\].

**Default:** -180

### CSI\_LON1

Upper longitude of gridded CSI data \[degree\].

**Default:** 180

### CSI\_NX

Number of longitudes of gridded CSI data.

**Default:** 360

### CSI\_LAT0

Lower latitude of gridded CSI data \[degree\].

**Default:** -90

### CSI\_LAT1

Upper latitude of gridded CSI data \[degree\].

**Default:** 90

### CSI\_NY

Number of latitudes of gridded CSI data.

**Default:** 180

Output of ensemble data
-----------------------

Output of grid data
-------------------

The results of the Lagrangian trajectory simulations can be mapped and
stored on a regular grid.

**Example:** See example from repository.

### GRID\_BASENAME

A string defining the basename of the output file.

**Default:** -

### GRID\_GPFILE

String defining the basename for a GNUPLOT data file.

**Default:** -

### GRID\_DT\_OUT

**Default:** 86400 s

### GRID\_SPARSE

**Default:** 0

### GRID\_Z0

Minimum altitude defining the grid box for the data to be stored.

**Default:** 0

### GRID\_Z1

Maximum altitude defining the grid box for the data to be stored.

**Default:** 100

### GRID\_NZ

Number of vertical layers. The data is stored to the mid-point of the
layer.

**Default:** 1

### GRID\_LON0

Minimum longitude defining the grid box for the data to be stored.

**Default:** -180

### GRID\_LON1

Maximum longitude defining the grid box for the data to be stored.

**Default:** 180

### GRID\_NX

Number of longitude grid boxes.

**Default:** 360

### GRID\_LAT0

Minimum latitude defining the grid box for the data to be stored.

**Default:** -90

### GRID\_LAT1

Maximum latitude defining the grid box for the data to be stored.

**Default:** 90

### GRID\_NY

Number of latitude grid boxes.

**Default:** 180

Output of profile data
----------------------

To store profile data from trajectory simulations on a grid as specified
by the following parameters, but only at places where an observation is
present. The time grid is derived from DT\_MOD.

### PROF\_BASENAME

A string defining the basename of the output file.

**Default:** -

### PROF\_OBSFILE

A string giving the name of the input observation file.

**Default:** -

### PROF\_Z0

Altitude range minimum in km.

**Default:** 0

### PROF\_Z1

Altitude range maximum in km.

**Default:** 60

### PROF\_NZ

Number of vertical levels.

**Default:** 60

### PROF\_LON0

Longitude range minimum in degree.

**Default:** -180

### PROF\_LON1

Longitude range maximum in degree.

**Default:** 180

### PROF\_NX

Number of longitude steps.

**Default:** 360

### PROF\_LAT0

Latitude range minimum in degree.

**Default:** -90

### PROF\_LAT1

Latitude range maximum in degree.

**Default:** 90

### PROF\_NY

Number of latitude steps.

**Default:** 180

Output of station data
----------------------

**Example:** .. todo: Reconstruction of a volcanic plume.

### STAT\_BASENAME

A string defining the basename of the output file.

**Default:** -

### STAT\_LON

Longitude of the position to be evaluated.

**Default:** 0

### STAT\_LAT

Latitude of the position to be evaluated.

**Default:** 0

### STAT\_R

Match radius around the location set with STAT\_LON and STAT\_LAT..

**Default**: 50 km
