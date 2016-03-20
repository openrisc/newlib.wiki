To build a release the following steps are performed:

* Clone the `scripts` branch for the build script: `git clone -b scripts git@github.com:openrisc/newlib build-toolchain; cd build-toolchain`
* Clone binutils in the target version: `git clone -b binutils-{version} git://sourceware.org/git/binutils-gdb.git binutils`
* Clone gcc in the target version: `git clone -b or1k-{version}-release git@github.com:openrisc/or1k-gcc gcc`
* Clone newlib in the target version: `git clone -b {version} git@github.com:openrisc/newlib`
* Clone gdb in the target version: `git clone -b gdb-{version} git://sourceware.org/git/binutils-gdb.git gdb`
* Perform the build:
 * For the standard version: `JOBS=8 ./build.sh`
 * For the multicore version: `JOBS=8 BUILD_MULTICORE=1 PREFIX=/opt/toolchains/or1k-elf-multicore ./build.sh`
* Create the archives and upload them