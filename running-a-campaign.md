# Running a campaign

- [ ] TODO: Add `sse` cli documentation

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Requirements](#requirements)
- [Windows](#windows)
- [Ubuntu](#ubuntu)
- [macOS](#macos)

## Requirements

- System requirements installed.
- SSE modules installed.
- Shell window ready and located at the `sound-scape-explorer-v*` directory.

## Windows

1. Open the `SSE` folder in a file explorer.
2. Go to `sound-scape-explorer-VERSION` folder then navigate to
   `examples/campaigns` and copy with `CTRL+C` the folder `new-campaign`
3. Go back to your `SSE` folder and paste your `new-campaign` folder then
   rename it to whatever you want.
4. Open your campaign folder and edit the `Excel` and `YAML` files.
   ADD DETAILS
5. Go to your `sound-scape-explorer-VERSION` and run with right click
   `start-windows-shell.ps1`
   Answer YES if execution-policy is warning you that the script might be unsafe
6. Type `pnpm process:windows` followed by a `<space>` then drag and drop your
   `YAML` file to the shell window then press `Enter`.
7. You should get the processing menu displaying.
8. To run a whole campaign, select `Run All` then `Quit` when computations are over.
9. You can now start [Audio](http://localhost:5531) and
   [Front](http://localhost:5530) modules:

```powershell
pnpm audio:front:windows -- Z:\audio_folder_example
```

## Ubuntu

1. Open the `SSE` folder in a file explorer.
2. Copy back to your `SSE` folder the `new-campaign` folder located in
   `sound-scape-explorer-VERSION/examples/campaigns`
3. Rename the `new-campaign` folder to whatever you want. This folder contains two template files.
4. Open your campaign folder and edit the `Excel` and `YAML` files.
5. Open a terminal and navigate to the `SSE` folder.
6. Type `pnpm process<space>` then drag and drop your `YAML` file to the shell
   window then press `Enter`.
7. You can now start the `Processing`, `Audio` and `Front` modules. Open the
   [modules guide](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki/modules-guide).

## macOS

1. Open your `SSE` folder in Finder.
2. Copy back to your `SSE` folder the `new-campaign` folder located in
   `sound-scape-explorer-VERSION/examples/campaigns`
3. Rename the `new-campaign` folder to whatever you want. This folder contains
   two template files.
4. Open your campaign folder and edit the `Excel` and `YAML` files.
5. Open a terminal and navigate to the `sound-scape-explorer-VERSION` folder.
6. Type `pnpm process<space>` then drag and drop your `YAML` file to the shell
   window then press `Enter`.
7. You can now start the `Processing`, `Audio` and `Front` modules. Open the
   [modules guide](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki/modules-guide).
