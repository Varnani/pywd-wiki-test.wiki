If interested, one can also use the "Star Dimensions" widget found on the [LC2015 tab](LC2015-Tab) to generate the fractional radius changes of the system for a whole orbital cycle. This is highly useful for eccentric binaries that are also passing closer to each other during periastron passage.

Simply pressing the "Calculate Component Radii" button runs LC, and the radii changes are computed. Then, one can use the tickers found on the lower part of the widget to show or hide each fractional radius. Each line is colour-coded with its own ticker.

## Circular orbits

![Star dimensions on a circular orbit](images/star-dimensions-circular.png)

*Radii of the components of a binary on a circular orbit.*

One can easily notice that for a binary on a circular orbit, no radius variation happens during an orbital cycle, and the pole, point, side and back radii differ only due to the slightly distorted shapes of the components. Those differences arise from the proximity effect.

## Eccentric orbits

![Star dimensions on an eccentric orbit](images/star-dimensions-eccentric.png)

*Radii of the components of a binary on an eccentric orbit.*

For binaries on eccentric orbits, radius variation over an orbital cycle might be noticeable, especially in the case of close eclipsing binaries with massive and large components. The figure above shows the radius differences of the components of a hypothetical eclipsing binary. This hypothetical binary is composed of components with 2.3 M☉ and 1.7 M☉ masses, and 1.9 R☉ and 1.6 R☉ mean radii, on an eccentric orbit (e = 0.2) with a 1.9 day period.

It must be stressed that it is difficult to obtain a similar graph in the case of a low mass eclipsing binary, even with the same eccentricity and orbital period. For such a low mass binary, since the components would have considerably small sizes, the radius variation over an orbital cycle due to the eccentricity becomes extremely small. In case of such low mass systems, the user may get plots either similar to the circular case, or weird plots where abrupt changes in radii occur at random orbital phases. Such weird plots possibly arise from low grid values (see the ["Surface" tab](Input-Tab#surface)). Low grid values make numerical noise dominant over extremely small radius variation.
