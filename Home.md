Welcome to the ansible-dellemc-unity wiki!

## How to debug your module:
1. Read [Ansible development guideline](http://docs.ansible.com/ansible/latest/dev_guide/developing_modules_general.html)  
Pay attention, that you need cloned ansible repo to debug modules.

2. Read [Ansible developing modules general](https://docs.ansible.com/ansible/2.3/dev_guide/developing_modules_general.html)

3. You need [patch](https://github.com/SPBSTUandDELLEMC-unity-ansible/ansible-dellemc-unity/blob/petrov/test-module.patch) to be applied to `hacking/test-module`:
```
patch --strip=1 < ./hacking/test-module.patch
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