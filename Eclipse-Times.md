# Eclipse Times and O - C

If eclipse times are available for a system, the "O - C" button under the [LC2015 tab](LC2015-Tab) can be clicked to open an O - C diagram.

> **Note:** Since the O - C concept refers to residuals from a best fitting model, it is also used in other research areas outside of astronomy. A more proper concept is suggested as the eclipse time variation. However, the traditional O - C concept is followed in this manual.

## Loading eclipse times

Eclipse time data must be loaded to PyWD2015 beforehand to construct an O - C diagram. The file format is explained in [Observational Data](Observational-Data). For data loading, one may press the "Eclipse Timings" button under the "Main" tab, and a new window opens.

![Eclipse Timings window](images/eclipse-timings.png)

*Eclipse timings data loading window.*

Clicking the "Load" button opens a file picking dialogue. From this dialogue, the user can choose a data file and load it to PyWD2015. Then all data columns are shown in the "Eclipse Timings" window.

If desired, the "IFTIME" box can be checked. Note that if the "IFTIME" box is not checked, the DC output file will not contain statistical curve information, and the user will not be able to see this information in the [DC widget](Example-3-Differential-Corrections#statistical-curve-information-tab). Therefore, it is strongly recommended to check the "IFTIME" box in the existence of eclipse time data.

"KSD" and "SIGMA" values are set to proper numbers depending on the desired standard deviation apply method and data quality. Particularly, the user must be careful not to leave the "SIGMA" value as zero, because the DC program may return weird values (e.g. "NaN") or crash. When data loading finishes, the user can close the window.

## Computing residuals

The next step is to go to the LC2015 tab and press the "O - C" button. This opens the window shown below.

![Compute O - C window](images/oc-window.png)

*O - C window.*

Pressing the "Compute" button lists input eclipse times, linear residuals from these times, and residuals with dP/dt considered. If desired, the listed data can be saved as a plain text file by pressing the "Export" button.

After that, the user may check the "Linear Residuals" box and see plotted O - C data as filled circles in blue colour.

![Linear residuals](images/oc-linear-residuals.png)

*Linear residuals.*

In case dP/dt is different from zero, the "Residuals with dP/dt" box can be checked. This time, residuals with dP/dt are plotted as filled circles but in red colour.

![Residuals with dP/dt](images/oc-dpdt-residuals.png)

*Residuals with dP/dt, with an assumed value of dP/dt = 2 × 10⁻⁸.*

Both boxes can be checked and both residuals can be plotted at the same time; however, if dP/dt is zero, then both data sets will be identical and appear as overlapped. Please note that, after plotting residuals, if the dP/dt value is updated from the main window ("System" tab), the user must press the "Compute" button again to see the actual (correct) residuals in the plot window.

## Correcting the epoch and the period

It is possible to compute linear corrections to the epoch and the period by fitting a line to the O - C diagram. To compute corrections, the user must check only the "Linear Residuals" box, and the "Residuals with dP/dt" box must be unchecked. Then, by pressing the "Calculate" button in the lower left corner of the window, the user can see the linear fit as a red continuous line overplotted in the plot window, and the corrections in the epoch (ΔT) and the period (ΔP) in the boxes located in the lower left of the window.

![Linear fit to residuals](images/oc-linear-fit.png)

*Computed corrections to the epoch (ΔT) and the period (ΔP), and overplotted linear fit to the "Linear Residuals", with dP/dt = 0.*

It is also possible to apply the ΔT and ΔP corrections to the epoch and the period by pressing the "Update" button. In this case, the epoch and the period values entered in the boxes under the "System" tab will be updated.

> **Note:** After updating values, there is no "undo" action for this, thus the user must proceed carefully.
