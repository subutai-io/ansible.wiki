---


## subutai_backup
subutai backup module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 backup containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| full_backup  |   no  |  | |  make a full backup  |
| stop_container  |   no  |  | |  stop container before backup  |




#### Examples

```

# backup container
- name: backup nginx container
  subutai_backup:
    container: nginx
    full_backup: true 
    stop_container: true


```


---
Created by OptDyn, LLC
