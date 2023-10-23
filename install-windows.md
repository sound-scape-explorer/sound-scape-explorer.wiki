# Install and update on Windows

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Install requirements](#install-requirements)
- [Install or update SSE](#install-or-update-sse)

## Compatibility

- [x] Windows 10
- [x] Windows 11

## Install requirements

1. Open the start menu with the `Windows` button on your keyboard and type
   `PowerShell` then right-click on the PowerShell icon and
   `Run as Administrator`.
2. Go to [chocolatey installation page](https://chocolatey.org/install) and
   copy the installation command. Then, paste it (with right click) in your
   augmented shell and press `Enter`.
3. At the end of the installation, enter the command `choco --version` to
   verify the installation.
4. Install `Python`:

```powershell
choco install python3 --version=3.10.11 -y
```

> **Note**
>
> If you have a prior version of Python and want to uninstall it. Run the
> following command

```powershell
choco uninstall python3
```

5. Install `Node.js`:

```powershell
choco install nodejs --version=16.20.0 -y
```

6. Install `ffmpeg`, `curl` and `pnpm`:

```powershell
choco install ffmpeg curl pnpm -y
```

7. Close the shell window.
8. Go to [Microsft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and
   click on `Download Build Tools`
9. Run the executable and continue with the installation until you get the
   menu `Installing - Visual Studio Build Tools...`
10. Tick `Desktop development with C++` and press `Install`. The installation
    will take about 6 Gb of data.
11. Once installed, you can close the Visual Studio Build Tools window.

## Install or update SSE

1. Open the [latest release page](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest) in a new tab.
2. Download the latest `Source code (zip)` under _Assets_ from the [latest release page](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest).
3. Scroll to _Assets_.
4. Download the `Source code (zip)` file.
5. Extract the downloaded archive (Extract here).
6. Open the extracted folder `sound-scape-explorer-VERSION`.
7. Double click on `start.bat`. Wait for `venv` creation if needed.
8. Enter command `pnpm i`.
9. Enter command `pnpm install:front`.
10. Enter command `pnpm install:processing:windows`. If you get an `nvidia-*`
    error, please use command `pnpm install:processing:cpu:windows`.
11. Close the shell.
