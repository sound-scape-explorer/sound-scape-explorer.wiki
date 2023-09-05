## Installing on Windows 10

1. Create an `SSE` folder somewhere on your hard disk
2. Download `Source code.zip` from [here](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest)
3. Extract the zip file in the `SSE` folder
4. Open the extracted application folder
5. Right click on `start-windows-shell-admin.ps1` and select `Run with PowerShell`
6. Go to [chocolatey installation page](https://chocolatey.org/install) and copy the installation command then paste it (with right click) in your augmented shell then press `Enter`.
7. At the end of the installation, enter the command `choco --version` to verify the installation
8. Install python

```powershell
choco install python3 --version=3.8.10 -y
```

9. Install node.js

```powershell
choco install nodejs --version=16.20.0 -y
```

10. Install ffmpeg

```powershell
choco install ffmpeg -y
```

11. Close the shell and reopen (step 5)
12. Install pnpm

```powershell
npm -g i pnpm
```

13. Close the shell window
14. Go to [Microsft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and click on `Download Build Tools`
15. Run the executable and continue with the installation until you get the menu `Installing - Visual Studio Build Tools...`
16. Tick `Desktop development with C++` and press `Install`
17. Once installed, you can close the Visual Studio Build Tools window.
18. From the application folder, Right click on `start-windows-shell.ps1` and `Run with PowerShell`
19. Enter the command `pnpm i`
20. In the new shell, enter the command `pnpm install:processing`. If you have
    no Nvidia GPU, please use the command `pnpm install:processing:cpu`
    instead
21. Run `pnpm install:front`

## Running a campaign on Windows 10

1. Open your `SSE` folder in a file explorer.
2. Go to your desired version of the application then navigate to `examples/campaigns` and copy the folder `new-campaign`
3. Go back to your `SSE` folder and paste your `new-campaign` folder then rename it to whatever you want.
4. Open your campaign folder and edit the excel and yaml files.
5. Go to your application folder and run with right click `start-windows-shell.ps1`
6. Type `pnpm process <space>` then drag and drop your [yaml file] to the shell window then press `Enter`.
7. You should get the processing menu displaying.
8. Once your processing done, you can start audio and front modules with `pnpm audio:front -- Z:\lana-audio`
