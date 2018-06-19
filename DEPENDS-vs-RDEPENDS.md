### DEPENDS:编译时依赖,recipes 之间   
> **DEPENDS = "b" in recipe "a"**

当 recipe a 运行 task  do_configure 时依赖于 recipe b 的 task do_populate_sysroot，所以 recipe b 放进 sysroot 的东西对 recipe a 是可用的。

### RDEPENDS:运行时依赖，packages 之间

> **RDEPENDS_${PN} = "b" in recipe "a"**  

当 recipe a 运行 task  do_build 时依赖于 recipe b 的 task do_package_write. 

reference  
1. [confusion about DEPENDS vs RDEPENDS](https://lists.yoctoproject.org/pipermail/yocto/2013-August/015783.html)
