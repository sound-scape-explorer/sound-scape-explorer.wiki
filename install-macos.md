# Installing requirements on macOS

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Compatibility](#compatibility)
- [Install requirements](#install-requirements)

## Compatibility

- [x] macOS 14
- [ ] macOS Ventura 13.2.1
  - Requires [Xcode command line tools](#xcode-command-line-tools)

## Install requirements

`xcode-select --install`

1. Go to [brew.sh](https://brew.sh/) and follow the instructions to install
   Homebrew
2. Open a terminal
3. Install external libraries:

```bash
brew install gcc curl ffmpeg python@3.10 node@16 pnpm
```

4. Update `.bashrc`:

```bash
echo "alias python=python3.10" >> ~/.bashrc && \
echo "alias pip=pip3" >> ~/.bashrc && \
source ~/.bashrc
```

5. You can now [install SSE](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki/install-sse)

## Xcode command line tools

On macOS Ventura, you will need to install Xcode command line tools:

> **Note**
>
> To check if Xcode command line tools are installed, run:
>
> ```bash
> xcode-select -p
> ```

1. Open a terminal
2. Run `xcode-select --install`
3. Continue to [Install requirements](#install-requirements)
