---


## subutai_update
subutai update module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 update containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| check  |   no  |  | |  check for updates without installation  |




#### Examples

```

# update container
- name: update nginx container
  subutai_update:
    container: nginx


```


---
Created by OptDyn, LLC
