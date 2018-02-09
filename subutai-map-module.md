---


## subutai_map
subutai map module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 configure network map for containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| protocol  |   yes  |  | |  specifies required protocol for mapping and might be http, https, tcp or udp.  |
| internal  |   no  |  | |  peer's internal socket that should be exposed. Format should be <ip>:<port>  |
| external  |   no  |  | |  optional parameter which shows desired RH socket where internal socket should be mapped. If more than one container mapped to one RH port, those containers are being put to the same backend group. Allowed port value must be in range of 1000-65535  |
| domain  |   no  |  | |  should be only specified for http and https protocols mapping  |
| cert  |   no  |  | |  path to SSL pem certificate for https protocol  |
| policy  |   no  |  | |  balancing methods (round-robin by default, least_time, hash, ip_hash)  |
| sslbackend  |   no  |  | |  ssl backend in https upstream  |
| remove  |   no  |  | |  optional flags shows that specified mapping should be removed. If not set, "add" operation is assumed  |




#### Examples

```

# config map
  - name: map container's 172.16.31.3 port 3306 to the random port on RH
    subutai_map:
      protocol: tcp
      internal: 172.16.31.3:3306 

  - name: add 172.16.31.4:3306 to the same group
    subutai_map:
      protocol: tcp
      internal: 172.16.31.4:3306
      external: 46558


```


---
Created by OptDyn, LLC
