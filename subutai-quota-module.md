---


## subutai_quota
subutai quota module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 set quotas for Subutai container


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| resource  |   yes  |  | |  cpu, cpuset, ram, disk, network  |
| set  |   yes  |  | |  set quota for the specified resource  |
| threshold  |   yes  |  | |  set alert threshold  |




#### Examples

```

# set quotas for container
- name: set quota nginx container
  subutai_quota:
    container: nginx
    resource: cpu 
    set: 80
    threshold: 70


```


---
Created by OptDyn, LLC
