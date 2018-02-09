---


## subutai_export
subutai export module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 export containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| version  |   no  |  | |  template version  |
| size  |   no  |  | |  template preferred size -- tiny, small, medium, large, huge  |
| token  |   no  |  | |  token to access private repo  |
| description  |   no  |  | |  template description  |
| private  |   no  |  | |  use private repo for uploading template  |




#### Examples

```

# export container
- name: export debian container
  subutai_export:
    container: debian
    size: tiny 
    description: foo bar


```


---
Created by OptDyn, LLC
