# Running a campaign

- [ ] TODO: Add `sse` cli documentation

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Requirements](#requirements)
- [Windows](#windows)
- [Ubuntu / macOS](#ubuntu-macos)

## Requirements

- System requirements installed.
- SSE modules installed.
- Shell window ready and located at the `sound-scape-explorer-v*` directory.

## Windows

1. Copy the example folder `new-campaign` located in `sound-scape-explorer-VERSION/examples/campaigns`.
2. Rename the folder to whatever you want.
3. Open your campaign folder and edit the `Excel` and `YAML` files.
4. In your `sound-scape-explorer-VERSION` folder, double click on `start.bat`.
5. You can now start the `Processing`, `Audio` and `Front` modules. Open the
   [modules presentation](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki/modules-presentation).

- [ ] TODO: Fix audio hosting problems on Windows when path contains spaces

```powershell
pnpm audio:front:windows -- Z:\audio_folder_example
```

## Ubuntu / macOS

1. Copy the example folder `new-campaign` located in `sound-scape-explorer-VERSION/examples/campaigns`.
2. Rename the folder to whatever you want.
3. Open your campaign folder and edit the `Excel` and `YAML` files.
4. Open a terminal.
5. Type `cd` followed by a `<space>` and the path to the `sound-scape-explorer-VERSION`.
6. Enter command `. venv/bin/activate`.
7. You can now start the `Processing`, `Audio` and `Front` modules. Open the
   [modules presentation](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki/modules-presentation).
