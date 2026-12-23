# PyWD2015-Qt5 User Manual

Ozan Güzel, Orkun Özdarcan

## Introduction

Most researchers who are interested in modelling observational data of eclipsing binaries would know the Wilson - Devinney (WD) eclipsing binary modelling code (Wilson & Devinney, 1971), which has become a standard model for detailed analysis of various types of eclipsing binaries. PyWD2015 is, at its core, a "GUI wrapper" for the WD code, which aims to provide a convenient interface for inputting parameters to the user and running the DC and LC programs (Güzel & Özdarcan, 2020).

Along with the use of PyWD2015, users should properly cite the relevant Wilson - Devinney papers. The [Citing](Citing) page lists which paper goes with which feature.

The first version of PyWD2015 was written in Python 2.7, and the Qt4 framework was used with PyQt4 bindings for the interface. Shortly after, serious bug fixes were made, and the GUI part was rewritten in the Qt5 environment with PyQt5 bindings for the interface. Since support for Python 2.x ended, code parts were also rewritten, and now PyWD2015 is Python 3.x compatible. PyWD2015 uses the NumPy and SciPy libraries for numerical calculations, and Matplotlib to display plots and graphs and save publication-quality figures.

## Contents

**Getting started**

- [Installation](Installation): the single executable file, running from the archive, and the welcome screen
- [Observational Data](Observational-Data): how to prepare data files

**The interface**

- [Main Window](Main-Window): an overview of the tabs
- [Input Tab](Input-Tab): project settings, system, surface and third body parameters
- [LC2015 Tab](LC2015-Tab): theoretical curves and other LC functions
- [DC2015 Tab](DC2015-Tab): differential corrections
- [Tools Tab](Tools-Tab): potentials, temperatures and time conversion

**Example: modelling a binary**

1. [Setting Up the Model](Example-1-Setting-Up-the-Model)
2. [Synthetic Curves](Example-2-Synthetic-Curves)
3. [Differential Corrections](Example-3-Differential-Corrections)
4. [Star Positions and Roche Geometry](Example-4-Star-Positions-and-Roche-Geometry)

**Additional features**

- [Eclipse Times and O - C](Eclipse-Times)
- [Spectral Line Profiles](Spectral-Line-Profiles)
- [Star Dimensions](Star-Dimensions)
- [Conjunction Times](Conjunction-Times)

**Reference**

- [Caveats and Notes](Caveats-and-Notes): hints about running PyWD2015 properly, and solutions to possible issues
- [Citing PyWD2015 and WD](Citing)
