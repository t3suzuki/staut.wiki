Welcome to the staut wiki!

<pre>
# build argobots
cd ppopp21-preemption-artifact/argobots
./build.sh

# build rocksdb
modify CMakeLists.txt with WITH_FALLOCATE=OFF
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j

# build wiredtiger
apply wiredtiger patch
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DENABLE_TCMALLOC=0
make -j


# build abt backup tools
cd abt_backup
make

# build YCSB-cpp
use "wt" git branch
cd staut-YCSB-cpp
git submoudle update --init

# run
cd staut-YCSB-cpp
modify ycsb-cpp.py
python ycsb-cpp.py

</pre>