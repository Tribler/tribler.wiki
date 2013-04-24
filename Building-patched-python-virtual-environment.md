### WIP!

## Libtorrent and bindings
```
cd src
sudo apt-get source python-libtorrent
sudo apt-get build-deps python-libtorrent
cd libtorrent-rasterbar*
./configure --with-boost-python --with-boost=$PWD/../../inst/include/boost --with-boost-libdir=$PWD/../../inst/lib --with-boost-system=boost_system --prefix=$PWD/../../inst
make -j$(grep process /proc/cpuinfo | wc -l)
make install
```