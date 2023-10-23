# `Audio` & `Front` modules user guide

- [ ] TODO: Fix audio hosting problems on Windows when path contains spaces

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [audio:front](#audiofront-command)
- [audio](#audio-command)
- [front](#front-command)

## `audio:front` command

You can serve both `Front` and `Audio` modules at the same time

```bash
# Windows
pnpm audio:front:windows -- Z:\audio_folder_example

# Ubuntu / macOS
pnpm audio:front -- relative/or/absolute/path/to/audio/folder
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
