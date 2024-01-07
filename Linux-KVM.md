**VIRSH** is a command-line utility for managing VMs controlled by libvirt. Running virsh without any options opens a connection to a local hypervisor (qemu).  
**LIBVERT** which is a toolkit and API to manage VMs and virtualization platforms. It includes an API, daemon (libvertd) and cmd line utility (virsh).  
**QEMU** (quick emulator) is a virtualisation suite for emulating a computers processor.  
**KVM** (kernal based vm) allows a host to run multiple VMs.  


The order of exection is as such
virsh -> libvert -> qemu -> kvm -> hardware

<img width="1026" alt="image" src="https://github.com/vonjim/Docs/assets/18043695/a92afa06-f6c2-4051-a583-b99c3493f17e">


_NOTE: In virtualisation terminology a VM can also be refered to as a Domains_

`virsh list`                                            --- List all VMs  
`virsh nodeinfo`                                        --- Get information about the underlying host (node)  
`virsh dominfo <<VM_name>> `                            --- Get infomation about the domain/VM. 
`virsh start / reboot / shutdown <<VM_name>>`
`virsh net-start / net-create / net-list <<VM_name>>`   --- Netowrk specific operations.  
`virsh domiflist VSINUMBER`

`virsh dumpxml`                                         --- Export the config file of a running VM.  
`virsh edit`                                            --- Edit the config file of a running VM.  


List of virsh subcommands
https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/virtualization/chap-virtualization-managing_guests_with_virsh



