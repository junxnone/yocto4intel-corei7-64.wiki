# MACHIN
```
MACHINE ??= "intel-corei7-64"
```
编译的target
# BB_NUMBER_THREADS
```
BB_NUMBER_THREADS ?= "3"
```
bitbake build 线程数
# DL_DIR
```
DL_DIR ?= "${TOPDIR}/../downloads"
```
下载缓存文件的位置，可以使用软链接把之前的downloads 目录链接过来避免重新下载
# PACKAGE_CLASSES
```
PACKAGE_CLASSES ?= "package_rpm"
```
包的类别
- rpm --> dnf  
- deb --> apt  
- ipk --> ?  

# EXTRA_IMAGE_FEATURES
```
EXTRA_IMAGE_FEATURES ?= "debug-tweaks"
```
可以添加一些额外的包
```
#  "dbg-pkgs"       - add -dbg packages for all installed packages
#                     (adds symbol information for debugging/profiling)
#  "dev-pkgs"       - add -dev packages for all installed packages
#                     (useful if you want to develop against libs in the image)
#  "ptest-pkgs"     - add -ptest packages for all ptest-enabled packages
#                     (useful if you want to run the package test suites)
#  "tools-sdk"      - add development tools (gcc, make, pkgconfig etc.)
#  "tools-debug"    - add debugging tools (gdb, strace)
#  "eclipse-debug"  - add Eclipse remote debugging support
#  "tools-profile"  - add profiling tools (oprofile, lttng, valgrind)
#  "tools-testapps" - add useful testing tools (ts_print, aplay, arecord etc.)
#  "debug-tweaks"   - make an image suitable for development
#                     e.g. ssh root access has a blank password
```

# IMAGE_FSTYPES  & IMAGE_TYPES
## IMAGE_FSTYPES 
format of root filesystem.
```
     IMAGE_FSTYPES = "ext3 tar.bz2"
```
more details please read the file : poky/meta/classes/image_types.bbclass  
## IMAGE_TYPES
the type of filesystem.
```
     btrfs
     cpio
     cpio.gz
     cpio.lz4
     cpio.lzma
     cpio.xz
     cramfs
     elf
     ext2
     ext2.bz2
     ext2.gz
     ext2.lzma
     ext3
     ext3.gz
     ext4
     ext4.gz
     hdddirect
     hddimg
     iso
     jffs2
     jffs2.sum
     multiubi
     squashfs
     squashfs-lzo
     squashfs-xz
     tar
     tar.bz2
     tar.gz
     tar.lz4
     tar.xz
     ubi
     ubifs
     wic
     wic.bz2
     wic.gz
     wic.lzma
```
