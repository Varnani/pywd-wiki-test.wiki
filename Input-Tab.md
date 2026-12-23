The "Input" tab has four horizontally arranged tabs: [Main](#main), [System](#system), [Surface](#surface), and [3rd Body](#3rd-body).

## Main

![Main tab](images/main-window.png)

*Main tab.*

In this tab, the system name is entered into the corresponding box (next to the "System" label), and the operation mode, independent variable (time or phase), and dependent variable (flux or magnitude) can be chosen. If the flux data is in the cgs unit system, the "Use CGS" box must be checked. Checking the "RV Correction" boxes enables proximity and eclipse corrections for the radial velocity of the corresponding component.

This tab also includes three buttons under the "Data Input" label. These buttons enable the user to define observational data input and cool/hot spots on component stars:

- **Light / Velocity Curves**: see [Loading observations](Example-1-Setting-Up-the-Model#loading-observations)
- **Spots**: see [Spots](Example-1-Setting-Up-the-Model#spots)
- **Eclipse Timings**: see [Eclipse Times and O - C](Eclipse-Times)

## System

![System tab](images/system-tab.png)

*System tab.*

Orbital and physical parameters of the eclipsing binary are entered here. PyWD2015 follows the WD convention in terms of parameter units, except temperatures (T1 and T2), where the user must supply temperatures in absolute values. If the temperature of the primary component is 5 000 K, then T1 must be entered as 5 000. PyWD2015 divides this number by 10 000 and converts it to 0.5 when writing the input file.

Angular units must be entered in radians, except the inclination angle, which must be entered in degrees.

### Conjunction phases

Pressing the "Conjunctions" button, located in the lower right corner of the "System" tab, opens a small window, which gives information on the phase positions of the eclipses, apastron and periastron. The information provided by this window is particularly useful for eclipsing binaries with eccentric orbits.

![Conjunction phases window](images/conjunction-phases.png)

*Conjunction information window.*

## Surface

![Surface tab](images/surface-tab.png)

*Surface tab.*

Radiative properties of the components are defined in this tab. It is quite self-explanatory.

### Limb darkening

Under the "Limb Darkening" header, one must check the boxes under the "Set Fixed" label to use fixed (user-defined) limb darkening coefficients. If these boxes are unchecked, PyWD2015 sets the numbers that represent limb darkening laws to negative values in the LC/DC input files (-1, -2, -3 in the WD convention; linear, logarithmic and square-root laws, respectively). Hence, the LC/DC programs ignore user-defined limb darkening coefficients (if any) and compute them internally during the DC or LC run. In this case, PyWD2015 removes the limb darkening coefficients (x1, x2) from the adjustable parameter list. As a result, the user can not set x1 and x2 as adjustable parameters anymore.

Please note that internal computation of limb darkening coefficients is not valid for bolometric limb darkening coefficients. If bolometric limb darkening coefficients are strictly required (e.g. for computations with the detailed reflection assumption), the user must enter or update these coefficients by hand for each LC and DC run.

## 3rd Body

![3rd Body tab](images/third-body-tab.png)

*Third body tab.*

This tab includes the orbital parameters of the third body. Before entering third body parameters, the user must check the "Enable third body parameters" box. Otherwise, PyWD2015 locks all these boxes and does not allow users to edit them. In this case, LC or DC will run by adopting third body parameters as zero. See also [Third body parameters](Caveats-and-Notes#third-body-parameters) in the caveats.
