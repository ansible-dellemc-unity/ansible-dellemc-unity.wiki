## How to run playbooks
To run playbooks from anywhere you want, you need to edit parameter "library" in ansible.cfg on your local machine.<br>
In Unix: `/etc/ansible/ansible.cfg`
Change string with library like = "path/to/your/ansible-dellemc-unity/library"

Otherwise, you need to run playbooks from library folder, like:
`ansible-playbook ../playbooks/examples/lun_create.yml -c local`


## How to debug your module:

### Varian with using python debugger (pdb)

[Ansible Documentation. Debugging](https://docs.ansible.com/ansible/latest/dev_guide/developing_modules_general.html?highlight=debugging#debugging-local)

Steps:
1. Create JSON arguments for your module, for example
      
       {
       "ANSIBLE_MODULE_ARGS": {
               "login": {
                    "unityIP": "192.168.0.0",
                    "login": "admin",
                    "password": "Password123#"
               }
           }
       }
2. Run your module using pdb <br>
   `python -m pdb <module path> <arguments path>`
3. Look at [pdb docs](https://docs.python.org/3/library/pdb.html)

### Variant provided by Ansible

1. Read [Ansible development guideline](http://docs.ansible.com/ansible/latest/dev_guide/developing_modules_general.html)  
Pay attention, that you need cloned ansible repo to debug modules.

2. Read [Ansible developing modules general](https://docs.ansible.com/ansible/2.3/dev_guide/developing_modules_general.html)

3. You need [patch](https://github.com/ansible-dellemc-unity/ansible-dellemc-unity/commit/9dac385588a92c58498f75168fbd449d204c17a7) to be applied:
```
patch --strip=1 < ./ansible.patch
```

4. In ansible environment:
```
hacking/test-module.py --debugger='/usr/bin/python -m pdb' --module-path=lib/ansible/modules/storage/emc_unity/library/pool.py --check --args=@/home/paninn/development/ansible/my_args.json
```
where `my_args.json` is
```json
{
    "ANSIBLE_MODULE_ARGS": {
        "login": {
            "host": "10.141.52.63",
            "username": "admin",
            "password": "Password123!"
        }
    }
}
```
see [this](http://docs.ansible.com/ansible/latest/dev_guide/developing_modules_general.html#local-direct-module-testing) for more details on json creation.

5. And viola, you are in debugger stopped at the begging of your module:
```
* including generated source, if any, saving to: /home/paninn/.ansible_module_generated
* including generated module args, if any, saving to: /home/paninn/.ansible_test_module_arguments
> /home/paninn/.ansible_module_generated(4)<module>()
-> from dellemc_unity_sdk.unity import Unity
(Pdb)
```

6. Use [Python debuger commands](https://docs.python.org/2/library/pdb.html)

**And let the force be with you.**