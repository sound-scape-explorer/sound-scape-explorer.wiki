# Getting started with MacOS

## Compatibility

- [ ] ???

## Installing package manager

Go to [brew.sh](https://brew.sh/) and follow the instructions to install Homebrew.

## Installing requirements

1. Open a terminal.
2. Install external libraries:

```bash
brew install gcc curl ffmpeg python@3.10 node@16 pnpm
```

4. Update `.bashrc`:

```bash
echo "alias python=python3.10" >> ~/.bashrc && \
echo "alias pip=pip3" >> ~/.bashrc && \
source ~/.bashrc
```

## Installing SSE

1. Create an `SSE` folder somewhere on your hard disk.
2. Download `Source code (zip)` from the [latest release page](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest).
3. Extract the zip file into the freshly created `SSE` folder.
4. Open the extracted application folder `sound-scape-explorer-v*`.
5. Open a terminal and navigate to the `SSE` folder.
   - You can use `cd` command followed by a `<space>` then drag and drop the
     `SSE` folder icon from your file explorer to the terminal. Press `Enter` to
     change directory.
6. Enter the command `pnpm i`.
7. Run `pnpm install:front`.
8. Enter the command `pnpm install:processing`. If you get an `nvidia-*`
   error, please use the command `pnpm install:processing:cpu`.

## Running a campaign

1. Open the `SSE` folder in a file explorer.
2. Copy back to your `SSE` folder the `new-campaign` folder located in
   `sound-scape-explorer-v*/examples/campaigns`
3. Rename the `new-campaign` folder to whatever you want. This folder contains two template files.
4. Open your campaign folder and edit the `Excel` and `YAML` files.
5. Open a terminal and navigate to the `SSE` folder.
6. Type `pnpm process<space>` then drag and drop your `YAML` file to the shell
   window then press `Enter`.
7. You can now start the `Processing`, `Audio` and `Front` modules. Open the
   [modules wiki](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki/Getting-started-with-modules).
