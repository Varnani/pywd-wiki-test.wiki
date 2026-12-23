# Citing PyWD2015 and the Wilson-Devinney code

If you publish results obtained with PyWD2015, cite the program, the Wilson-Devinney (WD) papers, and the sources of the specific features you used. This page tells you which paper goes with which PyWD2015 setting.

**How to use it:** cite everything in section 1, then go through section 2 tab by tab and add the papers for the settings you used. Section 2 lists only the additional papers, so a setting that isn't there needs nothing beyond section 1. Full references are in section 6.

The "WD manual" column gives the section of *Computing Binary Star Observables* (Wilson & Van Hamme 2016) that credits the paper. The manual is available from the [WD homepage](https://github.com/rewilsonufl/ebmodel). A dash means the manual names no paper, and the suggestion comes from the wider WD literature.

## Contents

- [1. Always cite](#1-always-cite)
  - [Easy to miss: the default settings](#easy-to-miss-the-default-settings)
- [2. Cite if you used it](#2-cite-if-you-used-it)
  - [Input > Main](#input--main)
  - [Input > System](#input--system)
  - [Input > Surface](#input--surface)
  - [Light / Velocity Curves window](#light--velocity-curves-window)
  - [Spots window](#spots-window)
  - [LC2015](#lc2015)
  - [DC2015](#dc2015)
  - [Tools > Temperature Estimation](#tools--temperature-estimation)
- [3. Photometric bands](#3-photometric-bands)
- [4. Flux calibrations (CALIB)](#4-flux-calibrations-calib)
- [5. Example](#5-example)
- [6. References](#6-references)

## 1. Always cite

| Paper | Covers |
|---|---|
| [Güzel & Özdarcan (2020)](https://ui.adsabs.harvard.edu/abs/2020CoSka..50..535G/abstract) | PyWD2015 |
| [Wilson & Devinney (1971)](https://ui.adsabs.harvard.edu/abs/1971ApJ...166..605W/abstract) | The original WD model and differential corrections |
| [Wilson (1979)](https://ui.adsabs.harvard.edu/abs/1979ApJ...234.1054W/abstract) | Eccentric orbits, F1 and F2, operation modes, simultaneous light and velocity solutions |
| [Wilson (1990)](https://ui.adsabs.harvard.edu/abs/1990ApJ...356..613W/abstract) | Detailed reflection computation |
| [Van Hamme & Wilson (2003)](https://ui.adsabs.harvard.edu/abs/2003ASPC..298..323V/abstract) | Radiation in photometric bands, for both Local Emission options |
| [Van Hamme & Wilson (2007)](https://ui.adsabs.harvard.edu/abs/2007ApJ...661.1129V/abstract) | Third-body parameters, dω/dt |
| [Wilson (2008)](https://ui.adsabs.harvard.edu/abs/2008ApJ...672..575W/abstract) | Use CGS, Log(distance), solving for extinction, Sp. Temp. conversion |
| [Wilson (2012)](https://ui.adsabs.harvard.edu/abs/2012AJ....144...73W/abstract) | "VFA" spots, spot aging, time smearing (Gaussian abs.) |
| [Wilson & Van Hamme (2014)](https://ui.adsabs.harvard.edu/abs/2014ApJ...780..151W/abstract) | Eclipse timings, O - C, weights computed by DC (KSD 1 or 2) |

### Easy to miss: the default settings

These are active in a new project unless you change them:

| Default | Cite |
|---|---|
| Local Emission set to "Stellar Atmosphere" | Kurucz (1993) |
| Limb darkening computed by WD ("Set Fixed" unticked) | Van Hamme (1993) |
| Gravity Brightening 0.32 | Lucy (1967) |
| Albedo 0.5 | Rucinski (1969) |
| Derivative Type "Symmetrical" | Wilson & Biermann (1976) |
| Marquardt λ of 1.0E-5 | Levenberg (1944); Marquardt (1963) |

## 2. Cite if you used it

### Input > Main

| Setting | Cite | WD manual |
|---|---|---|
| Mode 1 (overcontact, one common envelope) | Wilson & Devinney (1973) | – |
| Mode 3 (overcontact, T2 free) | Wilson & Biermann (1976) | – |
| Use CGS, with Log(distance) | Wilson, Van Hamme & Terrell (2010) | §17.1 |
| Use CGS, solving for both T1 and T2 | Wilson (2007) | §17.1 |
| Use CGS, with the distance fixed at a known value | Wilson et al. (2009) | §17.1 |
| RV Correction, Star 1 or Star 2 | Wilson & Sofia (1976) | – |

### Input > System

| Setting | Cite | WD manual |
|---|---|---|
| T0, P or dP/dt adjusted from light and velocity curves | Wilson (2005) | §10.5 |

### Input > Surface

| Setting | Cite | WD manual |
|---|---|---|
| Local Emission: Stellar Atmosphere | Kurucz (1993) | §15 |
| Gravity Brightening 1.0 (radiative envelope) | von Zeipel (1924) | – |
| Gravity Brightening about 0.32 (convective envelope) | Lucy (1967) | – |
| Albedo 0.5 (convective envelope) | Rucinski (1969) | – |
| Limb Darkening: Logarithmic | Klinglesmith & Sobieski (1970) | §10.1 |
| Limb Darkening: Square Root | Diaz-Cordovés & Giménez (1992) | §10.1 |
| "Set Fixed" unticked | Van Hamme (1993) | §10.4 |
| "Set Fixed" ticked | The table your X and Y values came from | – |
| XBOL and YBOL, with detailed reflection | The table your values came from | §10.1 |
| Decouple L2 from T1 and T2 | Van Hamme & Wilson (1986) | §12.1 |

### Light / Velocity Curves window

| Setting | Cite | WD manual |
|---|---|---|
| Band ID | The response-curve paper in section 3 | §15.1 |
| CALIB | The paper your calibration value came from (section 4) | Table 3 |
| AEXTINC | The source of your extinction value | – |

### Spots window

| Setting | Cite | WD manual |
|---|---|---|
| "VFA" unticked (older spot model), with spot parameters adjusted | Kang & Wilson (1989) | – |

With "VFA" ticked (the default), no additional paper is needed: section 1 already covers it.

### LC2015

| Setting | Cite | WD manual |
|---|---|---|
| Spectral Line Profiles | Wilson & Van Hamme (2016), §8 | – |

### DC2015

| Setting | Cite | WD manual |
|---|---|---|
| Band # above 0, with Designated Extinction | **Cardelli, Clayton & Mathis (1989)** | §12.3 |
| Derivative Type: Symmetrical | Wilson & Biermann (1976) | §12.3 |
| Marquardt λ above 0 | Levenberg (1944); Marquardt (1963) | §13.2 |
| Vector Length Reduction below 1 | Wilson (2006) | §13.3 |
| Alternating between subsets of parameters in successive runs (Method of Multiple Subsets) | Wilson & Biermann (1976) | §13.1 |

**About extinction.** When Band # is above 0, DC ignores the AEXTINC values of your curves. It takes the Designated Extinction for that band and scales it to your other bands with the Cardelli et al. relations, using R_V = 3.1. State that R_V value in your paper. When Band # is 0, no scaling takes place, so cite the source of your AEXTINC values instead of Cardelli et al.

### Tools > Temperature Estimation

Cite the calibration whose temperature you adopted:

| Calibration | Color |
|---|---|
| Drilling & Landolt (2000), Flower (1996), Gray (2005), Popper (1980) | B - V |
| Tokunaga (2000) | V - K, J - H, H - K |

PyWD2015 evaluates these as polynomials, so also mention that the temperature was calculated with PyWD2015.

## 3. Photometric bands

| Band in PyWD2015 | ID | Cite |
|---|---|---|
| Stromgren | 1–4 | Crawford & Barnes (1970) |
| Johnson U | 5 | Buser (1978) |
| Johnson B, V | 6–7 | Ažusienis & Straižys (1969) |
| Johnson R, I, J, K, L, M, N | 8–14 | Johnson (1965) |
| Cousins | 15–16 | Bessell (1983) |
| Bessell | 17–22 | Bessell (1990) |
| Tycho, Hipparcos | 23–25 | Bessell (2000) |
| KEPLER | 26 | Koch et al. (2010); Van Cleve (2005) |
| COROT | 27–28 | Cautain et al. (2006) |
| Geneva | 29–35 | Rufener & Nicolet (1988) |
| Vilnius | 36–42 | Straižys & Zdanavičius (1965) |
| Milone iz, iJ, iH, iK | 43–46 | Milone & Young (2008) |
| YMS94 | 47–55 | Young, Milone & Stagg (1994); Milone & Young (2005) |
| Sloan DSS | 56–60 | Fukugita et al. (1996) |
| HST STIS | 61–75 | Baum et al. (1996) |
| 2MASS | 76–78 | Cohen, Wheaton & Megeath (2003) |
| SWASP | 79 | Pollacco et al. (2006) |
| MOST | 80 | Walker et al. (2003) |
| Gaia G (2006) | 81 | Jordi et al. (2006) |
| Gaia G (2010), Gbp, Grp, Grvs | 82–85 | Jordi et al. (2010) |
| Milone 230 to 330 | 86–91 | Kallrath et al. (1998) |
| Ca II triplet | 92 | Wilson & Van Hamme (2016) |
| WIRE V+R | 93 | Bruntt et al. (2006); Wilson & Van Hamme (2016) |
| Lunar Ultraviolet Telescope | 94 | Cao et al. (2011) |
| TESS | 95 | Ricker et al. (2015); this band is newer than the WD manual |

**TESS and LUT with extinction.** This doesn't affect normalized fluxes, because PyWD2015 disables Band # for them. If you fit TESS or LUT data as magnitudes or in CGS units, keep Band # at 0 and enter AEXTINC for each curve, because DC scales extinction for bands 1 to 93 only.

## 4. Flux calibrations (CALIB)

Several bands have more than one published value. Cite the paper whose number you entered. The values are in Table 3 of the WD manual.

| System | Published values |
|---|---|
| Stromgren | Fabregat & Reig (1996); Wilson, Van Hamme & Terrell (2010) |
| Johnson U, B, V | Johnson (1965, 1966); Bessell (1979); Bessell, Castelli & Plez (1998); Wilson, Van Hamme & Terrell (2010) |
| Johnson R, I | Johnson (1965, 1966); Wilson, Van Hamme & Terrell (2010) |
| Johnson J, L | Johnson (1965, 1966); Bessell, Castelli & Plez (1998) |
| Johnson K | Johnson (1965, 1966); Bessell (1979); Bessell, Castelli & Plez (1998) |
| Johnson M, N | Johnson (1965, 1966) |
| Cousins | Bessell (1979); Bessell, Castelli & Plez (1998) |
| Geneva | Rufener & Nicolet (1988) |
| 2MASS | Cohen, Wheaton & Megeath (2003) |

## 5. Example

A semi-detached binary, solved with these data and settings:

- **Data:** Johnson B and V light curves, and radial velocities
- **Operation Mode:** Mode 5
- **Use CGS:** ticked, with log(d) adjusted
- **CALIB:** values from Wilson, Van Hamme & Terrell (2010)
- **Local Emission:** Stellar Atmosphere
- **Limb Darkening:** Logarithmic, with "Set Fixed" unticked
- **Gravity Brightening and Albedo, Star 2:** 0.32 and 0.5
- **Band #:** 7 (Johnson V), with a Designated Extinction

The text in the paper could then read:

> The light and radial velocity curves were solved simultaneously with PyWD2015 (Güzel & Özdarcan 2020), a graphical interface to the 2015 version of the Wilson-Devinney code (Wilson & Devinney 1971; Wilson 1979, 1990, 2008, 2012; Van Hamme & Wilson 2003, 2007; Wilson & Van Hamme 2014). We used mode 5, with Kurucz (1993) stellar atmospheres. We adopted a logarithmic limb-darkening law (Klinglesmith & Sobieski 1970) with coefficients from Van Hamme (1993), and set the gravity brightening and albedo of the convective secondary to 0.32 (Lucy 1967) and 0.5 (Rucinski 1969). Distance was a solution parameter (Wilson 2008), based on the flux calibrations of Wilson, Van Hamme & Terrell (2010). The V-band extinction was scaled to B with the relations of Cardelli, Clayton & Mathis (1989) for R_V = 3.1.

## 6. References

- Ažusienis, A., & Straižys, V. 1969, Sov. Astron., 13, 316
- Baum, S., et al. 1996, STIS Instrument Handbook, Version 1.0 (Baltimore: STScI)
- Bessell, M. S. 1979, PASP, 91, 589
- Bessell, M. S. 1983, PASP, 95, 480
- Bessell, M. S. 1990, PASP, 102, 1181
- Bessell, M. S. 2000, PASP, 112, 961
- Bessell, M. S., Castelli, F., & Plez, B. 1998, A&A, 333, 231
- Bruntt, H., Southworth, J., Torres, G., et al. 2006, A&A, 456, 651
- Buser, R. 1978, A&A, 62, 411
- Cao, L., Ruan, P., Cai, H., et al. 2011, Science China: Physics, Mechanics & Astronomy, 54, 558
- Cardelli, J. A., Clayton, G. C., & Mathis, J. S. 1989, ApJ, 345, 245
- Cautain, R., et al. 2006, Bilan de transmission de l'instrument COROT, COR-30000-NT-870-LAM
- Cohen, M., Wheaton, Wm. A., & Megeath, S. T. 2003, AJ, 126, 1090
- Crawford, D. L., & Barnes, J. V. 1970, AJ, 75, 978
- Diaz-Cordovés, J., & Giménez, A. 1992, A&A, 259, 227
- Drilling, J. S., & Landolt, A. U. 2000, in Allen's Astrophysical Quantities, 4th ed., ed. A. N. Cox (New York: Springer), 381
- Fabregat, J., & Reig, P. 1996, PASP, 108, 90
- Flower, P. J. 1996, ApJ, 469, 355
- Fukugita, M., Ichikawa, T., Gunn, J. E., et al. 1996, AJ, 111, 1748
- Gray, D. F. 2005, The Observation and Analysis of Stellar Photospheres, 3rd ed. (Cambridge: Cambridge Univ. Press)
- Güzel, O., & Özdarcan, O. 2020, Contrib. Astron. Obs. Skalnaté Pleso, 50, 535
- Johnson, H. L. 1965, ApJ, 141, 923
- Johnson, H. L. 1966, ARA&A, 4, 193
- Jordi, C., et al. 2006, MNRAS, 367, 290
- Jordi, C., et al. 2010, A&A, 523, A48
- Kallrath, J., Milone, E. F., Terrell, D., & Young, A. T. 1998, ApJ, 508, 308
- Kang, Y. W., & Wilson, R. E. 1989, AJ, 97, 848
- Klinglesmith, D. A., & Sobieski, S. 1970, AJ, 75, 175
- Koch, D. G., et al. 2010, ApJ, 713, L79
- Kurucz, R. L. 1993, in Light Curve Modeling of Eclipsing Binary Stars, ed. E. F. Milone (New York: Springer), 93
- Levenberg, K. 1944, Quart. J. Appl. Math., 2, 164
- Lucy, L. B. 1967, Z. Astrophys., 65, 89
- Marquardt, D. W. 1963, J. Soc. Indust. Appl. Math., 11, 431
- Milone, E. F., & Young, A. T. 2005, PASP, 117, 485
- Milone, E. F., & Young, A. T. 2008, JAAVSO, 36, 110
- Pollacco, D. L., et al. 2006, PASP, 118, 1407
- Popper, D. M. 1980, ARA&A, 18, 115
- Ricker, G. R., et al. 2015, J. Astron. Telesc. Instrum. Syst., 1, 014003
- Rucinski, S. M. 1969, Acta Astron., 19, 245
- Rufener, F., & Nicolet, B. 1988, A&A, 206, 357
- Straižys, V., & Zdanavičius, K. 1965, Bull. Vilnius Obs., 14, 1
- Tokunaga, A. T. 2000, in Allen's Astrophysical Quantities, 4th ed., ed. A. N. Cox (New York: Springer), 143
- Van Cleve, J. 2005, Kepler Instrument Handbook
- Van Hamme, W. 1993, AJ, 106, 2096
- Van Hamme, W., & Wilson, R. E. 1986, AJ, 92, 1168
- Van Hamme, W., & Wilson, R. E. 2003, in ASP Conf. Ser. 298, GAIA Spectroscopy, Science and Technology, ed. U. Munari (San Francisco: ASP), 323
- Van Hamme, W., & Wilson, R. E. 2007, ApJ, 661, 1129
- von Zeipel, H. 1924, MNRAS, 84, 665, 684, 702
- Walker, G., et al. 2003, PASP, 115, 1023
- Wilson, R. E. 1979, ApJ, 234, 1054
- Wilson, R. E. 1990, ApJ, 356, 613
- Wilson, R. E. 2005, Ap&SS, 296, 197
- Wilson, R. E. 2006, in ASP Conf. Ser. 349, Astrophysics of Variable Stars, ed. C. Sterken & C. Aerts (San Francisco: ASP), 71
- Wilson, R. E. 2007, in ASP Conf. Ser. 362, The Seventh Pacific Rim Conference on Stellar Astrophysics, ed. Y. W. Kang et al. (San Francisco: ASP), 3
- Wilson, R. E. 2008, ApJ, 672, 575
- Wilson, R. E. 2012, AJ, 144, 73
- Wilson, R. E., & Biermann, P. 1976, A&A, 48, 349
- Wilson, R. E., & Devinney, E. J. 1971, ApJ, 166, 605
- Wilson, R. E., & Devinney, E. J. 1973, ApJ, 182, 539
- Wilson, R. E., & Sofia, S. 1976, ApJ, 203, 182
- Wilson, R. E., & Van Hamme, W. 2014, ApJ, 780, 151
- Wilson, R. E., & Van Hamme, W. 2016, Computing Binary Star Observables, revision of May 2016
- Wilson, R. E., Chochol, D., Komzik, R., et al. 2009, ApJ, 702, 403
- Wilson, R. E., Van Hamme, W., & Terrell, D. 2010, ApJ, 723, 1469
- Young, A. T., Milone, E. F., & Stagg, C. R. 1994, A&AS, 105, 259
