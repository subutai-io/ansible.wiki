---


## subutai_checkpoint
subutai checkpoint module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 chekpoint/restore in user space


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| restore  |   no  |  | |  Restore checkpoint  |
| stop_container  |   no  |  | |  Stop container during checkpoint  |




#### Examples

```

# checkpoint container
- name: checkpoint nginx container
  subutai_checkpoint:
    container: nginx
    restore: false 
    stop_container: true


```


---
Created by OptDyn, LLC
