---


## subutai_restore
subutai restore module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 restore containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| backupname  |   yes  |  | |  name of container  |
| container  |   no  |  | |  name of new container  |
| date  |   no  |  | |  date of backup to be restored  |




#### Examples

```

# restore container
- name: restore debian backup tp container
  subutai_restore:
    backupname: debian
    container: new_debian 


```


---
Created by OptDyn, LLC
