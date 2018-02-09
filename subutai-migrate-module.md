---


## subutai_migrate
subutai migrate module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 migrate Subutai container


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  specifies required protocol for mapping and might be http, https, tcp or udp.  |
| stage  |   yes  |  | |  migration stage --  1, prepare-data ;  2, import-data ; 3, create-dump ; 4, restore-dump; 5, unfreeze  |
| destination  |   yes  |  | |  peer destination address  |




#### Examples

```

# config container
  - name: migrate container to 192.168.0.2
    subutai_map:
      container: management
      stage: prepare-data
      destination: 192.168.0.2


```


---
Created by OptDyn, LLC
