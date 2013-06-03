These are instructions for setting up a development environment for OpenMeta-Analyst (OpenMeta for short). We include platform-specific advice where relevant. Installation on *nix platforms should be similar to OS X. 

OpenMeta is written in Python & R. For the former, we recommend Python 2.7. For R, we now use R 3.0.1. On Windows, we advise one to install the binary distribution of Python 2.7, which can be retrieved [here](http://www.python.org/getit/windows/).

# Mac #
* Python: Use python installer from http://python.org/download/ for python 2.7
* PyQt: Get an installer from the PyQtX project (complete version): http://sourceforge.net/projects/pyqtx/files
* R: Download mac installer from cran: http://cran.us.r-project.org/
* rpy2: install via pip: pip install rpy2

For making app builds:

* cx_freeze: Download source from http://sourceforge.net/projects/cx-freeze/?source=dlp and follow the instructions in the readme to build and install.

Macports method: 
* Install MacPorts from http://www.macports.org

> port install py27-pyqt4 R py27-pip py27-cx_Freeze

Make sure to set correct python path.... ie
> sudo port select --set python python27

Then, install rpy2 NOT through macports.

> pip-2.7 install rpy2



For Mac, one may want to use the MacPorts version, if only to try and avoid headaches in installing PyQt (more on that next).

##### PyQt #####
PyQt is very nice in many ways, but installing it on OS X can be a pain. We recommend either using [MacPorts](http://www.macports.org/) or following the directions here: [http://chinbilly.blogspot.com/2010/01/building-pyqt4-on-snow-leopard.html](http://chinbilly.blogspot.com/2010/01/building-pyqt4-on-snow-leopard.html).

## Python dependencies

On Ubuntu `sudo apt-get install r-base-core python-rpy2 python-qt4`

### [PyQt4](http://www.riverbankcomputing.co.uk/software/pyqt/download/) 



### POSSIBLY DEPRECATED INSTRUCTIONS Preparing R ###

1) Use Macports if you want your life to be easy:
> $ sudo port install py27-rpy2

This will install R and rpy2 (since rpy2 depends on R)
NOTE: Ran in to segfault problems upon trying from rpy2 import robjects as ro. Solution was to install rpy2 via easy_install instead of through macports.

2) Set the environment variable correctly for Renviron: Add the following in your .profile:
***
'export $R_HOME=/opt/local/lib/R/etc/x86_64'
***
Change the directory to the location of your Renviron file. The above is for if your R installation was installed through MacPorts.
ABOVE NOT NEEDED ANYMORE?

Ignore the following if you installed R with macports:
In order to compile R, gfortran must be installed but the one on CRAN doesn't work for OSX >= 10.7. Use the macports version instead.
R must be compiled with ./configure --enable-shlibs for rpy2 to work 

#### Windows ####
We use PyQt4 for our GUI library. Windows users can just grab the binary ([here](http://www.riverbankcomputing.co.uk/software/pyqt/download/)) and install it.



### [rpy2](http://rpy.sourceforge.net/rpy2.html). 

To talk to R from Python, we use [rpy2](http://rpy.sourceforge.net/rpy2.html). Follow the installation instructions on the website. (Generally one can get by using easy_install rpy2 if [setup_tools](pypi.python.org/pypi/setuptools) are available; though there are sometimes snafus if you have a version of R that wasn't compiled with the correct flags). To make sure it installed correctly, fire up python and try:

> import rpy2

> from rpy2 import robjects as ro

> ro.r("2+2")

You should get 4.

## R dependencies
--
The aim here is to install dependencies sufficient to build and install the openmetar package, which can be found under the R directory in the repo. There is an "install.r" script that should do most of this for you:
> source("install.r")
within R. 

If you'd rather install dependencies manually, openmetar depends on the following packages:
* metafor
* lme4
* igraph
* MCMCpack
* hsroc (SEE NOTE)

Note: The hsroc package used should be the one found in the OpenMetaAnalyst/R directory, not the one from CRAN. The version in OpenMetaAnalyst/R has been modified.

Note: on Ubuntu, mcmcpack and lme4 are also available from APT: `sudo apt-get install r-cran-mcmcpack r-cran-lme4`

### How to Install rpy2 under windows.
1. Install python 2.7
2. get this rpy2 fixed for winows: https://bitbucket.org/breisfeld/rpy2_w32_fix/issue/1/binary-installer-for-win32

NEED pywin32: http://sourceforge.net/projects/pywin32/files/pywin32/Build%20218/

http://www.lfd.uci.edu/~gohlke/pythonlibs/    <-- install unofficial rpy2 binary for rpy2 2.3.6

set R_HOME environment variable to: C:\Program Files\R\R-3.0.1

set R_USER to: george or byron or tom or chris or issa

Need http://cran.r-project.org/bin/windows/Rtools/ to build packages
http://www1.appstate.edu/~arnholta/Software/MakingPackagesUnderWindows.pdf