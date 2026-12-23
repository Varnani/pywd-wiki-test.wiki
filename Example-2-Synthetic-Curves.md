The next step after [setting up the model](Example-1-Setting-Up-the-Model) is to plot observational data and the model curve together, in order to evaluate the agreement between them. For this purpose, the [LC2015 tab](LC2015-Tab) is used. In this tab, pressing the "Synthetic Light and Velocity Curves" button opens a new window, titled "Plot Synthetic Curves". This window is useful when producing trial models using the LC program and evaluating the agreement with the observational data. It has "Light Curve" and "Velocity Curve" tabs.

## Light curve

![Light curve plotting window](images/synthetic-light-curve.png)

*Light curve plotting window.*

To plot a light curve, the first step is to choose the "Light Curve" tab and click the file name of the desired data (under the "File Name" column, see the upper panel in the window). Then, the desired boxes, which are located at the upper right, should be checked.

Here, if the "Alias Observation with Model" box is checked, then PyWD2015 reads the start, stop and increment values from the [LC2015 tab](LC2015-Tab) and plots both observed and computed data between the start and stop ranges. The user must be careful about which independent variable is chosen (JD or Phase) in the LC2015 tab. Choosing "JD" for phase-folded input data would give weird results in plots.

Depending on user needs, only observed data or only synthetic data can be plotted, too. It is also possible to put grids in the plot window by checking the "Enable Grid" box under the plot window. Finally, pressing the "Plot" button plots the desired data in this window.

### Absolute parameters

The "Light Curve" tab includes a list, which shows absolute parameters of the components computed by the LC code, except the log(L/L☉) and Vrot values of the components.

- **log(L/L☉)** values are internally computed by PyWD2015 via the Stefan-Boltzmann law, by adopting the effective temperature of the Sun as 5780 K.
- **Vrot** values are the equatorial rotation velocities of the components computed by PyWD2015, under the assumption of rotation synchronized to the orbit.

These values are for giving users an idea about the components. Furthermore, the listed numbers will not be reliable in non-simultaneous solutions, because the semi-major axis value can be determined precisely only with simultaneous light and radial velocity solutions. It is recommended to evaluate these values separately for a more precise study.

## Velocity curve

Radial velocity data and the computed synthetic curve for each component are shown together in the "Velocity Curve" tab.

![Radial velocity curve plotting window](images/synthetic-velocity-curve.png)

*Radial velocity curve plotting window.*

## Residuals

One can notice that, for both light curve and radial velocity curve plots, residuals from the model are also plotted in the bottom panels. These residuals are calculated by interpolating the model linearly in the time (or phase) axis. They are included in the plot window only for eye inspection purposes. For correctly calculated residuals, one must run DC (see [Differential Corrections](Example-3-Differential-Corrections)).

Alternatively, set the time (or phase) increment value in the LC2015 tab to a very small value, such as 0.0001, for more precise residual computation via the LC code output. It is also recommended to set coarse or fine grid values (see the ["Surface" tab](Input-Tab#surface)) to higher numbers to suppress numerical noise.

## Changing parameters

Users can easily change bandpass parameters from the upper panel. Single-clicking on L1 or L2, or other values, enables the user to edit these numbers and change them to another value. Changing these numbers also changes the values entered in the [curve properties window](Example-1-Setting-Up-the-Model#curve-properties). Similarly, other parameters of the binary can be changed from the tabs under the "Input" tab. After changing values, pressing the "Plot" button will update the plot. The same steps can be followed for plotting radial velocity data and a model.

## Saving plots and data

The "Pop Plot Window" button opens a separate plot window, which only shows currently plotted data and residuals. Thanks to the Matplotlib library, this window enables users to save publication-quality figures in the desired size and various formats. The "Export Currently Plotted Data" button can be used to save plotted data and residuals to a text file.

The trial and error method can be applied in this window to find a reasonable initial parameter set for the eclipsing binary. Then, DC iterations can be started.

Next: [Differential Corrections](Example-3-Differential-Corrections)
