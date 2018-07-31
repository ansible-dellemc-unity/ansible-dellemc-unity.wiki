## How to create ISCSI block access by UI
You need at least 4 objects to configure block access, that you can find in UI (API names of these objects are specified in brackets): <br> <br> **LUN** (storageResource), **Host** (host), **iSCSI Interface** (iscsiPortal) and **Initiator** (hostInitiator). <br>


### Right order of actions:

1) Go to the tab "Pools", make sure that there is at least 1 pool. (see how to create new pool on [file access wiki page](https://github.com/ansible-dellemc-unity/ansible-dellemc-unity/wiki/File-access#how-to-create-file-access-using-unisphere-vsa))
2) Go to the tab "Block" -> "iSCSI Interfaces" -> Click '+' (Add new iSCSI interface) -> Choose ethernet port, enter IP-address where to create interface and mask for this IP -> OK

3) Discover initiators:

  #### In Windows:

**Discover**:  Control Panel -> Administrative tools -> iSCSI Initiator <br>
**Configure iSCSI Initiator**:   Discovery -> Discovery Portal -> Enter the IP address the same as in p.2 <br>
**Connect to Target Portal**: Targets -> Select target -> Connect

  #### In Unix:
  `apt-get install open-iscsi` <br>
  `sudo iscsiadm -m discovery -t sendtargets -p IP` where IP = ip of your initiator, that your created. You find it in UI: Block -> ISCSI Interface -> IP Address <br>
Response of the command above is like: IP:PORT , order number, Unity IQN; Use this info to login by this command: <br>
  `sudo iscsiadm -m node --targetname "Unity IQN" --portal "IP:PORT" --login`<br><br>

3) Go to the tab "Hosts" -> Click '+' (Add a host Configuration) -> Enter name -> Choose and add Initiator from previous paragraph 
4) Go to the tab "Block" -> Click '+' (Launch the Create LUN Wizard) -> Enter name and select one pool, that is already configured -> In tab Access select your Host, that has already created in p.2 -> Next, Finish

## How to create ISCSI block access by playbook

1) You need to know IQN name, you can find it in file "/etc/iscsi/initiatorname.iscsi". Copy this name and paste into playbook task for initiator creation (field "initiatorWWNorIqn").
2) Start your playbook with all tasks for block access. A command should be like (_host_ - IP machine with EMC Unity): <br>
`ansible-playbook demo_iscsi_access.yml -e "host=192.168.70.217 username=admin password=Password123!" -c local`

## How to mount ISCSI

#### In Windows:

   Use diskmgmt.msc : Choose disk -> right click -> Initialize Disk


#### In Unix:

  Check, which disk you can mount in logs. Find them in files `/var/log/messages` OR `syslog`
  Mount this disk into your system: `sudo mkfs.ext3 /dev/your_disk `

  Now you can use ISCSI like an ordinary disk and put/get files from it. Success!

