Once a reasonable initial parameter set is found with [synthetic curves](Example-2-Synthetic-Curves), DC iterations can be started. To open the differential corrections window, go to the [DC2015 tab](DC2015-Tab) and press the "Differential Correction" button. This opens a relatively larger window.

![Differential corrections window](images/dc-window.png)

*Differential corrections window.*

## Choosing parameters

In this window, adjustable parameters can be chosen by checking the related boxes in the "KEEP's" tab. The Marquardt multiplier (λ) and vector length reduction parameter values are also defined in this tab.

Under the "DEL's" tab, the user can find the parameter increment values, DEL's, and change them to more proper values.

> **Note:** Common practice is to set DEL increments to 1% of the parameter value. This approach could be adopted in PyWD2015 automatically; however, automatically determined DEL increments prevent the user from conscious control over adjustable parameters. Therefore, PyWD2015 does not set DEL increments automatically. As mentioned by Dr. Robert E. Wilson, users should think of each number (including DEL increments!) and set them to proper values.

## Internal and external iterations

From the upper left part of the window, external and internal iteration numbers can be set. Here, the internal iteration number is the same as the NITER parameter in the DC program. On the other hand, the external iteration number tells the number of times the GUI needs to iterate the DC solution externally. By setting the external iteration to a number larger than 1, it is possible to track the solution progress visually from graphs plotted in the [Solution History](#solution-history) window.

## Running DC

If the user sets both internal and external iteration numbers to 1 and presses the "Run DC" button, PyWD2015 saves all input parameters and observational data into a "dcin.active" file, runs DC with this file, gets the iteration results back from the resulting "dcout.active" file, and shows them in the panel below the KEEP's/DEL's tabs. Note that, during the iteration, the "Run DC" label changes to "Abort (Iteration # of #)".

If this is the first DC run after opening PyWD2015, the plot window will show nothing. Here, the user can choose a data file name from the combo box (just above the plot window). Then, the DC widget will plot observational data from the selected file, together with the computed theoretical model.

## Results tab

![Results tab](images/dc-results.png)

*"Results" tab in the differential corrections window.*

One can notice green colours under the "Output" label in the "Results" tab. The green colour means that the correction is smaller than the standard deviation. If the correction is larger than the standard deviation, numbers are shown in black/white. It is also possible to see fractional radii and their standard errors in this panel.

The lowermost part of the panel shows the mean residual for input values and the predicted mean residual, together with the run time of the last iteration in "seconds" if the iteration takes less than two minutes. If the last iteration took more than two minutes, the run time value would be shown in "minutes".

## Statistical Curve Information tab

![Statistical Curve Information tab](images/dc-statistics.png)

*"Statistical Curve Information" tab in the differential corrections window.*

Switching to the second tab, the user can see auxiliary data properties, which are produced by the DC program. PyWD2015 reads these numbers directly from the dcout file.

## System Information tab

![System Information tab](images/dc-system-information.png)

*"System Information" tab in the differential corrections window.*

The third tab shows detailed information on the system and the components. Note that this tab shows information from the output file of the LC code, thus it is functional only if the "Use LC" box is checked. If the "Use LC" box is not checked, then all values in this tab appear as "None" in black color on a red background. By checking the "Use LC" box and pressing the plot button (or running DC), the user can see these values again.

## Plotting

When plotting data and a model, users can put grids on the plot window by checking the "Enable Grid" box below the plot window. The user can also decide to use the LC program to produce the model, or just use the model data points computed by the DC program.

Checking the "Auto Update" box is useful when the external iteration is set to a number larger than 1. In this case, the plot window is automatically updated after each external iteration, and the user can trace successive iteration results instantly from the plot window. Assume that the user sets the external iteration to 10 and starts the DC run. If the model diverges after the 4th iteration, the user can easily notice that and stop the whole process by clicking the "Abort (Iteration # of #)" button.

The "Pop Plot Window" and "Export Currently Plotted Data" buttons have the same functionalities as described in the [light/velocity curve plotting window](Example-2-Synthetic-Curves#saving-plots-and-data), but here serve for DC-related data.

## Using the results

After a single iteration (external and internal iteration numbers are 1), if output values are desired to be used as new input values for the next iteration, the "Update Inputs" button can be clicked, and the output values of the previous iteration are set as new input values for the next iteration. In this case, values of all related parameters are updated in the corresponding windows ("System" tab, curve properties window, etc.).

> **Note:** The "Update Inputs" button has no undo action.

Pressing the "dcin.active" and "dcout.active" buttons opens the corresponding files of the very latest DC run. After reaching a global solution, the "Export Results" button can be clicked to save iteration results as plain text or as a LaTeX table. Subset buttons are inactive since they have not been adopted yet.

## Solution history

In case of successive iterations (i.e., the external iteration is greater than 1), it is possible to trace the variation of an adjustable parameter and its standard error through these iterations. Clicking "Solution History" in the DC2015 tab opens a new window.

![Solution History window](images/solution-history.png)

*Solution history window with a plotted parameter.*

When the user prepares initial parameters, sets external iterations to, say, 20, and runs DC, PyWD2015 keeps all successive iteration output values in memory. At the end of iterations, the user can open the "Solution History" window, choose an adjustable parameter by a left mouse click, and press the "Plot" button to observe how the parameter value and its standard error change through 20 iterations.

Checking the "Auto" box enables the plot window to be updated automatically after each iteration, so, after 20 iterations, if the user wants to do 10 more iterations, output values of these additional iterations will be added to the plot window automatically, after each iteration is completed.

Although not listed in the "Solution History" window, the mean residual for input values and predicted mean residual values are also plotted inside the plot window (lower panel). These plots help the user to trace the convergence of the model and determine if the model converges to a local or global minimum in solution space. The user can use the "Export All" button to save all data and standard errors into a plain text file. To clear all results, the "Clear" button can be clicked.

> **Note:** After successive iterations, if the user decides to keep any adjustable parameter fixed, or if the user adds a new parameter to the adjustable parameter list and then continues iterations, the contents of the "Solution History" window will be removed from memory. Hence, users should take care of this property.

Next: [Star Positions and Roche Geometry](Example-4-Star-Positions-and-Roche-Geometry)
