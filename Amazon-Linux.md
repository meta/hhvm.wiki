**These instructions (and Hop5/RHEL/Centos) are provided by the community, and not supported by the HHVM team.**

#### HHVM 3.6, based on Hop5 specs.

The latest version of HHVM requires the fastlz package from the EPEL repository. Enable EPEL:
```
yum install epel-release
yum-config-manager --enable epel
```

Then:

```
cd /etc/yum.repos.d
wget http://www.hop5.in/yum/el6/hop5.repo
echo 'priority=9' >> hop5.repo
echo 'includepkgs=glog,tbb' >> hop5.repo
wget http://yum.devopsx.com/devopsx-amazon.repo
yum install hhvm
```
