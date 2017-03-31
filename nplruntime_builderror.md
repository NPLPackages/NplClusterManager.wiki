root@80631966e1c4:/opt/NPLRuntime# ./build_linux.sh 
/opt/NPLRuntime /opt/NPLRuntime
parallel build with 1 jobs, you can set JOBS=6 or ./build_linux.sh 6
CMake Error at /usr/share/cmake-3.5/Modules/FindBoost.cmake:1677 (message):
  Unable to find the requested Boost libraries.

  Boost version: 1.61.0

  Boost include path: /usr/local/include

  Could not find the following static Boost libraries:

          boost_iostreams

  Some (but not all) of the required Boost libraries were found.  You may
  need to install these additional Boost libraries.  Alternatively, set
  BOOST_LIBRARYDIR to the directory containing Boost libraries or BOOST_ROOT
  to the location of Boost.
Call Stack (most recent call first):
  CMakeLists.txt:48 (find_package)


DASM_FLAGS: -D FPU -D HFABI -D P64 -D JIT -D FFI -D SSE2 -D VER=
DASM_ARCH: x86
-- Found MySQL: /usr/include/mysql, /usr/lib/x86_64-linux-gnu/libmysqlclient.so
-- Could NOT find PostgreSQL (missing:  PostgreSQL_LIBRARY PostgreSQL_INCLUDE_DIR PostgreSQL_TYPE_INCLUDE_DIR) 
Note: PostgreSQL not found, NPL luasql plugin ignored PostgreSQL support. 
Mono executable found, we will try to build NPLMono plugin
-- Configuring incomplete, errors occurred!
See also "/opt/NPLRuntime/bin/linux/CMakeFiles/CMakeOutput.log".
See also "/opt/NPLRuntime/bin/linux/CMakeFiles/CMakeError.log".
/opt/NPLRuntime
