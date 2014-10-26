This guide explains how to compile NTScout for Windows, Linux and Mac.

### Download and install Qt SDK

Go to https://qt-project.org/downloads, we are looking for open source version, choose the online installer (if you know what to select later in options) or click 'Show downloads' and choose:

* for Windows: with MinGW (if you have Visual Studio installed, you can choose the version with VS)
* for Linux: the one that fits your system architecture
* for Mac: there's just one

Of course you choose the version without Android and iOS stuff, this is not needed to compile NTScout. When running installer, leave the default options, don't change anything, unless you know what you are doing.

### Get the source code

Option #1: via git - https://help.github.com/articles/fork-a-repo/

Option #2: via github project page - go to https://github.com/rsxee/NTScout, on the right panel click 'Download ZIP' and unzip files

### Compile

Open Qt Creator, choose 'Open project', navigate to _ntscout_files/source/ntscout_ and choose _NTScout.pro_. If the project page shows up, click on 'Configure project'. If on the left panel (above green arrow) there's 'Debug', click on it and change to 'Release'. You should be done now, click on green arrow (CTRL+R), program will be build and run.

If you want to run it from executable, you'll have to set the directory in similar way as it is in release package. Executable can be found in separate folder (same directory as ntscout & updater folder). Library files can be found in _QtSDK_files/.../qt_verion/.../bin_

***
If there's something unclear, ask me to improve this guide!