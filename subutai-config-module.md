---


## subutai_config
subutai config module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 configure containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| operation  |   yes  |  | |  <add, del> operation  |
| key  |   yes  |  | |  configuration key  |
| value  |   yes  |  | |  configuration value  |




#### Examples

```

# config container
- name: config nginx container
  subutai_config:
    container: nginx
    operation: add 
    key: foo
    value: bar


```


---
Created by OptDyn, LLC
