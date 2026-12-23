In this page, some notes and important caveats are given. These may be partly useful for avoiding unwanted mistakes. Some of them can be useful for saving time during analysis.

**Running PyWD2015**

- [Unexpected crashes](#unexpected-crashes)
- [File and folder names](#file-and-folder-names)

**Preparing data**

- [Radial velocities are plotted in km/s](#radial-velocities-are-plotted-in-kms)
- [Absolute flux solutions](#absolute-flux-solutions)
- [Luminosity for standard magnitudes](#luminosity-for-standard-magnitudes)
- [Use separate data files](#use-separate-data-files)

**Parameters**

- [Designated extinction](#designated-extinction)
- [Band # is limited to 9](#band--is-limited-to-9)
- [Third body parameters](#third-body-parameters)

**Plots and DC output**

- [Apsidal motion and phase plots](#apsidal-motion-and-phase-plots)
- [Malformed dcout file](#malformed-dcout-file)
- [Too many adjustable parameters](#too-many-adjustable-parameters)
- [Rescaled plots with CGS fluxes](#rescaled-plots-with-cgs-fluxes)

## Unexpected crashes

If PyWD2015 crashes and terminates unexpectedly, users may suspect a few possible reasons:

- Long path names (or space characters in file/folder names), which prevent the Fortran codes (LC/DC) from running properly.
- Unphysical input values (e.g. an unphysical dimensionless Ω potential value), which crash the LC/DC codes.
- Corrupted LC or DC executables.

All these possibilities may cause an unexpected crash and termination of PyWD2015.

## File and folder names

It is strongly recommended that users not use spaces and/or non-ASCII characters when naming files and folders. For instance, the path

```
C:\Users\user one\Desktop\PyWD2015
```

would very likely cause a problem when running "LC" or "DC" during a PyWD2015 session. The problem is very likely the space between "user" and "one". Instead of this naming, use of "user_one" will solve the issue. Or, alternatively, users may prefer to copy the PyWD2015 folder directly under "C:\\", which will very likely work flawlessly.

This recommendation is also valid for Linux/Unix users. However, Linux/Unix users are probably more familiar with this issue, and they very likely do not use space and/or non-ASCII characters in file/folder naming.

## Radial velocities are plotted in km/s

It is appropriate to stress again that plotted radial velocities in the DC and LC widgets are always shown in absolute units (km/s), even if they are provided as "scaled" (say, divided by 100) in the input files. This is done by multiplying input velocities and computed velocities by the "V Unit" number entered under the "System" tab in the main window. The user must keep in mind that conversion to absolute units is done on-the-fly by PyWD2015, thus there is no modification in the original data files or LC/DC input/output files. However, the user can extract plotted data (which are in absolute km/s units) into a text file, as described in [Saving plots and data](Example-2-Synthetic-Curves#saving-plots-and-data). See also [Radial velocity unit](Observational-Data#radial-velocity-unit).

## Absolute flux solutions

In the absolute flux solution procedure, input light curve data can be in standardized magnitude or in absolute cgs flux units. If the user desires to do an absolute flux solution, the "Use CGS" box in the main window must be checked. Note that an absolute flux solution attempt with normalized flux data will result in unphysical results.

In the absolute flux solution, the user must also keep in mind that the logarithm of the distance (log(d)) can be adjusted, and bandpass luminosities cannot be adjusted. Instead of bandpass luminosities, temperatures of the components can be adjusted, depending on the number of light curves defined in different bandpasses. In non-absolute flux solutions (i.e. the "Use CGS" box is unchecked, thus IFCGS=0), bandpass luminosities are adjustable while the log(d) parameter is not adjustable.

The current version of PyWD2015 applies these restrictions to the DC widget. Therefore, depending on the status of the "Use CGS" box, PyWD2015 locks the check box of the corresponding parameter in the DC widget and removes it from the adjustable parameter list. For further details on the absolute flux solution strategy, please see Wilson (2008) and the documentation of the 2015 version of the WD code.

## Luminosity for standard magnitudes

If the provided light curve data are in actual standard magnitudes, then the user should provide the input bandpass luminosity of the primary component (L1) as multiplied by 4π. For example, if the user somehow estimates the standardized magnitude of the primary component as 8.172 mag (perhaps from total eclipse phases in light curves, if any), then the input bandpass luminosity is computed as

```
L1 = 10^(-0.4 × 8.172) × 4 × π = 0.006767
```

This number can be used as an initial value for the corresponding bandpass luminosity.

## Use separate data files

It is strongly recommended to use separate data files for separate data sets when loading data into PyWD2015. In principle, a user can prepare a single data file with multiple columns (e.g. time, U mag, weight, time, B mag, weight, etc.) and load the same file to PyWD2015 for each separate light curve by choosing proper columns. The [curve properties window](Example-1-Setting-Up-the-Model#curve-properties) allows this strategy.

Although this is technically possible, this way leads to a side effect when printing dcout results in the DC widget. PyWD2015 prints bandpass-dependent DC outputs (e.g. L1, L3) under separate labels, and determines these labels from the name of the loaded data file for the corresponding bandpass. The single-file method therefore puts a single label for the chosen bandpass in the DC widget and prints all bandpass luminosities under the same label. If the user has data in UBV bandpasses defined in a single file, the output of three (UBV) bandpass luminosities is printed by the DC widget under the U label without any separation. In order to avoid this confusion in the modelling of multiple light curves, the usage of separate data files with different names is advised for each light curve.

However, the "column choose" option in the curve properties window is particularly useful to choose proper data columns from a multi-column file for data in a single bandpass (see the long cadence or short cadence data files at the Kepler eclipsing binary catalogue).

## Designated extinction

If the user sets the "Designated Extinction" parameter ("Des. Ex." label in the [DC window](Example-3-Differential-Corrections)) as adjustable (say, for the V bandpass) in magnitude or CGS based modelling, then the DC widget ignores input "AEXTINC" values (entered by the user from the [curve properties window](Example-1-Setting-Up-the-Model#curve-properties)). Instead, DC adopts the entered "Designated Extinction" value for the defined "Band #" number (i.e. bandpass) in the [DC2015 tab](DC2015-Tab) and prints this number to the dcout file. If there are other light curves defined in different bandpasses, extinction values for these light curves are automatically computed by the DC program via relations given in Cardelli et al. (1989), and these numbers are printed in the dcout file.

If the user desires to use the extinction values entered in the curve properties window, then both the "Designated Extinction" and "Band #" values must be set to zero in the DC2015 tab. At the same time, the "Des. Ex." box in the DC window must be unchecked so that DC does not include "Designated Extinction" as an adjustable parameter. In addition, the user must re-enter the original extinction values of each light curve from the curve properties window. This can be done from the [synthetic curve window](Example-2-Synthetic-Curves), too. In this case, the DC program does not automatically compute extinction values, and it only considers user-defined extinction values entered in the curve properties window.

## Band # is limited to 9

The maximum value of the "Band #" number ("LINKEXT" parameter) is 9 in the DC2015 tab. It means that only Strömgren uvby and Johnson UBVRI bandpasses are accepted. This property comes from a formatting rule defined in the source code of the DC program. Actually, DC only relies on these bandpasses in terms of interstellar extinction since extinction relations are more precisely defined for these bandpasses.

Furthermore, if the user works with normalized fluxes (thus, IFCGS=0; the "Use CGS" box is unchecked), PyWD2015 disables the "Designated Extinction" and "Band #" boxes and sets their value to zero. If the user switches to absolute cgs fluxes or magnitudes, then PyWD2015 enables these boxes to edit.

## Third body parameters

If the "Enable third body parameters" box in the ["3rd Body" tab](Input-Tab#3rd-body) is unchecked, then PyWD2015 locks the check boxes of third body parameters in the DC widget and removes them from the adjustable parameter list. In order to unlock these boxes, the "Enable third body parameters" box must be checked, and proper initial values of third body parameters must be entered. Then, PyWD2015 allows adjustment of these parameters.

## Apsidal motion and phase plots

During the modelling of eclipsing binaries that show apsidal motion, the user must be careful during plotting synthetic and observed data in the LC widget. Common practice for plotting observed and synthetic data with respect to the orbital phase is to set start and end phases to 0.0 and 1.0, respectively. This approach ignores the integer cycle number and only considers the orbital phase, which may lead to shifted synthetic curves in the phase axis with respect to the observed one.

However, the user can get a correctly computed model for each observation point in the dcout file (under the "Unweighted Observational Equations" label), which can be plotted in the DC widget by unchecking the "Use LC" box. DC computes "right phases" by considering integer cycle numbers as well.

In such cases, the user should either work with time-based data and make all plots with respect to time (then, the time-based synthetic curve can be transformed to the phase domain by the user) or provide proper start and end phase values, including correct integer numbers.

## Malformed dcout file

During DC runs, if the user encounters the error message shown below, it is very likely that something is wrong with the dcout file, and for that reason, PyWD2015 fails to read the dcout file properly.

![Error message for a malformed dcout file](images/dcout-error.png)

*Error message, which indicates a malformed dcout file.*

In this case, it is recommended to check the dcout file carefully. Sometimes, numbers printed in different columns under the "Unweighted Observational Equations" label in the dcout file might be printed as contiguous (without any space between them), or a number in a column might be followed by "\*" signs. In such cases, the current version of PyWD2015 cannot read the required numbers and columns correctly and prints this error message.

### Getting the curves back

This error also causes the removal of all light and radial velocity curves from the DC widget (although they are still defined inside PyWD2015; this is a Qt5-related issue), thus the user can not choose observed data files from the DC widget any more. Re-loading the current project file can restore the light and velocity curve list in the DC widget, but the user must be careful, since project reloading resets all widgets and plot windows, i.e. everything printed or plotted in widgets disappears.

However, there is a safer way to solve the problem:

1. Go to the "Main" tab and press the "Light / Velocity Curves" button.
2. Select a data file listed in the "Load Observations" window and press the "Edit" button.
3. In the opened window ("Curve Properties"), do not change anything and press the "Accept" button.

Following these steps will reload all data files into the DC widget, and no loss of iteration results will occur. Then, the user should investigate input values and adjustable parameters in order to find the reason which leads to a malformed dcout file.

## Too many adjustable parameters

The DC program prints numbers under the "Unweighted Observational Equations" label in the dcout file as separate columns as long as the number of columns does not exceed 23 under this label. This is because of the format defined in the DC source code for writing output values:

```
147 format(f13.5,22e14.5)
```

If the column number does not exceed 23, then the DC program prints all computed numbers for a given observation as separate columns in a single row. However, if the column number exceeds 23, then the DC program does not print the 24th column in the same row, but it writes the new value to a new line. In this case, computed values for a single observation are printed in two rows; hence, PyWD2015 can not understand that this number belongs to the previous observation, but it interprets that this number belongs to the next observation data point (which actually does not!). Eventually, PyWD2015 may produce weird plots in the DC widget, although the DC code successfully prints correct results into the dcout file.

The column number in question increases as the number of adjustable parameters increases, thus a large number of adjustable parameters may lead to this situation. In time-based solutions, columns start with "time, phase, observed, computed" quantities and end with "residual" data. Ignoring these columns, 18 columns can be printed in a single row, which means 18 adjustable parameters in principle. However, the user must consider that if there are light curve data defined in two different bandpasses, then an adjustable radiative property (e.g. L1 or L3 or a limb darkening coefficient) occupies two columns (one for each bandpass) instead of one.

### Changes in the provided DC program

Since this is related to the writing format mentioned above, a tiny change was made in the source code of the DC program in order to overcome this issue. A similar case is valid for printing numbers under the "Weighted Observational Equations", "Normal Equations" and "Correlation Coefficients" labels in the dcout file. The corresponding format lines in the source code were changed as shown below.

For "Unweighted Observational Equations":

```
147 format(f13.5,22e14.5)   →   147 format(f13.5,40f20.10)
```

For "Normal Equations" and "Correlation Coefficients":

```
37 FORMAT(1X,11F12.7)   →   37 FORMAT(1X,33F12.7)
```

For "Weighted Observational Equations":

```
149 format(20e14.5)   →   149 format(38f20.10)
```

For the unweighted equations, the number of columns was increased from 22 to 40, while decimal numbers were increased from 5 to 10. With this change, the DC program can print 41 columns in total in a single row. An increase in decimal number is required to obtain more precise residuals, especially in the case of modelling light curves obtained from spacecraft (e.g. Kepler, TESS, etc.). Such light curves have unprecedented precision and enable one to investigate sub-millimag variations in light curves.

The DC executable file provided at the PyWD2015 website is compiled from the source code which includes the tiny modifications mentioned above. Users may compile their own binary file from the original source code given in the [original GitHub site](https://github.com/rewilsonufl/ebmodel) of the 2015 version of the Wilson - Devinney code. However, they must keep in mind that the reading/plotting functions defined in the PyWD2015 source code files were designed with respect to the changes mentioned above.

## Rescaled plots with CGS fluxes

In modelling attempts with absolute CGS flux data (where the "Use CGS" box is checked in the main window), the synthetic and observed data plotted in the LC widget are rescaled, thus appear different from the input numbers provided in data files. This is not an issue, since the LC widget multiplies both observation and model data by the "XUNIT" and "CALIB" values defined in the curve properties window.

This multiplication is automatically done by the DC program internally (independently from PyWD2015), thus plotting in the DC widget by unchecking the "Use LC" box shows data correctly scaled by the "XUNIT" and "CALIB" values. In the LC widget, this multiplication is done by PyWD2015 on-the-fly.
