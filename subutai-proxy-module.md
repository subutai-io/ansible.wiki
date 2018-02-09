---


## subutai_proxy
subutai proxy module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 configure network proxy for containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| command  |   yes  |  | |  create, update, delete  |
| vlan  |   no  |  | |  VLAN name  |
| domain  |   no  |  | |  add domain to VLAN  |
| host  |   no  |  | |  add host to domain on VLAN  |
| policy  |   no  |  | |  set load balance policy (rr|lb|hash)  |
| file  |   no  |  | |  pem certificate file  |




#### Examples

```

# proxy module
  - name: add domain example.com to 100 vlan
    subutai_proxy:
      command: add
      vlan: 100
      domain: example.com
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'

  - name: add domain example.com to 100 vlan
    subutai_proxy:
      command: add
      vlan: 100
      host: 10.10.0.20
    become: true
    register: testout
  - name: dump test output
    debug:
      msg: '{{ testout }}'

  - name: delete domain example.com
    subutai_proxy:
      command: delete
      vlan: 100
      domain: example.com
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'

  - name: delete host 10.10.0.20
    subutai_proxy:
      command: delete
      vlan: 100
      host: 10.10.0.20
    become: true
    register: testout
  - name: dump test output
    debug:
      msg: '{{ testout }}'



```


---
Created by OptDyn, LLC
