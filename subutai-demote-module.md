---


## subutai_demote
subutai demote module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 demotes templates to containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| ipaddr  |   no  |  | |  IPv4 address, ie 192.168.1.1/24  |
| vlan  |   no  |  | |  VLAN tag  |




#### Examples

```

# demote template
- name: demote nginx template
  subutai_demote:
    container: nginx
    ipaddr: 192.168.1.1/24
    vlan: foo


```


---
Created by OptDyn, LLC
