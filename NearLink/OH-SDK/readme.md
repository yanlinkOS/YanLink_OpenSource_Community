# 获取 WS63 OpenHarmony SDK

WS63 OpenHarmony SDK 请联系淘宝客户获取, 获得SDK后,请在Linux环境下解压
```
tar -xvf oh_sdk_XXXXXX.tar.gz
```



# 准备事项
1. 请使用[华为云镜像](http://repo.huaweicloud.com/ubuntu-releases/)下载Ubuntu 18.04或Ubuntu 20.04并安装, 建议使用Ubuntu 20.04；
2. Ubuntu安装完成后请将apt源更改为国内源，用来提高下载速度；
3. Ubuntu安装完成后请将pip源更改为国内源，用来提高下载速度。




# 安装库和工具集

1. 使用如下apt-get命令安装后续操作所需的库和工具： 

```
sudo apt-get update && sudo apt-get install cmake binutils binutils-dev git git-lfs gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib gcc-arm-linux-gnueabi libc6-dev-i386 libc6-dev-amd64 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z1-dev ccache libgl1-mesa-dev libxml2-utils xsltproc unzip m4 bc gnutls-bin python3.8 python3-pip ruby genext2fs device-tree-compiler make libffi-dev e2fsprogs pkg-config perl openssl libssl-dev libelf-dev libdwarf-dev u-boot-tools mtd-utils cpio doxygen liblz4-tool openjdk-8-jre gcc g++ texinfo dosfstools mtools default-jre default-jdk libncurses5 apt-utils wget scons python3.8-distutils tar rsync git-core libxml2-dev lib32z-dev grsync xxd libglib2.0-dev libpixman-1-dev kmod jfsutils reiserfsprogs xfsprogs squashfs-tools pcmciautils quota ppp libtinfo-dev libtinfo5 libncurses5-dev libncursesw5 libstdc++6 gcc-arm-none-eabi vim ssh locales libxinerama-dev libxcursor-dev libxrandr-dev libxi-dev
```
	- 出现The following packages have unmet dependencies依赖包冲突的警告时，请将 gcc-multilib、g++-multilib、gcc-arm-linux-gnueabi、libc6-dev-i386、libc6-dev-amd64、lib32ncurses5-dev等库单独安装
	- 若您使用的是Ubuntu20及以上版本，由于gcc-multilib和gcc-arm-linux-gnueabi互斥，请勿安装gcc-arm-linux-gnueabi。
	
	


2. 将Python 3.8设置为默认Python版本

	查看Python 3.8的位置
```
which python3.8
```

   将Python和Python3切换为Python 3.8
```
sudo update-alternatives --install /usr/bin/python python {Python 3.8 路径} 1    #{Python 3.8 路径}为上一步查看的Python 3.8的位置
sudo update-alternatives --install /usr/bin/python3 python3 {Python 3.8 路径} 1   #{Python 3.8 路径}为上一步查看的Python 3.8的位置
```




# 安装编译工具

1. 在源码根目录下载pre软件
```
./build/prebuilts_download.sh
```

2. 在源码根目录运行如下命令安装hb并更新至最新版本

```
python3 -m pip install --user build/hb
```
如果hb工具安装失败或者版本不对可以先卸载再重装

```
python3 -m pip uninstall ohos-build
```

3. 设置环境变量

```
vim ~/.bashrc
```

   将**{工程根目录}**替换为代码根目录，并将以下命令拷贝到**.bashrc**文件的最后一行，保存并退出。

```
export PATH=/{工程根目录}/device/soc/hisilicon/ws63v100/sdkv100/tools/bin/compiler/riscv/cc_riscv32_musl_b090/cc_riscv32_musl/bin:$PATH
export PATH=~/.local/bin:$PATH
```

   执行如下命令更新环境变量。

```
source ~/.bashrc
```

4. 安装python依赖
```
python3 -m pip install pycparser
```


# 编译工程

###### nearlink_dk_3863

1. 设置编译产品

```
hb set -p nearlink_dk_3863
```
	
2. 编译

```
hb build -f
```
3. 制品存放在以下路径
```
out/nearlink_dk_3863/nearlink_dk_3863/ws63-liteos-app/
```

###### nearlink_dk_3863_xts

1. 设置编译产品

```
hb set -p nearlink_dk_3863_xts
```
	
2. 编译

```
hb build -f  -b debug --gn-args build_xts=true
```
3. 制品存放在以下路径
```
out/nearlink_dk_3863/nearlink_dk_3863_xts/ws63-liteos-xts/
```