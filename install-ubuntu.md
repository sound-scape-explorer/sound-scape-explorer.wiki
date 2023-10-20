# Install and update on Ubuntu

- [Home](https://github.com/sound-scape-explorer/sound-scape-explorer/wiki)
- [Install requirements](#install-requirements)
- [Install or update SSE](#install-or-update-sse)

## Compatibility

- [ ] Ubuntu 20.04
- [x] Ubuntu 22.04

## Install requirements

1. Open a terminal.
2. Install external libraries:

```bash
sudo apt install curl ffmpeg hdf5-tools -y
```

3. Install `Python`:

> **Note**
>
> Press `Enter` when you are prompted to add the apt repository.

```bash
sudo apt install software-properties-common -y && \
sudo add-apt-repository ppa:deadsnakes/ppa && \
sudo apt install python3.10 python3.10-distutils python3.10-dev python3-pip python3.10-venv -y && \
curl -sS https://bootstrap.pypa.io/get-pip.py | python3.10
```

4. Update `.bashrc`:

```bash
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.10 0 && \
echo "alias python=python3.10" >> ~/.bashrc && \
echo "alias pip=pip3" >> ~/.bashrc && \
source ~/.bashrc
```

5. Install `Node.js`:

```bash
sudo apt update && \
sudo apt install -y ca-certificates curl gnupg && \
sudo mkdir -p /etc/apt/keyrings && \
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg && \
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_16.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list && \
sudo apt update && \
sudo apt install nodejs -y
```

6. Install `pnpm`:

```bash
sudo npm -g i pnpm
```

7. Close the terminal.

## Install or update SSE

1. Create an `SSE` folder somewhere on your hard disk.
2. Download `Source code (zip)` from the [latest release page](https://github.com/sound-scape-explorer/sound-scape-explorer/releases/latest).
3. Extract the zip file into the freshly created `SSE` folder.
4. Open the extracted application folder `sound-scape-explorer-VERSION`.
5. Open a terminal and navigate to the `SSE` folder.
   - You can use `cd` command followed by a `<space>` then drag and drop the
     `sound-scape-explorer-VERSION` folder icon from your file explorer to the terminal. Press `Enter` to
     change directory.
6. Enter the command `pnpm i`.
7. Run `pnpm install:front`.
8. Enter the command `pnpm install:processing`. If you get an `nvidia-*`
   error, please use the command `pnpm install:processing:cpu`.
