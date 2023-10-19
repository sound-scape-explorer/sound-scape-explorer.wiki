# Configuration guide

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Project folder](#project-folder)
- [Excel file](#excel-file)
- [YAML file](#yaml-file)
- [Final steps](#final-steps)

## Project folder

- Create a folder on your system where you will be storing your files.

You will download two files. One Excel and one YAML.

> **Note**
>
> You can also copy the folder `new-campaign` from the `examples/campaigns` folder.

## Excel file

Download the [configuration template](https://github.com/sound-scape-explorer/sound-scape-explorer/raw/main/examples/campaigns/new-campaign/config.xlsx)
and set up your project!

Please refer to the `Help` tab in order to get information about
how to fill this configuration file.

Tabs that you should be editing are colored in **yellow**.

## YAML file

Once your configuration done, you will need to download the [YAML configuration
file](https://github.com/sound-scape-explorer/sound-scape-explorer/raw/main/examples/campaigns/new-campaign/sse.yaml)
and specify both file paths.

## Final steps

Once your configuration file is completed and your YAML file ready, you can
start processing your audio files.

Your audio files will be filtered and processed by neural network
and each second of audio will result in an array of 128 numbers.
These arrays are named **features**.

Each of these features will then be integrated according
to your configuration. This stage is called **aggregation**.

Because each of these features are in very high dimensions, they will finally
be reduced in dimensions through selected reducing algorithms.

> **Note**
>
> `UMAP` reducing algorithm is the most recommended algorithm as
> it is the most used within the community
> and development has been heavily focused on it.

All generated data will be stored inside a `.h5` file.

This file will be fed into the `Front` later on.

Please follow the related instructions depending on the installation
method you chose above.
