## Get requests
If you need info about all instances of the rest object type you need to enter **resource_type** and **fields**.
     
    get:
         resource_type: my_resource_type
         fields: {my_field_1,my_field_2,...}

If you know the **id** of the instance module can retrieve info about that instance.

    get:
         resource_type: my_resource_type
         id: my_id
         fields: {my_field_1,my_field_2,...}          

**Example**

    - name: Get lun
      commonGetPost:
        login:
          unityIP: "{{ unity_host }}"
          username: "{{ unity_username }}"
          password: "{{ unity_password }}"
        get:
          resource_type: lun
          fields: {name}


## Post requests
You should to enter **resource_type**, **action**(action name), **required** and **optional** **parameters** for the action.
     
    post:
          resource_type: my_resource_type
          action: my_action
          parameter_1: my_parameter_1
          parameter_2: my_parameter_2
          ...

**Example**

    - name: create lun
      commonGetPost:
        login:
          unityIP: "{{ unity_host }}"
          username: "{{ unity_username }}"
          password: "{{ unity_password }}"
        post:
          resource_type: storageResource
          action: createLun
          name: TestLun
          lunParameters: {pool: {id: my_pool_id}, size: my_size}
