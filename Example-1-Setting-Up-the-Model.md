This is the first of four pages with an example of basic usage of PyWD2015. The example is based on modelling light curve and radial velocity data of a semi-detached eclipsing binary system possessing a hot spot on the surface of the primary component. In this system, the secondary component fills its Roche lobe. The light curve data are phase-folded normalized fluxes, while the radial velocity data are phase-folded absolute radial velocities.

## Main tab

Assuming all observational data are ready (see [Observational Data](Observational-Data)), one can start with the main window by filling in the system name and choosing the proper options.

![Filled Main tab](images/example-main-tab.png)

*The filled "Main" tab.*

## Loading observations

Now, by pressing the "Light / Velocity Curves" button, data files can be loaded. Pressing that button opens a new window.

![Load Observations window](images/load-observations.png)

*"Load Observations" window.*

Pressing the "Add" button in this window shows two options. One option is for loading radial velocity data, and the other option is for loading light curve data. Choosing the "Light Curve" option opens a file chooser dialogue. From this dialogue, one can choose a light curve data file. The same process is repeated for radial velocity data, but this time, the "Velocity Curve" option must be chosen. When the mouse pointer is kept on the "Velocity Curve" option, two more options appear. These options are for loading radial velocity data for the primary or the secondary component.

### Curve properties

Choosing the light curve option opens a new dialogue.

![Curve Properties window](images/curve-properties.png)

*Light curve data loading window.*

In this dialogue, each field is filled with proper numbers depending on the bandpass properties of the components. If the bandpass number of a filter can not be remembered, one can press the "List" button and choose the proper band for the corresponding filter of observed data. Then the number in the text box will be updated automatically. In case of loading a wrong file, or if the user wants to load another data file instead of the current one, the user only needs to press the "Pick Again" button to open a file chooser dialogue.

In some cases, the user may forget to add the third column (weight column) to the data file and may load it to PyWD2015. In this kind of case, if all data points have the same weight, then the user can set the third column to 1.0 automatically by pressing the button under the "Weight" label and choosing the "Constant (1.0)" option. Actually, the buttons in this part allow the user to choose different columns from a multi-column data file, which provides flexibility during the input data definition step. The main aim of this feature is to choose proper columns from a multi-column file, which includes observational data only for a given bandpass.

It is strongly recommended to use a separate file for each bandpass and load these files separately to PyWD2015. The reason is explained in [Use separate data files](Caveats-and-Notes#use-separate-data-files).

The user can also plot the defined data immediately by pressing the "Plot" button.

If L2 is not decoupled from T2 (IPB=0 case; note that this can be set from the ["Surface" tab](Input-Tab#surface)), the text box under the "L2" label becomes inactive, its value appears as 1.0, and it can not be edited. This is not a problem since L2 is a non-adjustable parameter in this (IPB=0) case, and PyWD2015 automatically sets it to unity. If L2 is decoupled from T2, then L2 can be edited in this window.

After filling in all fields properly, the window can be closed by pressing the "Accept" button. The same process is applied for loading light curve data in various bandpasses or radial velocity data.

After all observational data is loaded, it is possible to select any data file with a left mouse click on it and plot it by pressing the "Plot" button in the "Load Observations" window. When data loading is finished, the "Load Observations" window can be closed from the upper right corner.

## System tab

Then, the "System" tab is opened and each box is filled with proper numbers.

![Filled System tab](images/example-system-tab.png)

*The filled "System" tab.*

In this tab, one can notice that the dimensionless (Ω) potential of the secondary component (Pot2) can not be edited. This is because the operation mode is set to 5. The number seen in the Pot2 box is directly calculated inside PyWD2015 and corresponds to the inner critical potential value of the system. It also means that one can not adjust Pot2 during DC iterations. The value of Pot2 is kept fixed by PyWD2015, as long as the mass ratio is kept fixed.

## Surface tab

Next, the "Surface" tab is opened and filled with proper numbers and selections, depending on the estimated radiative properties of the components.

![Filled Surface tab](images/example-surface-tab.png)

*The filled "Surface" tab.*

In this example, the boxes under the "Set Fixed" label are checked, which means limb darkening coefficients are not allowed to be computed internally by DC or LC. It also means that limb darkening coefficients can be adopted as adjustable parameters. If these boxes were not checked, then DC or LC would compute limb darkening coefficients internally in each iteration, and it would not be possible to adjust these coefficients during DC iterations, since PyWD2015 would remove them from the adjustable parameter list.

In this example, there are no 3rd body parameters for the system, hence the last tab is skipped.

## Spots

Since the example system has a hot spot on the primary component, a hot spot should be defined on this component. For this purpose, one must press the "Spots" button in the "Main" tab and open the "Configure Spots" window.

![Configure Spots window](images/configure-spots.png)

*"Configure Spots" window.*

One needs to press the "Add Spot" button to add a spot to the surface of the desired component. In this window, a hot spot is defined on the primary component (Star 1).

### Spot labels A and B

Since there is only one spot, the "A" label was chosen for the defined spot. If there were two spots, then the second spot would have the label "B". The DC code can adjust the parameters of at most two star spots in a single iteration. The labels "A" and "B" represent these two adjustable spots in this single iteration.

In case of more than two spots, the user can use the "A" and "B" labels only for two spots at a time. Spots "A" and "B" can be on the same component, or spot "A" and spot "B" can be placed on the primary and the secondary component, respectively. In case of two spots on each component (four spots in total), again, labels "A" and "B" can be used for two spots. The remaining unlabelled spots still appear in the input file (dcin.active) as separate rows and contribute to the synthetic model computation, but can not be adjusted in DC iterations. PyWD2015 prevents users from labelling more than two spots.

### VFA

One can notice that the "Use VFA" box is checked, which means the more recent and precise "Vector Fractional Area (VFA) algorithm" of the DC code will be used. In the era of space photometry, the use of the VFA option is strongly recommended to achieve more precise spot computation.

### Spot aging

The "Spot Aging" box setting is important. If working with phase-folded data (time variable is "Phase"), leave this box unchecked to avoid computation errors. For time-domain modelling (time variable is "Time"), check the "Spot Aging" box only if you want to consider spot evolution. To perform classical spot computation without time evolution, leave the box unchecked.

Next: [Synthetic Curves](Example-2-Synthetic-Curves)
