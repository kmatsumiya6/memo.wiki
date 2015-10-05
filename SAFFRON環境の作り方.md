##PC環境
CentOS 7 64bit  
Developer tools インストール済

##QEMU-SAFFRONをビルドする
**1.SAFFRONのソースコードを毛利研究室のGitLabか研究室のメンバから入手**   
**2.必要なパッケージをインストール** 
```
# yum install zlib zlib-devel
# yum install glib2 glib2-devel
# yum install ncurses-devel
# yum install SDL-devel
```
**3.QEMU-SAFFRONをビルドする**  
```
# ./configure --target-list=i386-softmmu --disable-kvm --disable-vnc --disable-docs
# make
```
インストールはしなくておk
## Linux-SAFFRONをビルドする
**1.Linux-SAFFRONのコンフィグ**  
Linux-SAFFRONはbuildrootを使ってビルドする．  
**Buildroot-2014.08**を使う．  
Linux-SAFFRONのディレクトリで以下を実行（saffronは元々オンになってると思うが，一応確認）
```
$ make i386_defconfig
$ make menuconfig
   SAFFRON Extension
       SAFFRON Debug Extension
```
**2.buildrootのディレクトリにlocal.mkファイルを作成する**    
buildrootでビルドするlinuxのパスを記したファイルを作成する．
buildrootのディレクトリ内に作る
```
$ echo LINUX_OVERRIDE_SRCDIR = (linux-saffronのパス) > local.mk
```
**3.buildrootの設定と，システム構築**   
**prefer static libraries**，**Kernel Headers (Linux 3.10.x kernel headers)**，**Kernel version > (Same as toolchain kernel headers)**は必須の項目．後はお好み
```
$ make qemu_x86_defconfig
$ make menuconfig
   Build options
  	 build pakages with debugging
	 strip command for binaries on target > (none)
	 gcc optimization level > (optimization level 0)
	 prefer static libraries
   Toolchain
	 Kernel Headers (Linux 3.10.x kernel headers)
	 Enable C++ support
   Kernel
         Kernel version > (Same as toolchain kernel headers)
   Target packages
         Development tools
               binutils
                     binutils binaries
         Hardware handling
               kbd
         Shell and utilities
               file
$ make
```
**4.完成**  
ここまでで，SAFFRONの環境は整いました．
以降は使い方やデバッグの方法を説明します

## Linux-SAFFRONのシンボル情報を残す
すでにビルド済みのlinuxがあると，buildrootのディレクトリ内で以下を実行できる．
```
$ make linux-menuconfig
    Kernel Hacking
        Kernel debugging
        Compile the kernel with debug info
$ make
```
## QEMU-SAFFRON起動方法
```
% ./i386-softmmu/qemu-system-i386                                  \
   -kernel /home/tsibata/buildroot-2014.08/output/images/bzImage   \
   -hda /home/tsibata/buildroot-2014.08/output/images/rootfs.ext2  \
   -append "root=/dev/sda rw"                                      \
   -m 1g                                                           \
   -s                                                              \
   -S
-----
```
## ファイルの移動方法
## QEMU-SAFFRONをデバッグする．
## ASLR無効化
QEMU起動時にカーネルのコマンドラインオプションに`norandmaps=0`を追加する．  
カーネルのコマンドラインオプションは `-append "norandmaps=0"`のようにする．
ちなみにブート時のパラメータは次のURLに全部のってる
[コマンドラインオプション一覧](https://www.kernel.org/doc/Documentation/kernel-parameters.txt)