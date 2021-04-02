Examples
========

atm\_select {#example_atm_select}
-----------

``` {.sourceCode .bash}
#!/bin/bash
atm_select  Raikoke.ctl Raikoke_plume.atm airs_so2.atm
```

A list of global AIRS SO2 measurements stored in *airs\_so2.atm*:

    time altitude longitude latitude quantity_1 quantity_2 ...

To extract data points within a radius of 150 km around the given point
and considering three quantities the control file *Raikoke.ctl* reads:

    SELECT_RLON = 153.25
    SELECT_RLAT = 48.292
    SELECT_R0 = 150
    NQ = 3
    QNT_NAME[0] = m 
    QNT_UNIT[0] = kg
    QNT_NAME[1] = stat
    QNT_UNIT[1] = -
    QNT_NAME[2] = t0
    QNT_UNIT[2] = s
    QNT_FORMAT[2] = %.2f
    MOLMASS = 64.066 
