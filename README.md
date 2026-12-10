NanoVNA - 超微型手持式矢量网络分析仪。
==========================================================

[![GitHub release](http://img.shields.io/github/release/ttrftech/NanoVNA.svg?style=flat)][release]
[![CircleCI](https://circleci.com/gh/ttrftech/NanoVNA.svg?style=shield)](https://circleci.com/gh/ttrftech/NanoVNA)

[release]: https://github.com/ttrftech/NanoVNA/releases

<div align="center">
<img src="/doc/nanovna.jpg" width="480px">
</div>

# 简介

NanoVNA 是一款极其小巧的手持式矢量网络分析仪（VNA）。它自带 LCD 显示屏，内置电池，是一款完全独立运行的便携设备。该项目旨在为爱好者们提供一款实用且有趣的射频小工具。

本代码仓库包含了 NanoVNA 的固件源代码。

## 准备 ARM 交叉编译工具链

**更新说明**: 较新的 GCC 版本即可用于编译 NanoVNA，无需再使用旧版本。

### MacOSX

安装交叉编译工具链和固件更新工具。

    $ brew tap px4/px4
    $ brew install gcc-arm-none-eabi-80
    $ brew install dfu-util

### Linux (ubuntu)

请从[这里](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)下载 ARM 交叉编译工具链。

    $ wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/8-2018q4/gcc-arm-none-eabi-8-2018-q4-major-linux.tar.bz2
    $ sudo tar xfj gcc-arm-none-eabi-8-2018-q4-major-linux.tar.bz2 -C /usr/local
    $ PATH=/usr/local/gcc-arm-none-eabi-8-2018-q4-major/bin:$PATH
    $ sudo apt install -y dfu-util

## 获取源代码

获取源代码及子模块（submodule）。

    $ git clone https://github.com/ttrftech/NanoVNA.git
    $ cd NanoVNA
    $ git submodule update --init --recursive

## 构建

直接在当前目录下执行 make 命令即可。

    $ make

### 使用 Docker 构建固件

使用该 [Docker 镜像](https://hub.docker.com/r/edy555/arm-embedded)，您无需在本地安装 ARM 交叉编译工具链，即可直接构建固件。

    $ cd NanoVNA
    $ docker run -it --rm -v $(PWD):/work edy555/arm-embedded:8.2 make

## 烧录固件

首先，请通过以下方法之一，使设备进入 DFU（Device Firmware Update，设备固件升级）模式：

- 在给设备上电时，使用跳线帽短接 BOOT0 引脚

- 在设备菜单中选择 Config -> DFU（需要设备已刷入较新的固件版本）

然后，通过 USB 接口使用 dfu-util 工具烧录固件。

    $ dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D build/ch.bin

或者，直接执行  make  命令即可。

    $ make flash

## 配套工具

目前有许多优秀的第三方 PC 端配套工具。

* [NanoVNASharp Windows software](https://drive.google.com/drive/folders/1IZEtx2YdqchaTO8Aa9QbhQ8g_Pr5iNhr) by hugen79
* [NanoVNA WebSerial/WebUSB](https://github.com/cho45/NanoVNA-WebUSB-Client) by cho45
* [Android NanoVNA app](https://play.google.com/store/apps/details?id=net.lowreal.nanovnawebapp) by cho45
* [NanoVNASaver](https://github.com/mihtjel/nanovna-saver) by mihtjel
* [TAPR VNAR4](https://groups.io/g/nanovna-users/files/NanoVNA%20PC%20Software/TAPR%20VNA) supports NanoVNA by erikkaashoek
* see [python](/python/README.md) directory to use NanoVNA with Python and Jupyter Notebook.

## Documentation

* [NanoVNA User Guide(ja)](https://cho45.github.io/NanoVNA-manual/) by cho45. [(en:google translate)](https://translate.google.com/translate?sl=ja&tl=en&u=https%3A%2F%2Fcho45.github.io%2FNanoVNA-manual%2F)

## Reference

* [Schematics](/doc/nanovna-sch.pdf)
* [PCB Photo](/doc/nanovna-pcb-photo.jpg)
* [Block Diagram](/doc/nanovna-blockdiagram.png)
* Kit available from https://ttrf.tk/kit/nanovna

## Note

Hardware design material is disclosed to prevent bad quality clone. Please let me know if you would have your own unit.

## Authorized Distributor

* [Nooelec](https://www.nooelec.com/store/nanovna-bundle.html)
* Switch Science(ja) [NanoVNA-H](https://www.switch-science.com/catalog/6405/) [NanoVNA-H4](https://www.switch-science.com/catalog/6406/)

## Credit

* [@edy555](https://github.com/edy555)

### Contributors

* [@hugen79](https://github.com/hugen79)
* [@cho45](https://github.com/cho45)
* [@DiSlord](https://github.com/DiSlord/)
