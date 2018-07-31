You don't always want to input the values from the terminal, so group_vars can be quite useful.
This is the example of what can be inside. All of the parameters are used in the playbooks, but 
they can also be passed through the command line. 


All the values given are here just for sake of the example. 

We consider it a bad practice to store your username and password in plain text in group var, but
to make testing easier and faster we've added it here.


## Unity vars

Contains constants for login to unity.

Unity IP address:

- `unity_ip: 192.168.70.217`

Unity username:

- `unity_username: admin`

Unity default password:

- `default_password: Password123#`

When you run first playbook, you have to set up new password for Unity:

- `unity_password: Password123!`

***

## REST-object default names

Some REST-objects need name for creation.

- `pool_name: default_pool_name`
- `lun_name: default_lun_name`
- `host_name: default_host_name`
- `nasServer_name: default_nasServer_name`

***

## Other parameters

For fileInterface creation, you need to know Unity IP port ID and IP address.

- `fileInterface_ipPort: spa_eth0`
- `fileInterface_ipAddress: 192.168.70.223`

For filesystem creation, you need to specify size in bytes:

- `filesystem_size: 5368709120` 5 GB

