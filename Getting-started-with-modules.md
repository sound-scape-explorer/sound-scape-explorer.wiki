# Getting started with modules

This tutorial will guide you through using the 3 modules shipped with SSE.

## Requirements

- System requirements installed.
- SSE modules installed.
- Shell window ready and located at the `sound-scape-explorer-v*` directory.

## `Processing` module

Start with `pnpm process<space>` and drag and drop your `YAML` file to the
shell window then press `Enter`.

Example:

```bash
pnpm process C:/path/to.yaml
```

You will get the menu below.

Use you `arrow` and `Enter` keys to navigate through it.

```bash
👋 Welcome to SoundScape Explorer!

┏━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ File    ┃ Path                                      ┃
┡━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ config  │ relative/or/absolute/path/to/config.xlsx  │
│ storage │ relative/or/absolute/path/to/storage.h5   │
└─────────┴───────────────────────────────────────────┘
? Choose your action  (Use arrow keys)
 ❯ Refresh configuration
   Run extractions and aggregations
   Run reductions
   ---------------
   Run computation UMAPs and mean distances matrix (needed for autocluster)
   Purge computation UMAPs and mean distances matrix
   ---------------
   Run autoclusters
   Run trajectories
   Run digests
   ---------------
   Run all
   Export dataframe as .csv
   Export computation UMAPs as .npy
   Export mean distances matrix as .npy
   Repack storage with `h5repack` (UNIX only)
   ---------------
   Quit
```

## `Audio` and `Front` modules

### `audio` command

Serve `Audio` module on port [5531](http://localhost:5531)

```bash
pnpm audio -- relative/or/absolute/path/to/audio/folder
```

### `front` command

Serve `Front` module on port [5530](http://localhost:5530)

```bash
pnpm front
```

### `audio:front` command

You can serve both `Front` and `Audio` modules at the same time

```bash
pnpm audio:front -- relative/or/absolute/path/to/audio/folder
pnpm audio:front:windows -- Z:\audio_folder_example
```
