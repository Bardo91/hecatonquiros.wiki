Welcome to the hecatonquiros wiki!

Official doc in https://vigus.github.io/hecatonquiros/

# DEPENDENCIES

* In order to use the arm controller with arduino it is necessary to install https://github.com/wjwwood/serial
* OpenRAVE:
  * https://github.com/Tencent/rapidjson
  * sudo apt-get install build-essential cmake doxygen g++ git ipython octave python-dev  python-h5py python-numpy python-pip python-scipy pyt hon-sympy qt4-default minizip
  * sudo apt-get install ann-tools cmake libann-dev libassimp-dev libavcodec-dev   libavformat-dev libboost-python-dev libboost-all-dev  libccd-dev  libcollada-dom2.4-dp-dev libeigen3-dev libflann-dev liblapack-dev liblog4cxx-dev  libminizip-dev liboctave-dev libode-dev libpcre3-dev libqhu ll-dev libsoqt-dev-common  libsoqt4-dev libswscale-dev libtinyxml-dev libxml2-dev
  * pip install --upgrade --user sympy==0.7.1
  * Openrave itself
```
git clone https://github.com/rdiankov/openrave.git -b production --single-branch
cd openrave
mkdir build ; cd build
cmake -DODE_USE_MULTITHREAD=ON -DOPENRAVE_PLUGIN_MOBYRAVE=OFF -DOPT_FCL_COLLISION=OFF -DOPT_QTOSG_VIEWER=OFF -DOPT_DOUBLE_PRECISION=ON ..
make -j `nproc`
```
