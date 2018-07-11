## How to create ISCSI block access by UI
You need at least 4 objects to configure block access, that you can find in UI: <br> **LUN** (storageResource), **Host** (host), **iSCSI Interface** (iscsiPortal) and **Initiator** (hostInitiator). <br>
API names of these objects are specified in brackets.

### Right order of actions:

1) Go to the tab "Pools", make sure that there is at least 1 pool. (see how to create new pool on file access wiki page)
2) Go to the tab "Block" -> "iSCSI Interfaces" -> Click '+' (Add new iSCSI interface) -> Choose ethernet port, enter IP-address where to create interface and mask of for this IP -> OK
3) Discover target in your operating system. 
    #### In Windows:
      **Discover:**  Control Panel -> Administrative tools -> iSCSI Initiator <br>
      **Configure iSCSI Initiator:**   Discovery -> Discovery Portal -> Enter the IP address the same as in p.2 <br>
      **Connect to Target Portal** Targets -> Select target -> Connect 
    #### In Unix:

4) Go to the tab "Hosts" -> Click '+' (Add a host Configuration) -> ...
5) Go to the tab "Block" -> Click '+' (Launch the Create LUN Wizard) -> Enter name and select one pool, that is already configured -> In tab Access select your Host, that has already created in p.2 -> Next, Finish