For performance analysis we would like to use Systemtap. Since Systemtap is not trivial to install on newer Debian boxes (it was written for old Fedora distributions), I will try to keep as much of the installation documented here.

[Install DTrace](https://github.com/Tribler/tribler/wiki/DTrace-installation)<br>
[Patch and build Python](https://github.com/Tribler/tribler/wiki/Patch-and-Build-Python)<br>
[Build libdwarf as shared library](https://github.com/Tribler/tribler/wiki/Install-libdwarf-as-shared-library)<br>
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
chown root:stapusr /usr/bin/staprun
chmod  04110 /usr/bin/staprun
```