# Getting started with Windows

## Compatibility

- [x] Windows 10
- [x] Windows 11

## Installing requirements

1. Search for the `PowerShell` application, right-click and `Run as Administrator`.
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
choco install python3 --version=3.10.10 -y
```

6. Install `Node.js`:

```powershell
choco install nodejs --version=16.20.0 -y
```

7. Install `ffmpeg`:

```powershell
choco install ffmpeg -y
```

8. Install `pnpm`:

```powershell
choco install pnpm -y
```

9. Close the shell window
10. Go to [Microsft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and click on `Download Build Tools`
11. Run the executable and continue with the installation until you get the
    menu `Installing - Visual Studio Build Tools...`
12. Tick `Desktop development with C++` and press `Install`. The installation
    will take about 6 Gb of data.
13. Once installed, you can close the Visual Studio Build Tools window.

## Installing SSE

1. Create an `SSE` folder somewhere on your hard disk.
2. Download `Source code (zip)` from the [latest release page](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest).
3. Extract the zip file into the freshly created `SSE` folder.
4. Open the extracted application folder `sound-scape-explorer-v*`.
5. Right click on `start-windows-shell.ps1` and `Run with PowerShell`.
6. Enter the command `pnpm i`.
7. Run `pnpm install:front`.
8. Enter the command `pnpm install:processing`. If you get an `nvidia-*`
   error, please use the command `pnpm install:processing:cpu`.

## Running a campaign

1. Open the `SSE` folder in a file explorer.
2. Go to your desired application version folder then navigate to
   `examples/campaigns` and copy the folder `new-campaign`
3. Go back to your `SSE` folder and paste your `new-campaign` folder then
   rename it to whatever you want.
4. Open your campaign folder and edit the `Excel` and `YAML` files.
5. Go to your application folder and run with right click
   `start-windows-shell.ps1`
6. Type `pnpm process<space>` then drag and drop your `YAML` file to the shell
   window then press `Enter`.
7. You should get the processing menu displaying.
8. To run a whole campaign, select `Run All` then `Quit` when computations are over.
9. You can now start [Audio](http://localhost:5531) and [Front](http://localhost:5530) modules:

```powershell
pnpm audio:front:windows -- Z:\audio_folder_example
```

## Side notes

### Opening a campaign on a new computer

- Verify path to audio folder in the `Excel` file.
- Verify path to your excel file in the `YAML` file.
- Verify path to your storage file in the `YAML` file.

### Updating the application

When using a new version of the application (via new zip file), you will need
to start the [installing SSE](#installing-sse) from step 2.
