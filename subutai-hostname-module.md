---


## subutai_hostname
subutai hostname module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 change hostname of container or host


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| newname  |   yes  |  | |  template version  |




#### Examples

```

# hostname container
- name: hostname debian container
  subutai_hostname:
    container: debian
    newname: debian-test 


```


---
Created by OptDyn, LLC
