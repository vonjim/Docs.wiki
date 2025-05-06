### SETTING UP ACCESS


From the deployer, log on to a specific node using gt: https://github.ibm.com/cloud-infrastructure/gentool 
```
# kubectl get nodes -o wide
# gt compute:1 (connect to any compute node
# gt master:1 (conenct to any master node)
# gt 10.12.255.22 (connect to specific node)
# gt 10.12.255.22 -U sysop (log on with the sysop user account)
```


Get information on a VSI using vminfo. SSH in to zonal master server 
```
/opt/compute/bin/vminfo -v <vsi_id> -n <namespace>
/opt/compute/bin/kube-vminfo
/opt/compute/bin/vmsummary
```


############ Copying file from deployer to local machine ###############





**Collect Info**
```
FL=node_name
gt $FL "sudo /usr/local/fabcon/utils/collect_info" -t 300
FFL=$(gt $FL 'find /tmp/ -name "sdn_collect_info*" -mmin -15' |egrep '^/tmp/sdn')
gt $FL "sudo chmod 644 $FFL" ;gt $FL --get $FFL
```


### Using kubectl to troublshooting at the genctl level
```
kubectl - a command line tool used for communicating with a kubernetes control plane using the kubernetess API

kubectl get <object_type> <object_id> -n <org_id> -o <output_format>
Eg
kubectl get pod xxxxxxxxx -n 0819zxxxxxx -o yaml 
kubectl get router xxxxxxxxxx -n 0819zxxxxxx -o yaml      --- This is the VPC ID as seen in ops dashboard https://opsdashboard.domain.com/ops/vpcs/r026-517add83-98aa-433b-b20b-077b08199b8b
kubectl get network xxxxxxxxxx -n 0819zxxxxxx -o yaml     --- This is the subnet information https://opsdashboard.domain.com/ops/subnets/02i7-7475c9d5-cca0-48ba-962d-a9a70d7993eb
kubectl get node xxxxxxxxxx -A -o wide
kubectl describe node xxxxxxxxxx                          --- Outputs the health status of the node useful for troubleshooting NODE NOT READY 
kubectl describe virtualmachine xxxxxxxxxx -n 0819zxxxxxx
kubectl get virtualmachine xxxxxxxxxx -n 0819zxxxxxx -o yaml --- Same output as above
kubectl logs pod-name -n kube-proxy                        --- Show logs from pod under namespace kube-proxy 
kubectl get networkacl -n 0819zxxxxxx  -o yaml              --- Show Network ACLs 
kubectl get securitygroup xxxxxxxxxxx -n 0819zxxxxxx -o yaml    --- Show Security Group information
kubectl get lb xxxxxxxxxxx -n 0819zxxxxxx -o yaml          --- Load Balancer (Must be run from a jumppod)
kubectl get lbp xxxxxxxxxxx -n 0819zxxxxxx -o yaml          --- Load Balancer Pool (jumppod)
kubectl get pgws                                            --- Public Gateways (jumppod)
```

Run from host 
```
/usr/local/fabcon/ccc get network <uuid of output from `kubectl get router`> ----- This will give all the network information at the fabcon level on a host
```

To find the interface of a VSI on a host first (useful when needing to do a TCPDUMP on a VSI)
```
# sudo virsh list|grep <VSI ID>
 
# sudo virsh domiflist VSINUMBER 

 Interface   Type     Source           Model    MAC
-------------------------------------------------------------------
 macvtap13   direct   if0200025BDC24   virtio   02:00:02:5b:dc:24
```


########## To run a TCPDUMP on a host ###########
Always set a timeout to avoid filling up space on the host
```
# sudo timeout 20  tcpdump -i <interface> -nn port 53
```

Rotating a PCAP file every 50 MB. (useful when rate of incoming packets is very high)
```
# sudo timeout 20 tcpdump -i <interface> -C 50 -w capture_file
```






