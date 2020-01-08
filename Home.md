# 构建Windows程序

1. 安装msys2-x86_64
2. MSYS2 MinGW 32-bit
3. 参考[清华Mirror](https://mirrors.tuna.tsinghua.edu.cn/help/msys2/)修改软件源
4. pacman -Syuu -y
5. pacman -S autoconf automake pkg-config libtool binutils gcc git make mingw-w64-i686-toolchain mingw-w64-i686-libusb mingw-w64-i686-hidapi mingw-w64-i686-libftdi -y
6. git clone https://github.com/vllogic/openocd_cmsis-dap_v2.git && cd openocd_cmsis-dap_v2
7. ./bootstrap
8. ./configure --build=i686-w64-mingw32 --host=i686-w64-mingw32
9. make