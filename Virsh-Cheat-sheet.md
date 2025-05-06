**VIRSH** is a command-line utility for managing VMs controlled by libvirt. Running virsh without any options opens a connection to a local hypervisor (qemu)
**LIBVERT** which is a toolkit and API to manage VMs and virtualization platforms. It includes an API, daemon (libvertd) and cmd line utility (virsh)
**QEMU** (quick emulator) is a virtualisation suite for emulating a computers processor
**KVM** (kernal based vm) allows a host to run multiple VMs

virsh -> libvert -> qemu -> kvm -> hardware


NOTE: In virtualisation terminology a VM can also be refered to as a Domain 

```
# sudo virsh list                                            --- List all VMs
# sudo virsh nodeinfo                                        --- Get information about the underlying host (node) 
# sudo virsh dominfo <<VM_name>>                             --- Get infomation about the domain/VM
# sudo virsh start / reboot / shutdown <<VM_name>>
# sudo virsh net-start / net-create / net-list <<VM_name>>   --- Netowrk specific operations
# sudo virsh domiflist VSINUMBER                             --- Show VM interface list on the host

# sudo virsh dumpxml VSIID                                   --- Export the config file of a running VM
# sudo virsh edit                                            --- Edit the config file of a running VM
```

List of virsh subcommands
https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/virtualization/chap-virtualization-managing_guests_with_virsh 