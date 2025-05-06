### SETTING UP ACCESS


From the deployer, log on to a specific node using gt: https://github.ibm.com/cloud-infrastructure/gentool 
```
# kubectl get nodes -o wide
# gt compute:1 (connect to any compute node
# gt master:1 (conenct to any master node)
# gt 10.12.255.22 (connect to specific node)
# gt 10.12.255.22 -U sysop (log on with the sysop user account)
```


SSH to the master server. Staging and Production management servers can be reached from the deployer server
```
# ssh mzone178
```

Validate the region you are connected to
```
# cat /etc/genesis/region
```

set the current context on the deployer to genctl or rias  to start 

**Setup commands**
```
%s/mzone2t7/mzone2g7
%s/sao1-rk151-s03/tok3-rk072-s03
kubectl config use-context <genctl>
```

Get information on a VSI using vminfo. SSH in to zonal master server 
```
/opt/compute/bin/vminfo -v <vsi_id> -n <namespace>
/opt/compute/bin/kube-vminfo
/opt/compute/bin/vmsummary
```


############ Copying file from deployer to local machine ###############

Clone the repo to the deployer
```
# git clone git@github.ibm.com:cloudlab/ipops_vpc.git
```

Run the script with the -f flag to upload file
```
# jcomiskey@tok3-qz1-sr2-rk072-s03:/repos/ipops_vpc/slack-files$ ./slack-files.sh -f <file_to_upload>
> Enter the Slack Bot Token found in 1Password
> Enter the Slack Thread URL: https://ibm-cloudplatform.slack.com/archives/C04K2B1S1RC/p1673968458236309
```

If the file is larger than 100MB, use SCP to copy from the deployer
On to the shellng server run:
```
scp jcomiskey@<hostname>:<path_to_file> .
```

Open  pylon server in browser https://us-south.pylon.softlayer.local/ and connect to the shellng server
Use the download button and select the file to download to the local machine

**Copy file from jumppod to local machine**
```
kubectl cp rias/jumpod-ipops-1668439078:LON_output.txt /Users/martinbobula/Documents/GIT3361/LON_output.txt
```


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
kubectl get router xxxxxxxxxx -n 0819zxxxxxx -o yaml      --- This is the VPC ID as seen in ops dashboard https://opsdashboard.w3.cloud.ibm.com/ops/vpcs/r026-517add83-98aa-433b-b20b-077b08199b8b
kubectl get network xxxxxxxxxx -n 0819zxxxxxx -o yaml     --- This is the subnet information https://opsdashboard.w3.cloud.ibm.com/ops/subnets/02i7-7475c9d5-cca0-48ba-962d-a9a70d7993eb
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



Generate Vault token: https://ibm-cloudplatform.slack.com/archives/GTY753KU4/p1625649587408600




Polevault 
```
# git clone git@github.ibm.com:cloudlab/ipops_vpc.git 
Create '${HOME}/.polevault_secret' secret file and paste the below in to it:

export my_production_roleid="e423218c-7fa6-3668-5927-86ac4a37ce3d"
export my_production_secret="d9c7b15f-aa44-9fec-8c1d-ce064254748f"

export my_staging_roleid="e423218c-7fa6-3668-5927-86ac4a37ce3d"
export my_staging_secret="d9c7b15f-aa44-9fec-8c1d-ce064254748f"

export my_production_europe_roleid="42142d3d-94fa-ddf5-9971-43f393dd2d76"
export my_production_europe_secret="c1960d58-a3af-2081-0c41-9f5eb1ca8315"

export my_production_apac_roleid="2b1047fe-7d00-6f0e-e3d5-6f0a5dc91d45"
export my_production_apac_secret="521e0166-c09d-7250-07f7-50b978b03603"
```

