---


## subutai_rename
subutai rename module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 Rename of container or host


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| newname  |   yes  |  | |  template version  |




#### Examples

```

# rename container
- name: rename debian container
  subutai_rename:
    container: debian
    newname: debian-test 


```


---
Created by OptDyn, LLC
