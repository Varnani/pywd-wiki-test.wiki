After reaching a global solution with [differential corrections](Example-3-Differential-Corrections), users can see star positions in the yz-plane and draw the Roche geometry of the system. For this purpose, the "Star Positions / Roche Lobes" button under the [LC2015 tab](LC2015-Tab) is clicked. This opens a new window, which includes two tabs.

## Single plot

The "Single Plot" tab is used to plot star positions and Roche geometry for a given phase. If the "Critical Roche Potentials" box is not checked and the "Plot" button is pressed, PyWD2015 only draws star positions, which are the output of the LC program with the MPAGE=5 option.

![Star positions](images/star-positions.png)

*Star positions for the selected phase (0.25 in this case).*

If the "Critical Roche Potentials" box is checked and the "Plot" button is pressed, then PyWD2015 fixes the phase to 0.25 automatically, internally computes the inner and outer critical Roche potentials, and draws them together with the components. Here, components are drawn as shaded.

![Roche geometry](images/roche-potentials.png)

*Roche geometry of the system, together with inner and outer critical (dimensionless) potential values.*

## Animation

The "Animation" tab is used to create a nice animation of the system, which shows the positions of components through an orbital cycle. In this tab, it is also possible to draw components for a given phase, instead of creating an animation.

![Animation tab](images/star-positions-animation.png)

*Animation tab.*
