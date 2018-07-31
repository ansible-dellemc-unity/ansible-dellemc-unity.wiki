# How to mount an NFS share on Linux

To begin with you should have a file access configuration including an nfsShare with some ip address.

For better understanding, let's call it `192.168.70.229:/NfsShare`.

Now we need to create a host and add it to our nfsShare. We can do it two ways:

## Via Unisphere
At the right-side panel press host button. Then press "+". Create a name of a host and input ip of the host (you can check your ip using `ipconfig` on Windows and `ifconfig` on Linux). You can skip the rest. Now you need to edit the nfsShare and in the "host access" tab add the created host setting the appropriate rights (e.g. read/write).

## Via playbooks
In the playbook host_create.yml you'll need to set the same parameters as if you were doing it using Unisphere: name and ip address. After that you should run the nfsShare_modify.yml and add a host there setting the access rights. To do that you will have to pass the dictionary with id of the created host to one of the following keys: 'noAccessHosts', 'readOnlyHosts', 'readWriteHosts', 'rootAccessHosts'. E.g.

`readWriteHosts: {'id': NFSShare_1}`

The rest should be done on the host itself.

First, you have to install nfs-common library (`sudo apt-get install nfs-common`). Then, go to `etc/fstab`. Here we need to add information about the mount in the following way:

`'name of the nfsShare' 'where to mount' 'what is the FS' 'access rights' 'two numeric values not so important for now'`

Let's put it in home/'user'/NFSShareFolder and give it read/write access:

**192.168.70.229:/NfsShare /home/'user'/NFSShareFolder nfs rw 0 0**

Now in the command line run:

`sudo mount -t nfs 192.168.70.229:/NfsShare`

It is possible that you will still not be able to write into share. In that case run:

`sudo chmod rw NFSShare` 

Done. The share is mounted and ready to work. 

  