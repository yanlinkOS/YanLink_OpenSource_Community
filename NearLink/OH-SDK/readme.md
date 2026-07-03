# Obtaining the WS63 OpenHarmony SDK

Please contact our Taobao customer service to obtain the WS63 OpenHarmony SDK. After obtaining the SDK, decompress it in a Linux environment:
```
tar -xvf oh_sdk_XXXXXX.tar.gz
```



# Preparations
1. Download and install Ubuntu 18.04 or Ubuntu 20.04 using the [Huawei Cloud Mirror](http://repo.huaweicloud.com/ubuntu-releases/), Ubuntu 20.04 is recommended;
2. After Ubuntu installation, change the apt source to a domestic mirror to improve download speed;
3. After Ubuntu installation, change the pip source to a domestic mirror to improve download speed.




# Installing Libraries and Tool Sets

1. Use the following apt-get command to install the required libraries and tools: 

```
sudo apt-get update && sudo apt-get install cmake binutils binutils-dev git git-lfs gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib gcc-arm-linux-gnueabi libc6-dev-i386 libc6-dev-amd64 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z1-dev ccache libgl1-mesa-dev libxml2-utils xsltproc unzip m4 bc gnutls-bin python3.8 python3-pip ruby genext2fs device-tree-compiler make libffi-dev e2fsprogs pkg-config perl openssl libssl-dev libelf-dev libdwarf-dev u-boot-tools mtd-utils cpio doxygen liblz4-tool openjdk-8-jre gcc g++ texinfo dosfstools mtools default-jre default-jdk libncurses5 apt-utils wget scons python3.8-distutils tar rsync git-core libxml2-dev lib32z-dev grsync xxd libglib2.0-dev libpixman-1-dev kmod jfsutils reiserfsprogs xfsprogs squashfs-tools pcmciautils quota ppp libtinfo-dev libtinfo5 libncurses5-dev libncursesw5 libstdc++6 gcc-arm-none-eabi vim ssh locales libxinerama-dev libxcursor-dev libxrandr-dev libxi-dev
```
	- If a warning about "The following packages have unmet dependencies" appears, install the conflicting libraries such as gcc-multilib, g++-multilib, gcc-arm-linux-gnueabi, libc6-dev-i386, libc6-dev-amd64, lib32ncurses5-dev, etc. individually.
	- If you are using Ubuntu 20 or later, do NOT install gcc-arm-linux-gnueabi, as gcc-multilib and gcc-arm-linux-gnueabi are mutually exclusive.
	
	


2. Set Python 3.8 as the default Python version

	Check the location of Python 3.8
```
which python3.8
```

   Switch Python and Python3 to Python 3.8
```
sudo update-alternatives --install /usr/bin/python python {Python 3.8 path} 1    #{Python 3.8 path} is the location of Python 3.8 from the previous step
sudo update-alternatives --install /usr/bin/python3 python3 {Python 3.8 path} 1   #{Python 3.8 path} is the location of Python 3.8 from the previous step
```




# Installing Build Tools

1. Download prebuilt software in the source root directory
```
./build/prebuilts_download.sh
```

2. 在源码根目录运行如下命令安装hb并更新至最新版本

```
python3 -m pip install --user build/hb
```
If the hb tool installation fails or the version is incorrect, you can uninstall and reinstall it

```
python3 -m pip uninstall ohos-build
```

3. 设置环境变量

```
vim ~/.bashrc
```

   Replace **{project root directory}** with the actual code root directory, copy the following commands to the last line of the **.bashrc** file, save and exit.

```
export PATH=/{project root directory}/device/soc/hisilicon/ws63v100/sdkv100/tools/bin/compiler/riscv/cc_riscv32_musl_b090/cc_riscv32_musl/bin:$PATH
export PATH=~/.local/bin:$PATH
```

   Run the following command to update environment variables.

```
source ~/.bashrc
```

4. Install Python dependencies
```
python3 -m pip install pycparser
```


# Building the Project

###### nearlink_dk_3863

1. Set the build product

```
hb set -p nearlink_dk_3863
```
	
2. Build

```
hb build -f
```
3. The build output is located at:
```
out/nearlink_dk_3863/nearlink_dk_3863/ws63-liteos-app/
```

###### nearlink_dk_3863_xts

1. Set the build product

```
hb set -p nearlink_dk_3863_xts
```
	
2. Build

```
hb build -f  -b debug --gn-args build_xts=true
```
3. The build output is located at:
```
out/nearlink_dk_3863/nearlink_dk_3863_xts/ws63-liteos-xts/
```
