## YAML files
The start of a YAML file contains --- to indicate its YAML
Lists items are separated with a -
Dictionary key value pairs are seperated by a :

To read an write yaml files in python use yaml.load(f) and yaml.dump(list[])

```
---
- hosts: test 
  gather_facts: false			--- Gathers information about the system it's provisioning. These are called Facts, and include a wide array of system information such as the number of CPU cores, available ipv4 and ipv6 networks, mounted disks, Linux distribution and more.
  connection: local
  

   - name: Install Nginx
     apt: pkg=nginx state=installed update_cache=true
     notify:
      - Start Nginx

  handlers:
   - name: Start Nginx
     service: name=nginx state=started
	 
	 
  vars_files: 
   - group_vars/pry_vars
   
  vars_prompt:
   - name: username
     prompt: "Username"
     private: no
     default: james.comiskey
   - name: password
     prompt: "Password"
     private: yes
     
  vars:
    cli:
      host: "{{ inventory_hostname }}"
      username: "{{ username }}"
      password: "{{ password }}"
  
  tasks:
    - name: RUN "SHOW QOS INTERFACES"
      ios_command:
        provider: "{{ cli }}"
        commands: show ip int br
      register: output

    - name: Display output
      debug: msg="{{output.stdout_lines}}"
      when: output.stdout[0] != ""

```



## ANSIBLE

Ansible playbooks are witten in YAML 
Playbook: A set of plays to be performed within a playbook
Play: A set of tasks to perform on some devices
Task: The task being performed

You can run a playbook to check if any changes will be made
```
# ansible-playbook playbook.yml --check
```

Password can be placed in a password.yaml file and encrypted wit ansible vault
```
# ansible-vault encrypt passwords.yml
```

To run the ansible playbook, you need to prompt a vault password 
```
# ansible-playbook create_vlans.yml  --ask-vault-pass
```


### Ansible folder structure
```
./ansible.cfg           --- Includes link to 
./inventory
./playbook.yml
./group_vars/		--- Folder defining common variables used across all devices
./host_vars/ 		--- Folder defining variables specific to hosts
./roles/ 		--- Folder containing jinja templates specific to each role the device or group inherits
```


```
---
- hosts: local
  vars:
   - docroot: /var/www/serversforhackers.com/public			--- docroot var used as a file destination below
  tasks:
   - name: Add Nginx Repository
     apt_repository: repo='ppa:nginx/stable' state=present
     register: ppastable						--- Register records the result of the task

   - name: Install Nginx
     apt: pkg=nginx state=installed update_cache=true
     when: ppastable|success						--- A conditional statement that executes the task if the output from the the regsiter was success
     register: nginxinstalled
     notify:														
      - Start Nginx

   - name: Create Web Root
     when: nginxinstalled|success
     file: dest={{ '{{' }} docroot {{ '}}' }} mode=775 state=directory owner=www-data group=www-data
     notify:							        --- This notifies any Handler named "Start Nginx" after the Task is run.
      - Reload Nginx	

  handlers:								--- A handler is just like a task, except it gets called by another task. This is ONLY called when the task is run.
   - name: Start Nginx
     service: name=nginx state=started					---	Service module is used to stop, start, restart or reload system services

    - name: Reload Nginx
      service: name=nginx state=reloaded
```	  
	  
	  
### ROLES:

Roles allow us to organise tasks and data to execute a task, in one coherent structure. 
```
./roles/role_name/
	./files						--- List of files we want to copy to the target server
	./handlers/main.yml				--- Lists all the handlers that will be called by the task
	./meta/main.yml					--- Contains role metadata, including dependancies. The dependancy roles get called first.
	./templates					--- Contains template jinja files 
	./tasks/main.yml
	./vars/main.yml					--- Lists variables to use for this role
```

When a role is called, a ansible looks for a main.yml file in each folder


### FACTS:
Gathers information about the system it's provisioning. These are called Facts, and include a wide array of system information such as the number of CPU cores, available ipv4 and ipv6 networks, mounted disks, Linux distribution and more.
Ansible facts all start with anisble_ and are globally available for use any place variables can be used: Variable files, Tasks, and Templates.


### VAULT:
Ansible vault is used to encrypt our variable files which may contain password or sensitive information

Create a variable file
```
# ansible-vault create vars/main.yml
```
