This process was tested against HHVM 3.5

----

## Dependencies

```sh
sudo yum-config-manager --enable epel && \
sudo yum -y update && \
sudo yum -y install \
	autoconf \
	automake \
	binutils-devel \
	boost-devel \
	bzip2-devel \
	chrpath \
	cmake \
	cpp \
	curl-devel \
	elfutils-libelf-devel \
	expat-devel \
	gcc-c++ \
	gd-devel \
	git \
	jemalloc-devel \
	libIDL-devel \
	libc-client-devel \
	libcap-devel \
	libevent-devel \
	libicu-devel \
	libmcrypt-devel \
	libmemcached-devel \
	libtool \
	libxml2-devel \
	make \
	memcached \
	mysql-devel \
	oniguruma-devel \
	openldap-devel \
	pam-devel \
	patch \
	pcre-devel \
	readline-devel \
	svn \
	wget \
	libxslt-devel \
	ImageMagick-devel \
	gmp-devel \
	gperf \
	libdwarf-devel \
	libedit-devel \
	libvpx-devel \
	libyaml-devel \
	libzip-devel \
	lz4-devel \
	numactl-devel \
	sqlite-devel \
	tbb-devel \
	unixODBC-devel \
	fribidi-devel \
	fastlz-devel \
	enca \
	re2-devel \
;
```

OCaml
```
sudo yum-config-manager --add-repo http://download.opensuse.org/repositories/home:ocaml/CentOS_6/home:ocaml.repo
sudo yum install ocaml
```

Google glog
```
sudo yum install https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/google-glog/glog-0.3.0-1.i386.rpm https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/google-glog/glog-devel-0.3.0-1.i386.rpm
```

CMake 3 binaries
```sh
cd ~ &&
wget http://www.cmake.org/files/v3.2/cmake-3.2.0-rc1-Linux-x86_64.tar.gz &&
tar -zxf cmake-3*
```

### Checkout HHVM and submodules

```sh
cd ~ && \
git clone git://github.com/facebook/hhvm.git && \
cd hhvm && \
git checkout HHVM-3.5 && \
git submodule update --init --recursive && \
export CMAKE_PREFIX_PATH=`pwd`/.. && \
cd ..
```

### Intel Thread Building Blocks (tbb) (4.0 or newer)

This build of Amazon Linux only has TBB 2.x available, so we need to compile a newer version from source. Known issues: [#1568](https://github.com/facebook/hhvm/issues/1568). Building on a t2.micro is quite slow, see issue [#1362](https://github.com/facebook/hhvm/issues/1362). It's suggested that we change our instance to a faster one (for example, a c3.8xlarge) temporarily to build TBB, then back to the t2.micro once completed.

```sh
wget https://www.threadingbuildingblocks.org/sites/default/files/software_releases/source/tbb42_20130725oss_src.tgz && \
tar zxvf tbb42*.tgz && \
cd tbb42* && \
cd src && \
make && \
cd .. && \
sudo mkdir -p /usr/include/serial && \
sudo cp -a include/serial/* /usr/include/serial/ && \
sudo mkdir -p /usr/include/tbb && \
sudo cp -a include/tbb/* /usr/include/tbb/ && \
sudo cp build/linux_intel64*/libtbb.so.2 /usr/lib64/ && \
sudo ln -s /usr/lib64/libtbb.so.2 /usr/lib64/libtbb.so && \
cd ..
```

### libDwarf

```sh
git clone git://git.code.sf.net/p/libdwarf/code libdwarf && \
cd libdwarf/libdwarf && \
git checkout 2346f43f57f0ae768adffa55ea84b281d3aa71da && \
./configure && \
make && \
sudo cp libdwarf.a /usr/lib64/ && \
sudo cp libdwarf.h /usr/include/ && \
sudo cp dwarf.h /usr/include/ && \
cd ../..
```

### Google glog

```sh
wget https://google-glog.googlecode.com/files/glog-0.3.3.tar.gz && \
tar zxvf glog-0.3.3.tar.gz && \
svn checkout http://google-glog.googlecode.com/svn/trunk/ google-glog && \
cd google-glog && \
./configure --prefix=/usr && \
make && \
sudo make install && \
cd ..
```

----

## Building HHVM

### Refreshing library cache

```sh
sudo ldconfig
```

### Compiling and installing

```sh
cd hhvm && \
~/cmake-3*/bin/cmake . && \
make && \
sudo make install
```

Alternatively compile with Zend Compat layer:
```sh
cd hhvm && \
~/cmake-3*/bin/cmake -DENABLE_ZEND_COMPAT=ON . && \
make && \
sudo make install
```

----

## Running HHVM on Amazon EC2

### t1.micro
Because of its low memory, if you want to run HHVM on a `t1.micro` instance, you'll need to add the following to your [config.hdf](https://github.com/facebook/hhvm/wiki/Runtime-options#server) file ([#1129](https://github.com/facebook/hhvm/issues/1129#issuecomment-25714483)):

```
Eval {
    JitASize = 134217728
    JitAStubsSize = 134217728
    JitGlobalDataSize = 67108864
}
```

Or the `config.ini` equivalent (not tested):

```ini
hhvm.eval.jit_a_size = 134217728
hhvm.eval.jit_a_stubs_size = 134217728
hhvm.eval.jit_global_data_size = 67108864
```

Beefier instance types don't have this issue, although it would still be a good idea to tweak your settings for your instance type.