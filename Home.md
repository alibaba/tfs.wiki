安装依赖的软件包

automake TFS基于automake工具构建

下载源码安装

apt-get install automake

yum install automake.noarch

libtool automake需要使用libtool

下载源码安装

apt-get install libtool

yum install libtool.x86_64

realine 用于命令行编辑的库

下载源码安装

apt-get install libreadline-dev

yum install readline-devel.x86_64

libz-devel 用于数据压缩/解压缩

下载源码安装

apt-get install zlib1g-dev

yum install zlib-devel.x86_64

uuid-devel 用于生成全局唯一ID

下载源码安装

apt-get install uuid-dev

yum install e2fsprogs-devel.x86_64

tcmalloc google的内存管理库

下载源码安装

apt-get install libgoogle-perftools-dev

yum install google-perftools.x86_64


安装tb-common-utils



TFS使用tb-common-utils软件包，tb-common-utils包含淘宝使用的基础系统库tbsys和网络库tbnet两个组件；安装tb-common-utils前需要设置环境变量TBLIB_ROOT，tbsys和tbnet将会被安装TBLIB_ROOT对应的路径（必须是绝对路径）下，TFS会在这个路径下查找tbsys、tbnet头文件和库。



设置TBLIB_ROOT环境变量



在~/.bash_profile文件中加入，export TBLIB_ROOT=path_to_tbutil , 然后执行source ~/.bash_profile

下载源码



# svn co -r 18 http://code.taobao.org/svn/tb-common-utils/trunk tb-common-utils



注意： 这里不要checkout最新版本，version18以后的修改导致部分接口不能前向兼容。

编译安装


# cd tb-common-utils

# sh build.sh

如果一切顺利，tb-common-utils已经安装成功到$TBLIB_ROOT路径下；如遇到问题请先阅读后面的编译FAQ。


安装TFS


TFS开源用户大都只使用TFS的基本功能，所以这个版本我们默认只编译TFS的nameserver，dataserver，client和tool，以去除对mysql的依赖，需要使用到rcserver（全局资源管理服务），metaserver(TFS自定义文件名服务）的用户请自行编译安装这两个服务。


下载源码


# svn co http://code.taobao.org/svn/tfs/branches/dev_for_outer_users tfs


编译安装


# cd tfs

# sh build.sh init

# ./configure --prefix=path_to_tfs --with-release

# make

# make install

--prefix 指定tfs安装路径，默认会被安装到~/tfs_bin目录

--with-release 指定按release版本的参数进行编译，如果不指定这个参数，则会按开发版本比较严格的参数编译，包含-Werror参数，所有的警告都会被当错误，在高版本gcc下会导致项目编译不过，很多开源用户反馈的编译问题都跟这个有关，因为gcc高版本对代码的检查越来越严格，淘宝内部使用的gcc版本是gcc-4.1.2。

至此，TFS已经安装成功了，你可以开始部署TFS服务。