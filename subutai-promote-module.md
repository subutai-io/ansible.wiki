---


## subutai_promote
subutai promote module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 promotes container to template in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| source  |   no  |  | |  set the source for promoting  |




#### Examples

```

# promote template
- name: promote nginx template
  subutai_promote:
    container: nginx


```


---
Created by OptDyn, LLC
