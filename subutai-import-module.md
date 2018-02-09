---


## subutai_import
subutai import module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 This import containers to subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| container  |   yes  |  | |  name of container  |
| torrent  |   no  |  | |  use BitTorrent for downloading (experimental)  |
| version  |   no  |  | |  template version  |
| token  |   no  |  | |  token to access private repo  |




#### Examples

```

# Import container
- name: Import nginx container
  subutai_import:
    container: nginx


```


---
Created by OptDyn, LLC
