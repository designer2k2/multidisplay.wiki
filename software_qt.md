# setup the development environment for the multidisplay-app (mUI) (QtCreator / NokiaSDK)

### pre-compiled installation package also available

Its not necessary to build the mUI yourself if you just want to use it. Pre-compiled packages for windows are available here: [download mUI setup.exe for windows](http://mdforum.designer2k2.at/viewtopic.php?f=15&t=128). Ask me if you need pre-compiled linux packages.

# Qt Development Environment to build the UI

## Windows

 - download Qt-SDK from [(GPL/LGPL version)
 - install Qt SDK into default location C:\QtSDK
 - add C:\QtSDK\mingw\bin to PATH. Attention, mingw has to be in front of WinAVR path because both of them contain gcc binaries!
 - checkout the multidisplay-app source from https://github.com/digifant/multidisplay-app
 - open the multidisplay-app project in QtCreator
 - go to project->run and add *../libs/qextserialport/src/build* to the PATH variable for the run environment
 - if build fails with sth like _/usr/bin/sh: c:/Qt/Qt5.3.2/Tools/mingw482_32/bin/mingw32-make: Invalid argument_ : make sure that no sh.exe is found in the build PATH environment (check project build settings -> PATH)

## Linux

  same as under windows. remember to adjust you ld config !
  you can also use the packages provided by your distribution. 