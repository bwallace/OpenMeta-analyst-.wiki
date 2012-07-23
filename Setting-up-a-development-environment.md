These are instructions for setting up a development environment for OpenMeta-Analyst (OpenMeta for short). We include platform-specific advice where relevant. Installation on *nix platforms should be similar to OS X. 

OpenMeta is written in Python & R. For the former, we recommend Python 2.7. For R, we now use R 2.15. On Windows, we advise one to install the binary distribution of Python 2.7, which can be retrieved [here](http://www.python.org/getit/windows/). For Mac, one may want to use the MacPorts version, if only to try and avoid headaches in installing PyQt (more on that next).

## Python dependencies
**PyQt4** We use PyQt4 for our GUI library. 

PyQt is very nice in many ways, but installing PyQt4 on Mac can be a pain. We recommend either using [MacPorts](http://www.macports.org/) or following the directions here: [http://chinbilly.blogspot.com/2010/01/building-pyqt4-on-snow-leopard.html](http://chinbilly.blogspot.com/2010/01/building-pyqt4-on-snow-leopard.html). For the former, take the following steps:

1) Install MacPorts from http://www.macports.org
2) Open a terminal window and execute:
> $ sudo port install py27-pyqt4

## R dependencies
--
