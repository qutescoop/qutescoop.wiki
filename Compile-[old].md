Changes that are not reflected here yet: 
* This refers to Qt4. We are now using Qt5 (and soon Qt6).
* We are not using the BitRock installer any more (we distribute pure .zip).
* This is the Git repository now. Not the mentioned SVN.

### Building/compiling QuteScoop [old] ###
Compiling is the best way to get the most up-to-date QuteScoop. If there are no binary packages available for your platform, it is the ''only'' way to get it running.

QuteScoop uses the Qt framework which can be downloaded here: https://www.qt.io/download (mind that we are still using Qt4).

You need Qt 4.7 or higher (Qt5 not supported).
The following modules/libraries are used and need to be available to compile: 

* Qt: QtCore, QtGui, QtOpenGl, QtNetwork, QtXml
* OpenGL: libGL, libGLU

QuteScoop (as all Qt software) can be compiled in different ways:

* Use the QtCreator included in the SDK (recommended)
* Use the command line tool "qmake", then compile with "make" (supports various C++ compilers)
* Use any other developper solution that is supported by Qt (MS Visual Studio, ...)

#### Get the source-code ####
The code is in a subversion-repository. Get the URL [here](https://sourceforge.net/p/qutescoop/code/).

The Subversion (SVN) directories mean: ''trunk'' holds the newest development, ''tags'' has major milestones and ''branches'' is used for non-stable development. You will most probably want to get ''trunk''.

#### Build/compile ####

* Release builds will put the binary to the subdirectory "DIST-$PLATFORM". A subsequent "make install" will copy needed data directories AND Qt libraries AND compiler libraries there, too. This is very important if you want to run QuteScoop on a computer that does not have the specific compiler runtime- and/or Qt libraries installed! (See "packaging" below). 
 > qmake-qt4 QuteScoop-$PLATFORM.pro
 > make clean
 > make
 > make install

* Debug builds will be put to the main directory and can instantly be run (without the 'make install' step)
 > qmake-qt4 CONFIG+=debug QuteScoop-$PLATFORM.pro
 > make

##### Compile on Linux #####
For playing around more with Qt (or if you are having issues with the command line), I recommend the QtCreator.

* Open the QuteScoop-unix.pro project file in QtCreator
* Set up a compiling profile under "Projects/QuteScoop"
* Click "run". The resulting binary might only be executable within QtCreator. If you want it stand-alone, see "Packaging" below

###### Example: Ubuntu/Debian (only command line, QtCreator not needed) ######
~~~~~~
sudo apt-get install qt4-dev-tools libglu1-mesa-dev subversion
svn checkout svn://svn.code.sf.net/p/qutescoop/code/trunk QuteScoop
cd QuteScoop
qmake-qt4 QuteScoop-unix.pro
make clean
make
make install
DIST-unix*/QuteScoop
~~~~~~
("make install" gives "File format not recognized"-errors but still works ok on my machine)

##### Compile on Windows #####
I use QtCreator from the Qt SDK which comes shipped with the minGW (minimal GNU for Windows) compiler.

* Open the QuteScoop-win.pro project file in QtCreator
* Set up a compiling profile under "Projects/QuteScoop"
* Click "run". The resulting .exe might only be executable within QtCreator. If you want it stand-alone, see "Packaging" below

##### Compile on Mac #####
* Open the QuteScoop-macx.pro project file in QtCreator
* Set up a compiling profile under "Projects/QuteScoop"
* Click "run". An .app-file is being created. If you want to use it on other computers, see "Packaging" below.

### Packaging/Deploying QuteScoop ###
Packaging means distributing the compiled software to people that do not have the Qt SDK installed. If you are packaging a platform/version of QuteScoop that we do not have downloadable yet, we would be grateful if you let us know so that we can provide it as a download.

The following libraries are normally dynamically linked at run-time and need to be included or well referenced in your package: 

* QtCore, QtGui, QtOpenGl, QtNetwork, QtXml
* your compiler libraries

See "compile" above for information how "make install" can help you there.

We have an Open Source license for the cross platform installer BitRock InstallBuilder Qt http://installbuilder.bitrock.com/. Contact Jonas Eberle if you want to make use of it.

#### For Linux ####
We had debian packages, but stopped building them when we got the installer license. 
"make install" puts QuteScoop, Qt- & compiler-runtime-libraries to DIST-unix[32,64]/. This should be all that is needed to run QuteScoop on a different, generic Linux machine 

#### For Windows ####
When building with dynamically linked Qt libraries (standard), you need to make the libraries available to QuteScoop on the user's computer:

* Get a clean config (simulating the user's config): Either Eliminate the SDK from your system's PATH variable to ensure that QuteScoop does not use them OR (preferred) use a computer that does not have the Qt SDK nor the used compiler installed.
* Copy the required Qt module .dll''s'' (see above) to the program's path. They are found in your Qt SDK installation. Pay attention that there are different versions available within the installation. You can do trial-and-error (Just start QuteScoop and it will moan about missing dependencies), check the system environment's PATH setting in QtCreator's "Project" tab which will give the correct path or use a "show dependencies tool" like http://www.dependencywalker.com/ Dependency Walker.
* Do the same with the compiler's redistribution .dll''s'' (minGW needs mingwm*.dll, lbgccc_s*.dll, MS needs msvc*...)

Some links:

* http://doc.qt.digia.com/stable/deployment-windows.html

#### For Mac ####
Put all needed data files in Qutescoop.app/Content/MacOS/, this is considered to be the application directory. So currently Qutescoop is looking for folders like /data/, /downloaded/ and /screenshots/ in this particular folder (it's gonna be changed in future releases - remark by Jonas: we have changed that now and I have no idea how you would make the application data directory... See [Help]->QuteScoop's data location).
Qt is distributed with a script called "macdeployqt". Use the terminal to change to the build folder where Qutescoop.app is located and run "# macdeployqt Qutescoop.app -dmg". This will produce a DMG file with all needed frameworks in it.
Done.

Some links:

* http://www.wikihow.com/Make-a-DMG-File-on-a-Mac
