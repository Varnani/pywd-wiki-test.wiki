After installing PyWD2015, users are advised to take a look at [Caveats and Notes](Caveats-and-Notes) occasionally, where some hints about the proper running of PyWD2015 and solutions to possible issues are provided.

## Single executable file option

PyWD2015 was successfully run on Linux (64 bit) and Windows (Win 7, 8.x, 10; all 64 bit) operating systems. Users who work on Windows systems have a convenient option for using PyWD2015. These users can download a single executable file "pywd2015.exe" and run it directly by double-clicking on it. Note that the Windows executable file is only available for 64-bit systems.

However, PyWD2015 cannot operate without the LC and DC programs, which are the main programs of the Wilson - Devinney code. Users must put these programs and their auxiliary files ("atmcof.dat", "atmcofplanck.dat", "effwvl.dat" and "limcof_bp*" files) in a proper working directory. This directory is used by PyWD2015 during runs of the DC and LC programs.

The single executable file option is not available for Linux systems, since the created binary files usually complain about various reasons and may likely fail to run on different Linux distributions.

When users successfully run the PyWD2015 executable file, it may take a while until the [welcome screen](#welcome-screen) appears, because the executable file extracts all required libraries to a temporary folder and runs PyWD2015 from that folder. When the welcome screen appears, it asks the user to choose the LC and DC programs from the desired working directory. After users select these files, the [main window](Main-Window) of PyWD2015 opens, and users can start to work with PyWD2015.

When users close PyWD2015, all files that were extracted to the temporary folder are removed. This means that if users run PyWD2015 again, the welcome screen will appear again, and users will have to choose the LC and DC programs from the desired working directory again. The same is valid when an unexpected crash and/or termination of PyWD2015 occurs. For that reason, frequent saving of the currently studied PyWD2015 project is strongly recommended.

## Running from the archive

Users who desire to run PyWD2015 from the source code should consider that the installation mainly consists of two steps: downloading the PyWD2015 archive file and installing the required libraries. The main requirements of PyWD2015 are the NumPy, SciPy, Matplotlib and PyQt5 libraries. The Markdown library is needed to read this manual inside PyWD2015.

### Python

Windows users must first install [Python](https://www.python.org/). It is strongly recommended to install the very latest version of Python available for the operating system in use, since older versions may lead to unexpected dll errors when importing Python libraries.

### NumPy, SciPy, Matplotlib and Markdown

The NumPy, SciPy, Matplotlib and Markdown libraries can be installed relatively straightforwardly using Python's "pip" command line utility. Issuing:

```
sudo pip install numpy scipy matplotlib markdown
```

or, on Windows with an elevated command prompt:

```
pip install numpy scipy matplotlib markdown
```

should install these libraries. On Windows, "pip" should be automatically installed alongside Python 2.7.9 or greater. On Linux, one should refer to the package manager of the distribution for installing "pip".

On Debian, users may encounter a "backports.functools_lru_cache" and/or "tkinter" error on a fresh Matplotlib installation under Python 2.x. To fix this, the user can issue:

```
sudo apt install python-backports.functools-lru-cache python-tk
```

### PyQt5

The recent version of PyWD2015 also requires the PyQt5 library. This library does not exist in "pip" for Linux systems, so it must be installed externally. Most Linux distributions have it in their package managers. Below are some examples.

Ubuntu/Debian, for Python 2.7:

```
sudo apt install python-pyqt5
```

Ubuntu/Debian, for Python 3.x:

```
sudo apt install python3-pyqt5
```

For Windows 7 and 8.x, use of "pip" is possible within an elevated command prompt:

```
python -m pip install python-qt5
```

However, for the latest versions of Python, users may have to modify the command as shown below:

```
python -m pip install PyQT5
```

If Windows users encounter a dll import error, an older Python version is likely in use. In this case, it is recommended to uninstall the older version and install a newer version of Python (the latest version available is strongly recommended). After that step, please do not forget to install the NumPy, SciPy, Matplotlib and Markdown libraries as described above.

PyWD2015 has been moderately tested on Windows 11 with no serious problems yet.

### WD files

The files required by the WD code (atmcof.dat, atmcofplanck.dat, effwvl.dat, limb darkening coefficient files, LC and DC executable files) must be placed in a directory, which will be used for LC and DC computations. There should be no limitation on the path and name of this directory. However, since the WD code was written in Fortran, users must be careful that Fortran codes sometimes may not work due to long path names (e.g. /home/user/directory1/directory2/.../.../PyWD2015).

Therefore, the "/home/user/" directory for Linux systems (e.g. /home/user/PyWD2015) and a directory directly under the "C" drive (e.g. C:\\PyWD2015) for Windows systems might be recommended to extract the content of the PyWD2015 directory. PyWD2015 can also be copied to different drives (e.g. the "D" drive, instead of "C").

Another important point is that the user must compile the LC and DC programs with an appropriate Fortran compiler for the corresponding platform and set execution permissions correctly. However, pre-compiled LC and DC binaries are provided for users who do not want to spend time on code compilation.

### Starting PyWD2015

After all WD files are in place and the required libraries and software are installed, enter the PyWD2015 directory and run the program from a terminal by typing:

```
python3 pywd2015.py
```

## Welcome screen

When everything works fine, a welcome screen appears.

![Welcome screen](images/welcome-screen.png)

*Welcome screen.*

In this screen, the paths of the LC and DC executable files must be defined by clicking the "Pick File" buttons. Then, the screen is closed by pressing the "Save" button. After the welcome screen is closed, the [main window](Main-Window) of PyWD2015 opens.
