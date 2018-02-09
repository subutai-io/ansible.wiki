---


## subutai_clone
subutai clone module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 clone containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| parent  |   yes  |  | |  name of parent  |
| child  |   yes  |  | |  name of child  |
| env  |   no  |  | |  env id  |
| ipaddr  |   no  |  | |  ip address  |
| token  |   no  |  | |  token  |
| kurjun_token  |   no  |  | |  kurjun token  |




#### Examples

```

# clone container
- name: clone nginx container
  subutai_clone:
    parent: nginx
    child: nginx2
    

```


---
Created by OptDyn, LLC
