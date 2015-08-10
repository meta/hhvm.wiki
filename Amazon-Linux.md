#### HHVM 3.6, based on Hop5 specs.

In the latest versions of the HHVM fastlz package is prerequisite. Enable epel.repo and run:
```
yum install fastlz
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
