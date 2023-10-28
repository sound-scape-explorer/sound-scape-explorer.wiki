# `Audio` & `Front` modules user guide

- [ ] TODO: Fix audio hosting problems on Windows when path contains spaces

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Compatibility](#compatibility)
- [sse_front](#ssefront-command)
- [audio:front](#audiofront-command)
- [audio](#audio-command)
- [front](#front-command)

## Compatibility

While the web app is compatible with most browsers, we experienced random
issues with Firefox on Windows 11 and Safari on macOS Monterey. Thus, we
recommend using Chrome.

## `sse_front` command

> `sse_front` is only available if you have installed the `Processing` module.

This is the quickest command to start both `Audio` and `Front` modules.

On an active `venv` shell window, type the following to start both services
(replace the path to your configuration file by drag and dropping the file
Excel icon into your shell):

```bash
# Windows
sse_front C:\path\to\config.xlsx

# Ubuntu / macOS
sse_front /path/to/config.xlsx
```

After pressing `<Enter>`, both modules will start and your default browser will
open.

## `audio:front` command

You can serve both `Front` and `Audio` modules at the same time

```bash
# Windows
pnpm audio:front:windows Z:\audio_folder_example

# Ubuntu / macOS
pnpm audio:front relative/or/absolute/path/to/audio/folder
```

## `audio` command

Serve `Audio` module on port [5531](http://localhost:5531)

```bash
pnpm audio -- relative/or/absolute/path/to/audio/folder
```

## `front` command

Serve `Front` module on port [5530](http://localhost:5530)

```bash
pnpm front
```
