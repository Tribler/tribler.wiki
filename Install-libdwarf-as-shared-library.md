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