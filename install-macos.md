# Installing requirements on macOS

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Compatibility](#compatibility)
- [Install requirements](#install-requirements)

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

5. You can now [install SSE](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki/intalling-or-updating-sse).
