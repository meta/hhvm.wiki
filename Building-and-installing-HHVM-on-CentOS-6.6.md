
<p class="p1">sudo yum install gcc-c++ libgcc glibc-devel libgcc.i686 glibc-devel.i686 binutils gzip bzip2 make tar perl zip unzip wget</p>
<p class="p2"><br></p>
<p class="p1"># Download GCC v5.2.0</p>
<p class="p1">cd /tmp<span class="Apple-converted-space"> </span></p>
<p class="p1">wget ftp://ftp.gnu.org/gnu/gcc/gcc-5.2.0/gcc-5.2.0.tar.gz -O gcc-current.tar.gz</p>
<p class="p1">mkdir gcc-current<span class="Apple-converted-space"> </span></p>
<p class="p1">sudo tar -zxvf gcc-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/gcc-current --strip-components=1</p>
<p class="p2"><br></p>
<p class="p1">#Download Support Libraries: GMP, MPFR, MPC, ISL, CLOOG</p>
<p class="p2"><br></p>
<p class="p1">### gmp</p>
<p class="p1">cd /tmp/gcc-current &amp;&amp; sudo wget https://gmplib.org/download/gmp-6.1.0/gmp-6.1.0.tar.bz2 -O gmp-current.tar.bz2 &amp;&amp; \</p>
<p class="p1">sudo mkdir gmp &amp;&amp; sudo tar -jxvf gmp-current.tar.bz2<span class="Apple-converted-space">  </span>-C /tmp/gcc-current/gmp --strip-components=1</p>
<p class="p2"><br></p>
<p class="p1">### mpfr</p>
<p class="p1">cd /tmp/gcc-current &amp;&amp; sudo wget http://ftp.gnu.org/gnu/mpfr/mpfr-3.1.3.tar.bz2 -O mpfr-current.tar.bz2 &amp;&amp; \</p>
<p class="p1">sudo mkdir mpfr &amp;&amp; sudo tar -jxvf mpfr-current.tar.bz2<span class="Apple-converted-space">  </span>-C /tmp/gcc-current/mpfr --strip-components=1</p>
<p class="p2"><br></p>
<p class="p1">### mpc</p>
<p class="p1">cd /tmp/gcc-current &amp;&amp; sudo wget ftp://ftp.gnu.org/gnu/mpc/mpc-1.0.3.tar.gz -O mpc-current.tar.gz &amp;&amp; \</p>
<p class="p1">sudo mkdir mpc &amp;&amp; sudo tar -zxvf mpc-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/gcc-current/mpc --strip-components=1</p>
<p class="p2"><br></p>
<p class="p1">### isl</p>
<p class="p1">cd /tmp/gcc-current &amp;&amp; sudo wget ftp://ftp.irisa.fr/pub/mirrors/gcc.gnu.org/gcc/infrastructure/isl-0.15.tar.bz2 -O isl-current.tar.bz2 &amp;&amp; \</p>
<p class="p1">sudo mkdir isl &amp;&amp; sudo tar -jxvf isl-current.tar.bz2<span class="Apple-converted-space">  </span>-C /tmp/gcc-current/isl --strip-components=1</p>
<p class="p2"><br></p>
<p class="p1">### cloog</p>
<p class="p1">cd /tmp/gcc-current &amp;&amp; sudo wget http://bastoul.net/cloog/pages/download/cloog-0.18.4.tar.gz -O cloog-current.tar.gz &amp;&amp; \</p>
<p class="p1">sudo mkdir cloog &amp;&amp; sudo tar -zxvf cloog-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/gcc-current/cloog --strip-components=1</p>
<p class="p2"><br></p>
<p class="p1">#compiler gcc</p>
<p class="p1">yum install -y gcc</p>
<p class="p1">sudo mkdir /tmp/gcc-build &amp;&amp; cd /tmp/gcc-build</p>
<p class="p1">sudo ../gcc-current/configure --enable-languages=c,c++,fortran --enable-multilib --prefix=/usr/local/gcc</p>
<p class="p1">sudo make</p>
<p class="p1">sudo make install</p>
<p class="p2"><br></p>
<p class="p1"># Move Old GCC and Replace With New Version</p>
<p class="p1">yum remove -y gcc gcc-c++ cpp</p>
<p class="p2"><br></p>
<p class="p1">sudo mv /usr/bin/g++<span class="Apple-converted-space">  </span>/usr/bin/g++_old</p>
<p class="p1">sudo mv /usr/bin/c++ /usr/bin/c++_old</p>
<p class="p2"><br></p>
<p class="p1">sudo ln -s -f /usr/local/gcc/bin/gcc<span class="Apple-converted-space">  </span>/usr/bin/gcc</p>
<p class="p1">sudo ln -s -f /usr/local/gcc/bin/g++<span class="Apple-converted-space">  </span>/usr/bin/g++</p>
<p class="p1">sudo ln -s -f /usr/local/gcc/bin/c++ /usr/bin/c++</p>
<p class="p1">sudo ln -s -f /usr/local/gcc/bin/cpp /usr/bin/cpp</p>
<p class="p1">sudo ln -s -f /usr/local/gcc/bin/gfortran /usr/bin/gfortran</p>
<p class="p1">sudo ln -s -f /usr/local/gcc/bin/gcov /usr/bin/gcov</p>
<p class="p2"><br></p>
<p class="p1">sudo cp /usr/local/gcc/lib64/libstdc++.so.6.0.20 /usr/lib64/.</p>
<p class="p1">sudo mv /usr/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6.bak</p>
<p class="p1">sudo ln -s -f /usr/lib64/libstdc++.so.6.0.20 /usr/lib64/libstdc++.so.6</p>
<p class="p2"><br></p>
<p class="p1"># Install Dependencies</p>
<p class="p1">sudo yum install -y -q git svn autoconf automake patch memcached cmake wget mysql-devel mysql-server pcre-devel gd-devel libxml2-devel expat-devel libicu-devel bzip2-devel oniguruma-devel openldap-devel readline-devel libc-client-devel libcap-devel binutils-devel pam-devel elfutils-libelf-devel libxslt-devel libevent-devel libcurl-devel libmcrypt-devel tbb-devel ncurses-devel python-devel gperf gmp-devel</p>
<p class="p2"><br></p>
<p class="p1">#Install libtool</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://ftpmirror.gnu.org/libtool/libtool-2.4.6.tar.gz -O libtool-current.tar.gz &gt; /dev/null 2&gt;&amp;1</p>
<p class="p2"><br></p>
<p class="p1">mkdir libtool-current &amp;&amp; tar -zxvf libtool-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/libtool-current --strip-components=1 &gt; /dev/null 2&gt;&amp;1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd libtool-current</p>
<p class="p2"><br></p>
<p class="p1">./configure &amp;&amp; make &amp;&amp; sudo make install</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p1">#Install Newer version of libcurl (Needed recent version for HHVM to compile properly)</p>
<p class="p1">rpm -Uvh http://www.city-fan.org/ftp/contrib/yum-repo/rhel6/x86_64/city-fan.org-release-1-13.rhel6.noarch.rpm</p>
<p class="p1">yum install -y libcurl</p>
<p class="p2"><br></p>
<p class="p1">#Get HHVM</p>
<p class="p1">cd /usr/local</p>
<p class="p1">sudo git clone git://github.com/facebook/hhvm.git --depth=1</p>
<p class="p1">cd hhvm</p>
<p class="p1">export CMAKE_PREFIX_PATH=/usr/local</p>
<p class="p2"><br></p>
<p class="p1"># Get CMake</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget https://cmake.org/files/v3.4/cmake-3.4.0.tar.gz -O cmake-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar CMake</p>
<p class="p1">mkdir cmake-current &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>tar -zxvf cmake-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/cmake-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd cmake-current</p>
<p class="p2"><br></p>
<p class="p1"># Install CMake</p>
<p class="p1">./configure --prefix=$CMAKE_PREFIX_PATH</p>
<p class="p1">sed -i '1 s/$/-ltinfo/' Source/CMakeFiles/cmake.dir/link.txt</p>
<p class="p1">make</p>
<p class="p1">sudo make install</p>
<p class="p2"><br></p>
<p class="p1"># Export CMake Path for current session</p>
<p class="p1">export PATH=/usr/local/cmake/bin:$PATH</p>
<p class="p2"><br></p>
<p class="p1"># (Optional) Add CMake Path for following sessions (using Bash in this case)</p>
<p class="p1">sed -i '/export PATH/i PATH=$PATH:/usr/local/cmake/bin' ~/.bash_profile</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p1"># Get Boost</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.tar.gz/download -O boost-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar Boost</p>
<p class="p1">mkdir boost-current &amp;&amp; tar -zxvf boost-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/boost-current --strip-components=1<span class="Apple-converted-space">  </span>&amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd boost-current</p>
<p class="p2"><br></p>
<p class="p1"># Install Boost</p>
<p class="p1">sudo ./bootstrap.sh --prefix=/usr/local/boost</p>
<p class="p1">sudo ./b2 --layout=system install</p>
<p class="p2"><br></p>
<p class="p1"># Export Boost PATH for current session</p>
<p class="p1">export PATH=/usr/local/boost/include:$PATH</p>
<p class="p1">export PATH=/usr/local/boost/lib:$PATH</p>
<p class="p2"><br></p>
<p class="p1"># (Optional) Add Boost Path for following sessions (using Bash in this case)</p>
<p class="p1">sed -i '/export PATH/i PATH=$PATH:/usr/local/boost/include' ~/.bash_profile</p>
<p class="p1">sed -i '/export PATH/i PATH=$PATH:/usr/local/boost/lib' ~/.bash_profile</p>
<p class="p2"><br></p>
<p class="p1"># Get Google Glog</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget https://google-glog.googlecode.com/files/glog-0.3.3.tar.gz -O glog-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar Google Glog</p>
<p class="p1">mkdir glog-current &amp;&amp; tar -zxvf glog-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/glog-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd glog-current</p>
<p class="p2"><br></p>
<p class="p1">svn checkout http://google-glog.googlecode.com/svn/trunk/ google-glog<span class="Apple-converted-space">  </span>&amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd google-glog</p>
<p class="p2"><br></p>
<p class="p1"># Install Google Glog</p>
<p class="p1">./configure --prefix=$CMAKE_PREFIX_PATH</p>
<p class="p1">make</p>
<p class="p1">sudo make install</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p1"># Get Libmemcached</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://launchpad.net/libmemcached/1.0/1.0.18/+download/libmemcached-1.0.18.tar.gz -O libmemcached-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar Libmemcached</p>
<p class="p1">mkdir libmemcached-current &amp;&amp; tar -zxvf libmemcached-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/libmemcached-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd libmemcached-current</p>
<p class="p2"><br></p>
<p class="p1"># Install Libmemcached</p>
<p class="p1">./configure --prefix=$CMAKE_PREFIX_PATH</p>
<p class="p1">make</p>
<p class="p1">sudo make install</p>
<p class="p2"><br></p>
<p class="p1"># Get JEMalloc</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://www.canonware.com/download/jemalloc/jemalloc-4.0.4.tar.bz2 -O jemalloc-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar JEMalloc</p>
<p class="p1">mkdir jemalloc-current &amp;&amp; tar -xjvf jemalloc-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/jemalloc-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd jemalloc-current</p>
<p class="p2"><br></p>
<p class="p1"># Install JEMalloc</p>
<p class="p1">./configure --prefix=$CMAKE_PREFIX_PATH</p>
<p class="p1">make</p>
<p class="p1">sudo make install</p>
<p class="p2"><br></p>
<p class="p1"># Get SQLite</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://ftp.osuosl.org/pub/blfs/conglomeration/sqlite/sqlite-autoconf-3090200.tar.gz -O sqlite-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar SQLite</p>
<p class="p1">mkdir sqlite-current &amp;&amp; tar -zxvf sqlite-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/sqlite-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd sqlite-current</p>
<p class="p2"><br></p>
<p class="p1"># Install SQLite</p>
<p class="p1">./configure --prefix=$CMAKE_PREFIX_PATH</p>
<p class="p1">make</p>
<p class="p1">sudo make install</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p1"># Get TBB</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget https://www.threadingbuildingblocks.org/sites/default/files/software_releases/source/tbb44_20150728oss_src.tgz -O tbb-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar TBB</p>
<p class="p1">mkdir tbb-current &amp;&amp; tar -zxvf tbb-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/tbb-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd tbb-current</p>
<p class="p2"><br></p>
<p class="p1"># Install TBB</p>
<p class="p1">make</p>
<p class="p2"><br></p>
<p class="p1">sudo mkdir -p /usr/include/serial</p>
<p class="p1">sudo cp -a include/serial/* /usr/include/serial/</p>
<p class="p2"><br></p>
<p class="p1">sudo mkdir -p /usr/include/tbb</p>
<p class="p1">sudo cp -a include/tbb/* /usr/include/tbb/</p>
<p class="p2"><br></p>
<p class="p1">sudo cp build/linux_intel64_gcc_cc4.9.2_libc2.12_kernel2.6.32_release/libtbb.so.2 /usr/lib64/</p>
<p class="p1">sudo ln -s /usr/lib64/libtbb.so.2 /usr/lib64/libtbb.so</p>
<p class="p2"><br></p>
<p class="p1"># Get Libdwarf</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://www.prevanders.net/libdwarf-20140413.tar.gz -O libdwarf-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar Libdwarf</p>
<p class="p1">mkdir libdwarf-current &amp;&amp; tar -zxvf libdwarf-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/libdwarf-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd libdwarf-current</p>
<p class="p2"><br></p>
<p class="p1"># Install Libdwarf</p>
<p class="p1">./configure --prefix=$CMAKE_PREFIX_PATH</p>
<p class="p1">make</p>
<p class="p2"><br></p>
<p class="p1">sudo cp libdwarf/libdwarf.a /usr/lib64/</p>
<p class="p1">sudo cp libdwarf/libdwarf.h /usr/include/</p>
<p class="p1">sudo cp libdwarf/dwarf.h /usr/include/</p>
<p class="p2"><br></p>
<p class="p1"># Get Ocaml</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://caml.inria.fr/pub/distrib/ocaml-4.02/ocaml-4.02.2.tar.gz -O ocaml-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1"># Untar OCaml</p>
<p class="p1">mkdir ocaml-current &amp;&amp; tar -zxvf ocaml-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/ocaml-current --strip-components=1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd ocaml-current</p>
<p class="p2"><br></p>
<p class="p1"># Install OCaml (will install in /usr/local)</p>
<p class="p1">./configure</p>
<p class="p1">sudo make world.opt</p>
<p class="p1">sudo make install</p>
<p class="p1">sudo make clean</p>
<p class="p2"><br></p>
<p class="p1"># Would be great to avoid that...</p>
<p class="p1">sudo ln -s /usr/local/bin/ocamlbuild /usr/bin/ocamlbuild</p>
<p class="p1">sudo ln -s /usr/local/bin/ocamlopt /usr/bin/ocamlopt</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p1"># Get [Image Magick](http://www.imagemagick.org/)</p>
<p class="p1">cd /tmp &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>wget http://www.imagemagick.org/download/ImageMagick.tar.gz -O ImageMagick-current.tar.gz</p>
<p class="p2"><br></p>
<p class="p1">mkdir ImageMagick-current &amp;&amp; tar -zxvf ImageMagick-current.tar.gz<span class="Apple-converted-space">  </span>-C /tmp/ImageMagick-current --strip-components=1 &gt; /dev/null 2&gt;&amp;1 &amp;&amp; \</p>
<p class="p1"><span class="Apple-converted-space">    </span>cd ImageMagick-current</p>
<p class="p2"><br></p>
<p class="p1">sudo mkdir -p /usr/local/imageMagick</p>
<p class="p1">./configure</p>
<p class="p1">make</p>
<p class="p1">sudo make install</p>
<p class="p2"><br></p>
<p class="p1">#Install HHVM</p>
<p class="p1">cd /usr/local/hhvm</p>
<p class="p2"><br></p>
<p class="p1"># For list of submodules, cat /usr/local/hhvm/.gitmodules</p>
<p class="p1"># which leads to https://github.com/hhvm/hhvm-third-party</p>
<p class="p1">sudo git submodule update --init --recursive</p>
<p class="p1">sudo cmake .</p>
<p class="p1">sudo sed -i -e 's/$/..\/..\/..\/lib\/libmemcached.so/g' hphp/hhvm/CMakeFiles/hhvm.dir/link.txt</p>
<p class="p1">sudo make</p>
<p class="p2"><br></p>
<p class="p1"># Export HHVM Path for current session</p>
<p class="p1">export PATH=/usr/local/hhvm/hphp/hhvm:$PATH</p>
<p class="p2"><br></p>
<p class="p1"># Add HHVM Path for following sessions (using Bash in this case)</p>
<p class="p1">sed -i '/export PATH/i PATH=$PATH:/usr/local/hhvm/hphp/hhvm' ~/.bash_profile</p>
<p class="p2"><br></p>
<p class="p1">cd /usr/local/hhvm/hphp/doc/man &amp;&amp; sudo mkdir man1</p>
<p class="p1">sudo find . -maxdepth 1 -type f -exec mv {} man1/ \;</p>
<p class="p1">sed -i '/export MANPATH/i MANPATH=$MANPATH:/usr/local/hhvm/hphp/doc/man' ~/.bash_profile</p>
<p class="p2"><br></p>
<p class="p1">cd /usr/local/hhvm/hphp/hack/man &amp;&amp; sudo mkdir man1</p>
<p class="p1">sudo find . -maxdepth 1 -type f -exec mv {} man1/ \;</p>
<p class="p1">sed -i '/export MANPATH/i MANPATH=$MANPATH:/usr/local/hhvm/hphp/hack/man' ~/.bash_profile</p>
<p class="p2"><br></p>
<p class="p1">echo "Finished to install HHVM"</p>
<p class="p1">hhvm --version</p>
