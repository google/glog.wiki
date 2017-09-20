1.download new version gflag and compile.

$mkdir build & cd build

$cmake -DGFLAGS_NAMESPACE=google -DCMAKE_CXX_FLAGS=-fPIC ..

$make & sudo make install

2.if you encounter the following issue:

**ERROR:undefined reference to 'google::FlagRegisterer::FlagRegisterer'**

please remove the old version gflag. 

$sudo apt-get purge libgflags-dev

3.if you encounter the following issue:

**ERROR: something wrong with flag 'flagfile' in file 'XXX.cc'. One possibility: file 'XXX.cc' is being linked both  statically and dynamically into this executable.**

unbuntu 14.04 reequest build of shared libraries. please make sure "BUILD_SHARED_LIBS=ON", change CMakeLists.txt.
Then recompile gflag.

4.download new version glog and compile.

$./configure

$make -j8

$sudo make install
