---


## subutai_vxlan
subutai vxlan module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 configure vxlan tunnels


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| command  |   yes  |  | |  create, delete  |
| name  |   no  |  | |  tunnel name  |
| remoteip  |   no  |  | |  remote IP address  |
| vlan  |   no  |  | |  vlan name  |
| vni  |   no  |  | |  VXLAN tunnel VNI  |




#### Examples

```

# vxlan module
  - name: adding subutai vxlan tunnel
    subutai_vxlan:
      command: create
      name: vxlan1
      remoteip: 10.220.22.2
      vlan: 100
      vni: 12345
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'

  - name: adding subutai vxlan tunnel
    subutai_vxlan:
      command: delete
      name: vxlan1
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'


```


---
Created by OptDyn, LLC
