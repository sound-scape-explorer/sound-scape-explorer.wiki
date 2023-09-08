# Getting started with modules

This tutorial will guide you through using the 3 modules shipped with SSE:

| Module       | Description                                                                      |
| ------------ | -------------------------------------------------------------------------------- |
| `Processing` | The actions responsible for processing your audio files.                         |
| `Front`      | The user interface running in the web browser.                                   |
| `Audio`      | The web server to provide audio files in order to play them back in the browser. |

## Requirements

- System requirements installed.
- SSE modules installed.
- Shell window ready and located at the `sound-scape-explorer-v*` directory.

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

### Available commands

- [Refresh configuration](#refresh-configuration-command)
- [Run extractions and aggregations](#run-extractions-and-aggregations-command)
- [Run reductions](#run-reductions-command)
- [Run computation UMAPs and mean distances matrix](#run-computation-umaps-and-mean-distances-matrix-command)
- [Purge computation UMAPs and mean distances matrix](#purge-computation-umaps-and-mean-distances-matrix-command)
- [Run autoclusters](#run-autoclusters-command)
- [Run trajectories](#run-trajectories-command)
- [Run digests](#run-digests-command)
- [Run all](#run-all-command)
- [Export dataframe](#export-dataframe-command)
- [Export computation UMAPs](#export-computation-umaps-command)
- [Export mean distances matrix](#export-mean-distances-matrix-command)
- [Repack storage](#repack-storage-command)
- [Quit](#quit-command)

#### Refresh configuration command

Digest your Excel configuration file and copy all its information inside
your storage file.

> **Note**
>
> You will need to run this again if you change your configuration file.

#### Run extractions and aggregations command

Extract data from your audio files either through neural networks or indicators algorithms.

Take the raw data and aggregate them using your integration settings.

> **Note**
>
> These raw data can optionally be stored with the `persist` option.

#### Run reductions command

Take the aggregated data produced by neural networks and reduce them using your
reducers settings.

#### Run computation UMAPs and mean distances matrix command

Run the necessary data for autoclusters to be performed.

Those data will never be read in the `Front` so you can use the purge command
to remove it from your storage file.

#### Purge computation UMAPs and mean distances matrix command

Remove computation data from your storage file as it will not be consumed by
the `Front`.

#### Run autoclusters command

Automatically attribute numerical clusters (groups) of intervals that are
related together depending on your settings.

These clusters will appear in the `Front` as standard labels.

#### Run trajectories command

Compute the coordinates of the requested trajectories.

#### Run digests command

Take aggregated data and produce derived data using digesters algorithms.

#### Run all command

Run all the commands necessary for a complete campaign.

#### Export dataframe command

Exports all intervals and associated data to a `.csv` file.

#### Export computation UMAPs command

Exports all computation UMAPs to a `.npy` file.

#### Export mean distances matrix command

Exports the mean distances matrix to a `.npy` file.

#### Repack storage command

When you overwrite a lot to your storage file, the space that was occupied
by the deleted dataset is not immediately freed. This is due to how the
HDF5 technology works.

Repacking allows you to create a new file with your data but with the smallest
possible size.

> **Note**
>
> This command is only available on UNIX systems at the moment.
>
> On Debian based distributions, install it with
>
> ```bash
> sudo apt install hdf5-tools
> ```

#### Quit command

When the `Processing` module is running, your storage file is kept open thus
not available to other programs to reading from it.

Use this to properly close and release your storage file.
