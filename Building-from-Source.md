# Building from Source

To build from source, follow these steps:

**Open the .pro file** with [Qt Creator](https://www.qt.io/download-open-source).
   - Configure your compiler.
   - Press "Build" at the bottom right.

<details>
<summary>🪟 For Windows releases:</summary>

   - Use [windeployqt](https://doc.qt.io/qt-5/windows-deployment.html) for deployment.
   - Bundle the application into an installer using [Inno Setup](https://jrsoftware.org/isinfo.php) or [NSIS](https://nsis.sourceforge.io/Download)

</details>
<details>
<summary>🐧 For Linux releases:</summary>

   - Use [linuxdeployqt](https://github.com/probonopd/linuxdeployqt) to provide the AppImage.

</details>
<details>
<summary>🍎 For macOS releases:</summary>

   - Use [macdeployqt](https://doc.qt.io/qt-6/macos-deployment.html) for deployment.

</details>