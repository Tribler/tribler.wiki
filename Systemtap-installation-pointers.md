For performance analysis we would like to use Systemtap. Since Systemtap is not trivial to install on newer Debian boxes (it was written for old Fedora distributions), I will try to keep as much of the installation documented here.

## Install script
You can use [Gumby](https://github.com/tribler/gumby) to install Systemtap + dependencies in an automated fashion. Usually this works pretty well, but the process is not very well tested.

## Install DTrace
Edit: looks like DTrace is not needed. Make sure to 'apt-get install systemtap-sdt-dev' though.

1. Download the latest source from ftp://crisp.dyndns-server.com/pub/release/website/dtrace
(on the Ubuntu VM we are using dtrace-20130317) and unpack in %dtracedir%
2. Run 'perl %dtracedir%/tools/get-deps.pl' and install the dependencies
3. Run '%dtracedir%/make all'
4. Run '%dtracedir%/make install'
5. Run '%dtracedir%/make load' (this actually loads the dtrace drivers, you need to do this everytime you want to use dtrace after a reboot)

## Patch and build Python
We need to patch Python so that it knows it should 'send' Systemtap data.
```
hg clone http://hg.jcea.es/cpython-2011
cd cpython-2011
hg checkout dtrace-issue13405_2.7
./configure --with-dtrace
cp Modules/Setup.dist Modules/Setup
make -j_Number_of_cores_in_the_machine_
```

## Build libdwarf as shared library
Download libdwarf (http://reality.sgiweb.org/davea/libdwarf-20130207.tar.gz)<br>

```
cd dwarf-2013-02-07/libdwarf<br>
./configure --enable-shared<br>
make<br>
mkdir -p /where/you/want/dwarf/include/files<br>
mkdir -p /where/you/want/dwarf/lib/files<br>
cp libdwarf.h dwarf.h /where/you/want/dwarf/include/files<br>
cp libdwarf.so /where/you/want/dwarf/lib/files<br>
```
Add /where/you/want/dwarf/lib/files to LD_LIBRARY_PATH<br>
add dwarf.conf to /etc/ld.so.conf.d/ with /where/you/want/dwarf/lib/files as contents <br>

## Build Dyninst
Configure Dyninst with --with-libdwarf-incdir=/where/you/want/dwarf/include/files and --with-libdwarf-libdir=/where/you/want/dwarf/lib/files --prefix=/where/you/want/dyninst 
<br>
make<br>
make install<br>

## Build Systemtap
```
sudo apt-get build-dep systemtap                  (this will install elfutils dev headers etc)<br>
./configure --with-dyninst=/where/you/put/dyninst --prefix=/where/you/want/systemtap<br>
```

## Building patched python virtual environment
### Python
```
hg clone http://hg.jcea.es/cpython-2011
cd cpython-2011
hg checkout dtrace-issue13405_2.7
sudo apt-get install libncurses-dev
./configure --with-dtrace  --prefix=$PWD/../inst --enable-shared
cp Modules/Setup.dist Modules/Setup
make -j$(grep process /proc/cpuinfo | wc -l)
make install
```
### virtualenv
```
virtualenv -p $PWD/inst/bin/python --system-site-packages --clear venv
. venv/bin/activate
```
### libboost
```
cd src
sudo apt-get source libboost-python1.49-dev
sudo apt-get build-dep libboost-python1.49-dev
cd boost*
./bootstrap.sh
./b2 -j$(grep process /proc/cpuinfo | wc -l) --prefix=$PWD/../../inst install
```
### Libtorrent and bindings
```
cd src
sudo apt-get source python-libtorrent
sudo apt-get build-dep python-libtorrent
cd libtorrent-rasterbar*
./configure --with-boost-python --with-boost=$PWD/../../inst/include/boost --with-boost-libdir=$PWD/../../inst/lib --with-boost-system=boost_system --prefix=$PWD/../../inst --enable-python-binding
make -j$(grep process /proc/cpuinfo | wc -l)
make install
cd ../../inst/lib
ln -s libboost_python.so libboost_python-py27.so.1.49.0
cd ../..
export LD_LIBRARY_PATH=$PWD/inst/lib #This may no longer be necessary
#Test that it actually works:
python -c "import libtorrent"
```

### M2Crypto
```
cd src
apt-get source python-m2crypto
sudo apt-get build-dep python-m2crypto
cd m2crypto*
python setup.py build
python setup.py install
cd ../..
#Test that it actually works
python -c "import M2Crypto"
```
### APSW
```
cd src
apt-get source python-apsw
cd python-apsw*
python setup.py install --prefix=../../inst/
cd ../..
#Test that it actually works
python -c "import apsw" 
```
### Other deps
```
easy_install netifaces nose wxpython
```

## What we run to execute probes:
```
~/systemtap/stap/bin/stap ~/systemtap/probes/logIOWrites.stp -DMAXMAPENTRIES=10000 -DSTP_NO_OVERLOAD -DMAXSTRINGLEN=4096 -DTRYLOCKDELAY=300 -DMAXSKIPPED=10000 -DMAXACTION=1000 -c "env 'LD_LIBRARY_PATH=$LD_LIBRARY_PATH' ./tribler.sh" -o ~/systemtap/probes/output/test_tid_writes.csv
```

## Error messages + solutions:

```
ERROR: The effective user ID of staprun must be set to the root user. 
```

Fix:

```
chown root:stapusr /%VENV%/staprun
chmod  04110 /%VENV%/staprun
```