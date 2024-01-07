**VIRSH** is a command-line utility for managing VMs controlled by libvirt. Running virsh without any options opens a connection to a local hypervisor (qemu).  
**LIBVERT** is a toolkit and API to manage VMs and virtualization platforms. It includes an API, daemon (libvertd) and cmd line utility (virsh).  
**QEMU** (quick emulator) is a virtualisation suite for emulating a computers processor.  
**KVM** (kernal based vm) allows a host to run multiple VMs.  


The order of exection is as such
virsh -> libvert -> qemu -> kvm -> hardware

<img width="1026" alt="image" src="https://github.com/vonjim/Docs/assets/18043695/a92afa06-f6c2-4051-a583-b99c3493f17e">




### INSTALL KVM 
1. Check to see if hardware support virtualisation in the BIOS. If the command returns a value of 0, your processor is not capable of running KVM.  
`egrep -c '(vmx|svm)' /proc/cpuinfo`. 

2. Check if the system can use KVM acceleration.  
`sudo kvm-ok`  
If kvm-ok returns an error stating KVM acceleration cannot be used, install cpu-checker.  
`sudo apt install cpu-checker`

3. Install the VM packages  
`sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager`
   * qemu-kvm - the emulator itself
   * libvert-daemon - runs virtualization in the background
   * bridge-utils - network dependent packages
   * virt-manager - GUI for working with the VMs


### SET USER PERMISSIONS

4. Add users to the libvirt and kvm user groups in order to run virtual machines.  
`sudo usermod -aG kvm username`  
`sudo usermod -aG libvert username` 


### COMMON VIRSH COMMANDS

_NOTE: In virtualisation terminology a VM can also be refered to as a Domains_

`virsh list`                                            --- List all VMs  
`virsh nodeinfo`                                        --- Get information about the underlying host (node)  
`virsh dominfo <<VM_name>> `                            --- Get infomation about the domain/VM. 
`virsh start / reboot / shutdown <<VM_name>>`
`virsh net-start / net-create / net-list <<VM_name>>`   --- Netowrk specific operations.  
`virsh domiflist VSINUMBER`

`virsh dumpxml`                                         --- Export the config file of a running VM.  
`virsh edit`                                            --- Edit the config file of a running VM.  


### REFERENCES
List of virsh subcommands  https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/virtualization/chap-virtualization-managing_guests_with_virsh  
Kvm/qemu/libvirt install  https://octetz.com/docs/2020/2020-05-06-linux-hypervisor-setup/