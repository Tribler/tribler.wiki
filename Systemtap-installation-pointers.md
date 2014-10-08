For performance analysis we would like to use Systemtap. Since Systemtap is not trivial to install on newer Debian boxes (it was written for old Fedora distributions), I will try to keep as much of the installation documented here.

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

[Build Dyninst](https://github.com/Tribler/tribler/wiki/Build-Dyninst)<br>
[Build Systemtap](https://github.com/Tribler/tribler/wiki/Build-systemtap)<br>
[Building patched python virtual environment](https://github.com/Tribler/tribler/wiki/Building-patched-python-virtual-environment)


What we run to execute probes:
~/systemtap/stap/bin/stap ~/systemtap/probes/logIOWrites.stp -DMAXMAPENTRIES=10000 -DSTP_NO_OVERLOAD -DMAXSTRINGLEN=4096 -DTRYLOCKDELAY=300 -DMAXSKIPPED=10000 -DMAXACTION=1000 -c "env 'LD_LIBRARY_PATH=$LD_LIBRARY_PATH' ./tribler.sh" -o ~/systemtap/probes/output/test_tid_writes.csv

Error messages + solutions:

```
ERROR: The effective user ID of staprun must be set to the root user. 
```

Fix:

```
chown root:stapusr /%VENV%/staprun
chmod  04110 /%VENV%/staprun
```