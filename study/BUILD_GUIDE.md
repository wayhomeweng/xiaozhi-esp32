# 编译、烧录与监控指南

## 环境准备

### 1. 安装 ESP-IDF

推荐使用 EIM（ESP-IDF Manager）安装：

```bash
brew tap espressif/eim
brew install --cask eim-gui
```

打开 EIM，选择安装 ESP-IDF **v5.4 或以上**版本（推荐 v5.5.x）。

### 2. 激活 ESP-IDF 环境

每次打开终端后需要激活环境（路径根据实际安装位置修改）：

```bash
source ~/.espressif/v5.5.3/esp-idf/export.sh
```

可在 `~/.zshrc` 中添加别名简化操作：

```bash
alias get-idf="source ~/.espressif/v5.5.3/esp-idf/export.sh"
```

之后只需输入 `get-idf` 即可激活。

### 3. 验证环境

```bash
idf.py --version
```

## 编译

```bash
cd /path/to/xiaozhi-esp32
idf.py build
```

编译成功后，固件文件位于 `build/` 目录下。

## 烧录

### 方式一：直接烧录（需连接开发板）

```bash
idf.py flash
```

如果提示找不到端口，先查看设备：

```bash
ls /dev/cu.usb*
```

手动指定端口：

```bash
idf.py -p /dev/cu.usbserial-XXXX flash
```

### 方式二：合并固件后分发

将所有固件合并为一个 bin 文件，方便分发给他人烧录：

```bash
esptool.py --chip esp32s3 merge_bin -o build/xiaozhi_full.bin \
  --flash_mode dio --flash_freq 80m --flash_size 16MB \
  0x0 build/bootloader/bootloader.bin \
  0x8000 build/partition_table/partition-table.bin \
  0xd000 build/ota_data_initial.bin \
  0x20000 build/xiaozhi.bin \
  0x800000 build/generated_assets.bin
```

> 注意：烧录地址和文件名以实际 `build/flash_args` 内容为准。

别人收到 `xiaozhi_full.bin` 后，烧录命令：

```bash
esptool.py --chip esp32s3 -b 460800 write_flash 0x0 xiaozhi_full.bin
```

也可以使用 [ESP Web Flash Tool](https://espressif.github.io/esptool-js/) 在浏览器中烧录，无需安装任何开发工具。

## 监控

烧录完成后，查看运行日志：

```bash
idf.py monitor
```

或烧录完直接进入监控：

```bash
idf.py flash monitor
```

按 `Ctrl+]` 退出监视器。如果无效，也可以按 `Ctrl+T` 然后按 `X` 退出。
