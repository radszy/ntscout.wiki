This guide explains how to compile NTScout for Windows, Linux and Mac.

### Download and install Qt SDK

Go to https://www.qt.io/download-open-source/. I suggest to download the offline version, therefore clck on 'View All Downloads' and choose

* for Windows: Qt 5.4.0 for Windows 32-bit (MinGW 4.9.1, 852 MB)
* for Linux: Qt 5.4.0 for Linux (your CPU architecture)
* for Mac: Qt 5.4.0 for Mac (599 MB) 

When installing, on the components page, you can unselect Qt WebEngine and Qt Extras.

### Get the source code

Option #1: via git - https://help.github.com/articles/fork-a-repo/

Option #2: via github project page - go to https://github.com/rsxee/NTScout, on the right panel click 'Download ZIP' and unzip files

### Compile

Before compiling you need to copy 'icons' folder to _source/ntscout_ or there will be compilation errors.

Open Qt Creator, choose 'Open project', navigate to _ntscout_files/source/ntscout_ and choose _NTScout.pro_.

If the project page shows up, click on 'Configure project'.  
If on the left panel (above green arrow) there's 'Debug', click on it and change to 'Release'.

You should be done now, click on green arrow (CTRL+R), program will be build and run.

If you are getting error "couldn't read country.dat" when trying to login, you'll have to copy _data_ (and _flags_) folder into working directory (by default it's created by QtCreator next to _source/ntscout_ folder, called like _build-NTScout-Desktop..._)

If you want to run it from executable, you'll have to set the directory in similar way as it is in downloadable release package. Executable can be found in working directory. Library files can be found in _QtSDK_files/.../qt_version/.../bin_ (Definitely needed: QtCore QtGui QtWidgets QtNetwork QtXml)

***
If there's something unclear, ask me to improve this guide!