This guide explains how to compile NTScout for Windows, Linux and Mac.

### Download and install Qt SDK

Go to https://www.qt.io/download-open-source/. I suggest to download the offline version, therefore clck on **View All Downloads** and choose

* for Windows: Qt 5.4.0 for Windows 32-bit (MinGW 4.9.1, 852 MB)
* for Linux: Qt 5.4.0 for Linux (your CPU architecture)
* for Mac: Qt 5.4.0 for Mac (599 MB) 

When installing, on the components page, you can unselect Qt WebEngine and Qt Extras.

### Get the source code

Option #1: via git - https://help.github.com/articles/fork-a-repo/

Option #2: via github project page - go to https://github.com/rsxee/NTScout, on the right panel click **Download ZIP** and unzip files

### Compile

Open Qt Creator, choose **Open project**, and select _NTScout.pro_. (you may open it from file system by clicking _NTScout.pro_ and "open with" _QtCreator_).

1. Configuration page should show up, just click on **Configure project**.  
2. On the left panel (above green arrow) there's **Debug**, click on it and change to **Release**.
3. On the left panel, click on **Projects** (CTRL+5), and in the section **General** uncheck **Shadow build**.

You should be done now, click on green arrow (CTRL+R), program will be build and run.

***
If there's something unclear, ask me to improve this guide!