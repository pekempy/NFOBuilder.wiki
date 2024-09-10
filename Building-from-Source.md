# Building from Source
To build this from souce, simply open the .pro file with [Qt Creator](https://www.qt.io/download-open-source) and you should be able to configure your compiler, then press "Build" at the bottom right.

Windows releases are prepared with [windeployqt](https://doc.qt.io/qt-5/windows-deployment.html) and then bundled into an installer using [innosetup](https://jrsoftware.org/isinfo.php)    
Linux releases are prepared with [linuxdeployqt](https://github.com/probonopd/linuxdeployqt) to provide the AppImage    
MacOS releases are prepared with [macdeployqt](https://doc.qt.io/qt-6/macos-deployment.html)