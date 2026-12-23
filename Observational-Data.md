Users only need to prepare simple three-column data files without any formatting restrictions. PyWD2015 automatically reads these files and arranges them with respect to the format required by the DC program. After data files are prepared, they can be [loaded into PyWD2015](Example-1-Setting-Up-the-Model#loading-observations).

| Data | Column 1 | Column 2 | Column 3 |
|---|---|---|---|
| Light curve | Time or phase | Flux or magnitude | Weight |
| Radial velocity | Time or phase | Radial velocity (km/s) | Weight |
| Eclipse times | Eclipse time (JD/HJD/BJD) | Type of eclipse: 1 for primary minimum, 2 for secondary minimum | Weight |

## Radial velocity unit

Please note that, if the user provides radial velocities in absolute values (in km/s), then the "V Unit" box under the ["System" tab](Input-Tab#system) must be set to unity (1.0). If the provided velocities are divided by 100, then the "V Unit" value must be set to 100. Although this is a WD-related property, it is appropriate to stress this tiny but important detail here to avoid weird results in simultaneous light curve and radial velocity curve solutions.

Please also note that, even if input radial velocities are scaled by dividing by, say, 100 ("V Unit" must be set to 100 in this case!), the plot functions of the DC and LC widgets always multiply input velocities by "V Unit", and radial velocities are plotted in absolute km/s units in plot windows. In this case, scaled radial velocities are still used as scaled (divided by 100 in this example) for LC and DC computations. They are only converted to absolute km/s units for plotting purposes, which is done by PyWD2015.

## Number of decimal digits

Although there are no strict formatting restrictions for data files, there are limitations on the number of decimal digits for each quantity in data files. These are defined in the source code of the DC program:

| Quantity | Decimal digits used by DC |
|---|---|
| Time or phase | 5 |
| Flux or magnitude | 6 |
| Weight | 3 |

If the loaded data file includes a time/phase quantity with, say, 8 decimal digits, the DC program only considers the first 5 decimal digits and ignores the remaining decimals. The same applies to the other quantities.

## Scaling small fluxes with XUNIT

Particularly in modelling attempts with absolute fluxes in CGS units (where very small numbers are involved, like 10⁻⁸ or 10⁻⁴), loss of numerical precision is a potential issue. However, this issue can be overcome by using the "XUNIT" multiplier in the [curve properties window](Example-1-Setting-Up-the-Model#curve-properties). "XUNIT" is not a PyWD2015 feature; it is already defined in the DC code. It allows the user to load "scaled" input data to the DC program.

For instance, let the CGS flux of a component in an arbitrary bandpass be measured as 0.000326287. If the user loads this number to the DC program "as it is", DC reads this number as 0.000326 (remember the 6-digit limitation), thus ignoring the last three decimals, which causes loss of precision. If the user multiplies this number by, say, 1000, and loads this number to the DC program, DC reads this number as 0.326287, so there is no loss of precision. However, the user must set "XUNIT" to 0.001 to tell DC that input fluxes are multiplied by 1000. After defining a proper "XUNIT" value, the DC program multiplies input fluxes by the value of "XUNIT", puts scaled input fluxes back to their original scale and carries out computations with true fluxes.

Please also note that an absolute flux solution can be done with light curve data in standardized magnitude units, provided that the "Use CGS" box is checked in the main window. See [Absolute flux solutions](Caveats-and-Notes#absolute-flux-solutions) for further notes.
