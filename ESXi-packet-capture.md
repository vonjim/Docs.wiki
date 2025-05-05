https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.networking.doc/GUID-30003897-2101-459C-81FA-FCB42313237E.html

Packet capture on EDGE port stats
```
pktcap-uw --switchport <Edge_switchport_id> --dir 2 --ip 185.170.29.254 -o /tmp/<filename.pcap>
pktcap-uw --switchport <Edge_switchport_id> --capture VnicTx,VnicRx -o /tmp/<filename.pcap>
pktcap-uw --uplink <vmnic> --capture UplinkSndKernel,UplinkRcvKernel --ng -o /tmp/<filename.pcap>
```

To find the Edge_switchport_id on ESXI host. Follow below steps
a. Login to ESXI host
b. Run `net-stats -l | grep <edge_name>`
c. Copy the portNum and use in <Edge_switchport_id> command on packet capture

To find vmnic details associated with edge, run esxtop command followed by keyword n
This will show the vmnic associated with edge. Use the vmnic under in packet capture.

Share the packet capture files to investigate further.


```
pktcap-uw --switchport 67108922 --dir 2 --ip 172.16.3.103 -o /tmp/dalhavcccuem01.eth0.pcap
pktcap-uw --switchport 67108930 --dir 2 --ip 172.16.3.104 -o /tmp/dalhavcccuvb01.eth0.pcap
```


1. esxcli network vm list | grep <NSX_Edge_name>

The step one should provide you world ID associated with NSX Edge

Example
*******
```
[root@esxi4:~] esxcli network vm list | grep Web
 2367357  VM_Web          1  f02aa442-2819-495c-a640-7cb4712f2213
```

2. Use the World ID from step 1 in following command to know its uplink VMNIC
```
esxcli network vm port list -w <world_id>
```
Example
********
```
[root@esxi4:~] esxcli network vm port list -w 2367357
   Port ID: 100663306
   vSwitch: DvsPortset-0
   Portgroup: f02aa442-2819-495c-a640-7cb4712f2213
   DVPort ID:
   MAC Address: 00:50:56:9d:57:e8
   IP Address: 0.0.0.0
   Team Uplink: vmnic7
   Uplink Port ID: 100663298
   Active Filters: vmware-sfw
[root@esxi4:~]
```


```
[root@dal12host046:~] pktcap-uw -A
Supported capture points:
        1: Dynamic -- The dynamic inserted runtime capture point.
        2: UplinkRcv -- Function to Rx packets from uplink at driver side (obsoleted).
        3: UplinkSnd -- Function to Tx packets on uplink at driver side (obsoleted).
        4: VnicTx -- Function in vnic backend to Tx packets from guest
        5: VnicRx -- Function in vnic backend to Rx packets to guest
        6: PortInput -- Port_Input function of any given port
        7: IOChain -- The virtual switch port iochain capture point.
        8: EtherswitchDispath -- Function that receives packets for switch
        9: EtherswitchOutput -- Function that sends out packets, from switch
        10: PortOutput -- Port_Output function of any given port
        11: TcpipDispatch -- Tcpip Dispatch function
        12: PreDVFilter -- Before DVFIlter capture point
        13: PostDVFilter -- After DVFilter capture point
        14: Drop -- Dropped Packets capture point
        15: VdrRxLeaf -- The Leaf Rx IOChain for VDR
        16: VdrTxLeaf -- The Leaf Tx IOChain for VDR
        17: VdrRxTerminal -- Terminal Rx IOChain for VDR
        18: VdrTxTerminal -- Terminal Tx IOChain for VDR
        19: PktFree -- Packets freeing point
        20: TcpipRx -- TcpipRX function
        21: TcpipTx -- TcpipTX function
        22: UplinkRcvKernel -- The function that receives packets from uplink dev at kernel side
        23: UplinkSndKernel -- Function to Tx packets on uplink at kernel side
        24: PreOverlayInput -- Before overlay input callback
        25: PostOverlayInput -- After overlay input callback
        26: PreOverlayOutput -- Before overlay output callback
        27: PostOverlayOutput -- After overlay output callback
        28: EtherswitchFwdCheckPolicy -- In virtual switchs forward policy check
        29: EnsPortReaderRx -- Read mbufs from an ENS port
        30: EnsPortWriterTx -- Write mbufs to an ENS port
        31: EnsPortWriterQueue -- Queue mbufs to an ENS port
        32: EnsPortWriterFlush -- Flush mbufs on an ENS port
        33: EnsPortFPORx -- Read offloaded mbuf from an ENS port
        34: EnsPortFPOTx -- Write offloaded mbuf to an ENS port
```

```
pktcap-uw --uplink vmnic1 --capture UplinkRcv --srcip 172.16.10.190 --outfile vmnic1_rcv_172.16.10.190.pcap --count 60
pktcap-uw --switchport 100671169 --dir 2 --ip 172.21.22.20 -o /tmp/dump-172.21.22.20.pcap
67116735
67116736
pktcap-uw --switchport 67116735 --dir 2 --ip 172.21.22.20 -o /tmp/dump-67116735.pcap
pktcap-uw --switchport 67116736 --dir 2 --ip 172.21.22.20 -o /tmp/dump-67116736.pcap
pktcap-uw --switchport 100671169 --dir 2 --ip 172.21.22.20 -o /tmp/dump-100671169.pcap
```

Check the integrity of the vmdk files
```
vmkfstools -x check /vmfs/volumes/my_datastore/my_disk.vmdk (log on to esxi host to find path to datastore  z)
```

Check if VM files are locked by an ESXi host
```
vmfsfilelockinfo -p /vmfs/volumes/my_datastore/my_disk.vmdk -v vcenter_ipaddr -u james.comiskey@pr.dir
```

```
vmkfstools -x check /vmfs/volumes/vsan:52be421b38b97b4e-e1195183820e7863/18098f63-bc9d-a338-c149-b496919cf758/s00vl9975843.vmdk
```
```
pktcap-uw --switchport 100663943 --dir 2 --ip 185.170.29.254 -o /tmp/test.pcap
pktcap-uw --switchport 67109504 --capture VnicTx,VnicRx -o /tmp/test.pcap
net-stats -l | grep vse-edge-dal12-7cabaa19
```