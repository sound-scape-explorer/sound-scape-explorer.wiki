# Install and update on macOS

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Install requirements](#install-requirements)
- [Install or update SSE](#install-or-update-sse)

## Compatibility

- [x] macOS 14

## Install requirements

1. Go to [brew.sh](https://brew.sh/) and follow the instructions to install
   Homebrew.
2. Open a terminal.
3. Install external libraries:

```bash
brew install gcc curl ffmpeg python@3.10 node@16 pnpm
```

- [ ] TODO: Test with `venv`

4. Update `.bashrc`:

```bash
echo "alias python=python3.10" >> ~/.bashrc && \
echo "alias pip=pip3" >> ~/.bashrc && \
source ~/.bashrc
```

## Install or update SSE

1. Create a new folder named `SSE` somewhere on your hard disk.
2. Download the latest `Source code (zip)` under _Assets_ from the [latest release page](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest).
3. Extract the zip file into the freshly created `SSE` folder.
4. Open the extracted application folder `sound-scape-explorer-VERSION`.
5. Open a new terminal and navigate to your `SSE` folder.
   - You can use `cd` command followed by a `<space>` then drag and drop the
     `sound-scape-explorer-VERSION` folder icon from your file explorer to the
     terminal. Press `Enter` to change directory.
6. Enter the command `pnpm i`.
7. Enter the command `pnpm install:front`.
8. Enter the command `pnpm install:processing`. If you get an `nvidia-*` error,
   please use the command `pnpm install:processing:cpu`.
9. Close the terminal.
