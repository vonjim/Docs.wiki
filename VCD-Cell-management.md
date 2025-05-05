List running task on a Director cell using the cell-management-tool

```
/opt/vmware/vcloud-director/bin/cell-management-tool cell -i $(service vmware-vcd pid cell) -tt
```


Quiece the cell so no new tasks can run on it
```
/opt/vmware/vcloud-director/bin/cell-management-tool cell -i $(service vmware-vcd pid cell) --quiesce true
```

Stop and start the vCloud Director Service on the cell
```
service vmware-vcd stop
service vmware-vcd status
systemctl start vmware-vcd
```

Verify the vmware-vcd service is running on the cell by looking for a line in the file
```
[ /opt/vmware/vcloud-director/logs ]# tail -f cell.log
Cell startup completed in 3m 33s
```
Verify cell URL is reachable: https://dir082a03.w082.dalpr.dir/provider/login

