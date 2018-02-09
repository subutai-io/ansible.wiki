---


## subutai_destroy
subutai destroy module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 Destroy containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |




#### Examples

```

# Destroy container
- name: Destroy nginx container
  subutai_destroy:
    container: nginx


```


---
Created by OptDyn, LLC
