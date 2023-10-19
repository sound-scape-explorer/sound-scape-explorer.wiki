# `Audio` & `Front` modules user guide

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

## `audio:front` command

You can serve both `Front` and `Audio` modules at the same time

```bash
pnpm audio:front -- relative/or/absolute/path/to/audio/folder
pnpm audio:front:windows -- Z:\audio_folder_example
```
