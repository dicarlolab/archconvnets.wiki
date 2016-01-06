# caffe setup from scratch (using cudnn)

You need to add following modules:
```
module add slurm
module add openmind/anaconda
module add cuda70
module add harvard/centos6/gtk+-2.24.4
module add harvard/centos6/ffmpeg-9.24.2013
module add harvard/centos6/atlas3.10.1
```

Also, edit .bashrc or .bash_profile:
(To use your own installation, switch `/om/user/hyo/usr/local` to `LOCAL-PATH-YOU-INSTALLED`)
(Switch `/om/user/hyo/lib/` to `PATH-TO-YOUR-CAFFE-INSTALLED`)
```
export PATH=/om/user/hyo/usr/local/bin:$PATH
export LD_LIBRARY_PATH=/om/user/hyo/usr/local/lib:\
/om/user/hyo/usr/local/lib64:\
/cm/shared/apps/cuda70/toolkit/7.0.28/lib64:\
/om/user/hyo/lib/caffe/build/lib:$LD_LIBRARY_PATH
export PYTHONPATH=/om/user/hyo/lib/caffe/python:$PYTHONPATH
```

Install required dependencies:
(If you don't want to install these, just use `/om/user/hyo/usr/local` for compilation and bash files) 
```
Boost, protobuf, glog, gflags, hdf5, OpenCV, lmdb, leveldb, snappy, cuDNN
```

One way to install them:
(Switch `/om/user/hyo/usr/local` to `LOCAL-PATH-YOU-WANT-TO-INSTALL`)
(Also make sure you're not using the head node; choose nodes 1-30, e.g., `ssh node017`)
```
Boost>=1.55
	wget http://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.tar.gz
 	tar -xvf boost_1_59_0.tar.gz
 	cd boost_1_59_0
	./bootstrap.sh --prefix=/om/user/hyo/usr/local
	./b2 install
protobuf (if Caffe is not compiling and gives errors about protobuf, you'll need to patch the code from here: https://github.com/xfxyjwf/protobuf/commit/494716a682ef854168e92231a3cdcc89d587d9b9)
	git clone https://github.com/google/protobuf.git
	cd protobuf
	./autogen.sh
	./configure --prefix=/om/user/hyo/usr/local
	make
	make check
	make install
	For python:
		if you don't have any local python installation, run the following first:
			mkdir -p /om/user/hyo/usr/local/lib/python2.7/site-packages
			and add this path to your PYTHONPATH in .bash_profile
		then run
			python setup.py build --prefix=/local/path/to/python2.7/site-packages/
			python setup.py test
glog
	git clone https://github.com/google/glog.git
	cd glog
	./configure --prefix=/om/user/hyo/usr/local
	make
	make check (got 2 errors, but ignored)
	make install 
gflags
	git clone https://github.com/gflags/gflags.git
	cd gflags
	mkdir build && cd build
	module add openmind/cmake/2.8.12.2
	ccmake .. (Press ‘c’ to configure the build system and set CMAKE_INSTALL_PREFIX. Continue pressing ‘c’ until ‘g’ option is avalable, then press ‘g’ to generate the config file. If you get an error that GLIBCXX_3.4.15 is not found, install cmake via conda.)
	edit CMakeCache.txt: change CMAKE_CXX_FLAGS:STRING=-fPIC
	make
	make install
hdf5
	wget http://www.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.8.16.tar
	tar -xvf hdf5-1.8.16.tar
	cd hdf5-1.8.16
	./configure --prefix=/om/user/hyo/usr/local
	make
	make check
	make install
	make check-install
OpenCV
	wget https://github.com/Itseez/opencv/archive/3.0.0.zip
	unzip 3.0.0.zip
	cd opencv-3.0.0
	mkdir build
	cd build/
	cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/om/user/hyo/usr/local ..
	make
	make install
lmdb
	git clone https://github.com/LMDB/lmdb.git
	cd lmdb/libraries/liblmdb
	change prefix in Makefile
	make
	make prefix=/om/user/hyo/usr/local install
snappy
	wget https://github.com/google/snappy/releases/download/1.1.3/snappy-1.1.3.tar.gz
 	tar -xvf snappy-1.1.3.tar.gz
	cd snappy
	./configure --prefix=/om/user/hyo/usr/local
	make
	make check
	make install
leveldb
	git clone https://github.com/google/leveldb.git
	cd leveldb
	make
	cp --preserve=links libleveldb.* /om/user/hyo/usr/local/lib
	cp -r include/leveldb/ /om/user/hyo/usr/local/include/
	cp mkdir /om/user/hyo/etc
	cp /etc/ld.so.conf /om/user/hyo/etc/ld.so.conf
	ldconfig -C /om/user/hyo/etc/ld.so.conf 
cuDNN
	register and download from https://developer.nvidia.com/cudnn
	tar -xzvf cudnn-<version>.tgz
	cd cudnn
	cp cuda/lib64/lib* /om/user/hyo/usr/local/(cuda?/)lib64/
	cp cuda/include/cudnn.h /om/user/hyo/usr/local/(cuda?/)include/
	ldconfig -C /om/user/hyo/etc/ld.so.conf 
```

When you install dependencies by yourself, somehow caffe can't find some... so do this:
```
cd LOCAL-PATH-YOU-INSTALLED/lib
ln -s libhdf5.so.10 libhdf5.so.8
ln -s libhdf5_hl.so.10 libhdf5_hl.so.8
```

Before compile, change caffe's Makefile.config
(To use your own installation, switch `/om/user/hyo/usr/local` to `LOCAL-PATH-YOU-INSTALLED`)
```
uncomment USE_CUDNN := 1
CUDA_DIR := /cm/shared/apps/cuda70/toolkit/7.0.28/
PYTHON_INCLUDE := /cm/shared/openmind/anaconda/2.1.0/include/python2.7 \      	/cm/shared/openmind/anaconda/2.1.0/include/python2.7/dist-packages/numpy/core/include
PYTHON_LIB := /cm/shared/openmind/anaconda/2.1.0/lib
add /om/user/hyo/usr/local/include to INCLUDE_DIRS
add /om/user/hyo/usr/local/lib and /om/user/hyo/usr/local/lib64 to LIBRARY_DIRS
```

Then, compile
```
make all
make test
make runtest (you might need to do this step on a GPU-capable node)
make pycaffe
```