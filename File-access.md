# How to create file access

To create file access at least you need folowing REST objects:

* pool
* nasServer
* filesystem
* nfsShare/cifsShare
* host
* nfsServer/cifsServer
* fileInterface

Anyway you should create pool and host, that allows you to connect to your share.

## How to create file access using Ansible

Firstly, you need to setup group_vars. Look at ["setup group_vars" page](https://github.com/ansible-dellemc-unity/ansible-dellemc-unity/wiki/Setup-group_vars).

All the parameters to run playbooks are listed in group_vars or can be passed from terminal (look at [Ansible documnetation](https://docs.ansible.com/ansible/2.5/user_guide/playbooks_variables.html) for more)

`ansible-playbook <playbook_name> -e "key=value"`

Then go to your project root directory.

There are two ways to create file access:

#### First way (simple)

Execute `ansible-playbook playbooks/complex/demo_file_access.yml`

This playbook contains creation of

* pool on 2 disks,
* nasServer
* nfsServer
* fileInterface
* filesystem
* nfsShare

#### Second way (optional configuration)

Execute list of playbooks step by step:

* `ansible-playbook playbooks/rest_objects/pool/pool_create.yml`
* `ansible-playbook playbooks/rest_objects/nasServer/nasServer_create.yml`
* `ansible-playbook playbooks/rest_objects/nfsServer/nfsServer_create.yml`
* `ansible-playbook playbooks/rest_objects/fileInterface/fileInterface_create.yml`
* `ansible-playbook playbooks/rest_objects/filesystem/filesystem_create.yml`
* `ansible-playbook playbooks/rest_objects/nfsShare/nfsShare_create.yml`

## How to create file access using Unisphere VSA
Will be added later