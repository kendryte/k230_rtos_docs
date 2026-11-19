# Firmware Compilation Guide

## Overview

The K230 RTOS SDK is a multi-repository integrated development suite managed by repo, including core components such as U-Boot, OpenSBI, RT-Smart, and MPP. This document provides two build methods:

- **Build using Docker** (recommended): No need to install any build dependencies; one command completes the build
- **Native build directly**: Manually set up the environment on Ubuntu 20.04

## Build Using Docker (Recommended)

Use the pre-configured [k230-builder](https://github.com/huangzhenming/k230-builder) image, which includes the download tool for the required toolchain, repo, genimage, and all build dependencies. The only prerequisite is to install Docker.

### Prerequisites

- **Install Docker**

  Please refer to the [Docker official documentation](https://docs.docker.com/engine/install/) to install Docker suitable for your operating system.

  - For **Windows** users, it is recommended to use WSL (Windows Subsystem for Linux) and install Docker in WSL, or use Docker Desktop with the WSL 2 backend enabled.
  - After installation,**Make sure.** Execute the following command to add the current user to the `docker` user group to avoid using `sudo` for each `docker` command (otherwise, subsequent compilation may be wrong due to permission problems):

    ```bash
    sudo usermod -aG docker $USER
    newgrp docker   # 或直接重新登录终端
    ```

- **Configure Gitee SSH Key** (required for code download)
  Register an account on [Gitee](https://gitee.com) and [add the SSH public key](https://gitee.com/profile/sshkeys).

- **Configure Git User Information**

  ```bash
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
  ```

### Install the k230 Command

```bash
curl -fsSL https://www.kendryte.com/misc/install.sh | bash
source ~/.bashrc
```

After installation, run `k230 pull` to pull the Docker image (the first time depends on the network, approximately 1GB+).

### Quick Start

```bash
# 1) 创建工作目录
mkdir -p ~/rtos_k230 && cd ~/rtos_k230

# 2) 拉取 docker 镜像
k230 pull

# 3) 下载工具链（仅需首次执行一次）
k230 download-toolchains TC1 TC3

# 4) 下载代码（容器内置 repo，自动挂载宿主 SSH 密钥）
k230 repo init -u git@gitee.com:canmv-k230/manifest.git --repo-url=git@gitee.com:canmv-k230/git-repo.git

# 从 GitHub 下载（国际）
# k230 repo init -u https://github.com/canmv-k230/manifest --repo-url=https://github.com/canmv-k230/git-repo.git

k230 repo sync -j$(nproc)

# 5) 选择您所需要的板级配置, 此处以 k230_rtos_01studio_defconfig 举例
k230 make list-def             # 查看所有板级配置
k230 make k230_rtos_01studio_defconfig

# 6) 编译
k230 make

# 7) 查看输出镜像
ls -lh output/k230_rtos_01studio_defconfig/images/
```

### Common Commands

```bash
k230 list-toolchains                  # 查看可用工具链列表
k230 make                             # 编译（增量构建）
k230 make list-def                    # 查看所有板级配置
k230 make menuconfig                  # 交互式配置
k230 bash                             # 进入容器终端
k230 repo sync -j$(nproc)            # 更新代码
k230 pull                             # 更新 k230-builder 镜像
```

### Git and SSH

`k230` automatically mounts the host's `~/.ssh` and `~/.gitconfig` into the container; `repo init` / `git clone` works directly without additional configuration.

---

## Direct Local Compilation

> Docker compilation is recommended. Only refer to the following manual setup process when Docker is unavailable.

### System Requirements

- **Operating System**: Ubuntu 20.04 LTS (x86_64)
- **Memory**: ≥ 2GB
- **Disk**: ≥ 10GB

### Configure APT Sources (Optional, Recommended for Domestic Users)

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources_bak.list
sudo sed -i "s/archive.ubuntu.com/mirrors.tuna.tsinghua.edu.cn/g" /etc/apt/sources.list
sudo sed -i "s/security.ubuntu.com/mirrors.tuna.tsinghua.edu.cn/g" /etc/apt/sources.list
sudo apt update
```

### Install System Dependencies

```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install -y --no-install-recommends \
    sudo vim wget curl git git-lfs openssh-client net-tools sed tzdata expect \
    make cmake binutils build-essential gcc g++ bash patch perl tar cpio unzip \
    file bc bison flex autoconf automake python3 python3-pip python3-dev \
    lib32z1 libncurses5-dev fakeroot pigz tree doxygen gawk pkg-config \
    libssl-dev libc6-dev-i386 libncurses5:i386 libconfuse-dev python-is-python3 scons libyaml-dev mtools
sudo apt clean
```

### Configure Python Environment

```bash
pip3 config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
pip3 install -U pyyaml pycryptodome gmssl jsonschema jinja2
```

### Install the repo Tool

```bash
mkdir -p ~/.bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+rx ~/.bin/repo
echo 'export PATH="$HOME/.bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Download Code and Compile

```bash
mkdir -p ~/rtos_k230 && cd ~/rtos_k230

# 从 Gitee 下载（国内，需 SSH 密钥）
repo init -u git@gitee.com:canmv-k230/manifest.git --repo-url=git@gitee.com:canmv-k230/git-repo.git

# 从 GitHub 下载（国际）
# repo init -u https://github.com/canmv-k230/manifest --repo-url=https://github.com/canmv-k230/git-repo.git

repo sync -j $(nproc)

# 下载工具链（首次一次）
make dl_toolchain

# 选择板级配置并编译
make k230_rtos_01studio_defconfig
time make
```

---

## Building RTOS Image from CanMV defconfig

Some boards only have `k230_canmv_*_defconfig` and do not have a corresponding `k230_rtos_*_defconfig`. You can build a pure RTOS image based on the CanMV defconfig:

```bash
make k230_canmv_xxx_defconfig
make menuconfig
```

In `menuconfig`:

1. Disable `CanMV Components Configuration`
2. Enable `RT-Smart UserSpace Examples Configuration > Enable xxxx examples` as needed
3. To build custom applications, enable the corresponding switch under `Applications Configuration`

After saving, compile:

```bash
make
```

To save as a new defconfig:

```bash
make savedefconfig
# 将生成的配置保存到 configs/，便于团队复用
```

---

## Build Output

The generated firmware images are located in `output/<defconfig>/images/`, common files include:

- `*.img`: SD card burning or command-line burning
- `*.kdimg`: K230BurningTool USB burning or OTA upgrade

---

## Directory Structure

```text
rtos_k230/
├── boards/          # 板级支持包（BSP），电源、引脚、DDR 等配置
├── configs/         # defconfig 配置入口
├── output/          # 编译输出（按 defconfig 分目录）
├── src/
│   ├── applications # 用户自定义应用
│   ├── opensbi/     # OpenSBI（二级引导）
│   ├── rtsmart/     # RT-Smart 内核、驱动、MPP、示例
│   ├── uboot/       # U-Boot
│   └── canmv/       # CanMV 组件
└── tools/           # 构建脚本、kconfig、工具链管理
```

### Key Directories

| Directory | Description |
| --- | --- |
| `output/<defconfig>/images/` | Final flashable images |
| `configs/` | Default configuration templates (all options seen by `make list-def`) |
| `src/rtsmart/examples/` | Official example source code |
| `src/applications/` | User-defined application entry |
| `tools/` | Build infrastructure (`make menuconfig`, `make list-def`, etc.) |

---

## FAQ

### `k230` command not found

Run `source ~/.bashrc` or re-login to the terminal. Verify that `~/.local/bin` is in `$PATH`.

### `repo sync` fails

1. Check your network connection; users in China should use the Gitee repository
2. Retry: `k230 repo sync -j4 --fail-fast`
3. Verify that the Gitee SSH key is configured and the corresponding private key exists under `~/.ssh`

### Toolchain download fails

The toolchains are stored in the Docker Volume `k230_toolchains`. The initial download is large, and you can download in batches when the network is unstable:

```bash
k230 download-toolchains TC1     # 先下 TC1
k230 download-toolchains TC3     # 再下 TC3
```

### Docker permission denied

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

## Next

- [Flash Firmware to Development Board](./how_to_flash.md)
- [Run Sample Programs](./how_to_run_samples.md)
