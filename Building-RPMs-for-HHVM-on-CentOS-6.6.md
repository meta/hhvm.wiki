# Disclaimer

HHVM is a modern piece of software while Centos 6.6 is ancient. The RPMs created using the instructions on this page **will update the _base system packages_**, creating a **[Chimera](http://en.wikipedia.org/wiki/Chimera_%28genetics%29)**. This may break existing software running on your server. For best results, make sure that you have nothing else running on your servers other than HHVM, post installation. Also use this opportunity to plan upgrades to Centos 7/SCL 7/RHEL 7.

**You Have Been Warned**

# Plan
* Install build pre-requisites
* Build and install library pre-requisites
* Build HHVM source RPM
* Build HHVM RPM
* Install and Enjoy
* **Optional** - Next steps

## Install Pre-requisites:
* [RH Devtoolset 2 or higher ](http://superuser.com/questions/381160/how-to-install-gcc-4-7-x-4-8-x-on-centos) (`yum install devtoolset-2-toolchain`)
* rpm-build (`yum install rpm-build`)

## Build and Install Library Pre-requisites
We will get the pre-requisite source packages from multiple sources including Centos 7 sources, Fedora sources, epel sources and PLD Linux sources. Rebuild using `rpmbuild --rebuild $SRPM`, and install using `yum localinstall $RPMS`
* [glog-0.3.3-1.src.rpm](http://ftp.heanet.ie/mirrors/disk1/pld-linux/dists/3.0/2014/PLD/SRPMS/RPMS/glog-0.3.3-1.src.rpm) (or it's [update](ftp://ftp.tpnet.pl/dn5/d23/pld-linux.org/dists/3.0/PLD/SRPMS/RPMS/glog-0.3.4-1.src.rpm) )
* [double-conversion-1.1.5-1.el6.lzd.src.rpm](http://ftp.heanet.ie/mirrors/disk1/pld-linux/dists/3.0/2014/PLD/SRPMS/RPMS/double-conversion-1.1.5-1.src.rpm) (or it's [update](ftp://ftp.tpnet.pl/dn5/d23/pld-linux.org/dists/3.0/PLD/SRPMS/RPMS/double-conversion-1.1.5-2.src.rpm) )
* [boost-1.53.0-18.el7.src.rpm](http://vault.centos.org/7.0.1406/os/Source/SPackages/boost-1.53.0-18.el7.src.rpm)
* [libmemcached-1.0.16-3.el7.src.rpm](http://vault.centos.org/7.0.1406/os/Source/SPackages/libmemcached-1.0.16-3.el7.src.rpm)
* [tbb-4.1-5.20130314.el7.src.rpm](http://vault.centos.org/7.0.1406/os/Source/SPackages/tbb-4.1-5.20130314.el7.src.rpm)
* [sqlite-3.7.17-4.el7.src.rpm](http://vault.centos.org/7.0.1406/os/Source/SPackages/sqlite-3.7.17-4.el7.src.rpm)
* [ImageMagick-6.7.8.9-10.el7.src.rpm](http://vault.centos.org/7.0.1406/os/Source/SPackages/ImageMagick-6.7.8.9-10.el7.src.rpm)
* [ocaml-4.00.1-4.el7.src.rpm](http://vault.centos.org/7.0.1406/os/Source/SPackages/ocaml-4.00.1-4.el7.src.rpm)
* [ocaml-findlib-1.3.3-5.el7.src.rpm](http://vault.centos.org/7.0.1406/os/Source/SPackages/ocaml-findlib-1.3.3-5.el7.src.rpm)
* [pcre-8.21-7.fc17.src.rpm](http://archive.fedoraproject.org/pub/archive/fedora/linux/updates/17/SRPMS/pcre-8.21-7.fc17.src.rpm)

## Build HHVM Source RPM
* Get the HHVM packaging files from https://github.com/no1youknowz/hhvm-repo/ 
* Get the HHVM source of your choice from https://github.com/facebook/hhvm/ as a tar.gz
* Match the hhvm.spec file to the hhvm archive
* Build the SRPM using `rpmbuild -bs --rmspec --rmsource hhvm.spec`

## Build HHVM RPM
* Build the binary RPMs from the source RPM: `rpmbuild --rebuild $SRPM`

## Install and enjoy
* `yum localinstall $HHVM_RPM`

## Next Steps
* Use `mockchain` from the [Fedora Mock](http://fedorahosted.org/mock/) package to build all these in a clean environment.