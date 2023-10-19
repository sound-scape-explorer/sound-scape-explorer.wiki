# Getting started with Windows

## Compatibility

- [x] Windows 10
- [x] Windows 11

## Installing requirements

1. Open the start menu with the `Windows` button on your keyboard and type
   `PowerShell` then right-click on the PowerShell icon and
   `Run as Administrator`.
2. Go to [chocolatey installation page](https://chocolatey.org/install) and
   copy the installation command. Then, paste it (with right click) in your
   augmented shell and press `Enter`.
3. At the end of the installation, enter the command `choco --version` to
   verify the installation.
4. Elevate Windows execution policy:

```powershell
Set-ExecutionPolicy RemoteSigned
```

5. Install `Python`:

```powershell
choco install python3 --version=3.10.13 -y
```

6. Install `Node.js`:

```powershell
choco install nodejs --version=16.20.0 -y
```

7. Install `ffmpeg`, `curl` and `pnpm`:

```powershell
choco install ffmpeg curl pnpm -y
```

8. Close the shell window
9. Go to [Microsft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and
   click on `Download Build Tools`
10. Run the executable and continue with the installation until you get the
    menu `Installing - Visual Studio Build Tools...`
11. Tick `Desktop development with C++` and press `Install`. The installation
    will take about 6 Gb of data.
12. Once installed, you can close the Visual Studio Build Tools window.

## Installing SSE

> **Note**
>
> - If you have warnings about privileges, keep allowing.
> - If you are updating SSE, start from step 2.

1. Create a new folder named `SSE` somewhere on your hard disk.
2. Download the latest `Source code (zip)` under _Assets_ from the [latest release page](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest).
3. Extract the zip file into the freshly created `SSE` folder.
4. Open the extracted folder `sound-scape-explorer-VERSION`.
5. Right click on `start-windows-shell.ps1` and `Run with PowerShell`.
6. Enter the command `pnpm i`.
7. Run `pnpm install:front`.
8. Enter the command `pnpm install:processing`. If you get an `nvidia-*`
   error, please use the command `pnpm install:processing:cpu`.
9. Close the shell.

## Side notes

### Opening a campaign on a new computer

- Verify path to audio folder in the `Excel` file.
- Verify path to your excel file in the `YAML` file.
- Verify path to your storage file in the `YAML` file.

### Updating the application

When using a new version of the application (via new zip file), you will need
to start the [installing SSE](#installing-sse) from step 2.
