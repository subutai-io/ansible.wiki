---


## subutai_tunnel
subutai tunnel module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 configure network tunnel for containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| command  |   yes  |  | |  add, delete  |
| ipaddr  |   no  |  | |  IP address  |
| ttl  |   no  |  | |  Tunnels may also be set to be permanent (default) or temporary (ttl in seconds)  |
| globalFlag  |   no  |  | |  There are two types of channels - local (default), which is created from destination address to host and global from destination to Subutai Helper node.  |




#### Examples

```

# tunnel module
  - name: subutai tunnel add 10.10.0.20
    subutai_tunnel:
      command: add
      ipaddr: 10.10.0.20
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'

  - name: subutai tunnel add 10.10.0.30:8080 300 -g
    subutai_tunnel:
      command: add
      ipaddr: 10.10.0.30:8080
      ttl: 300
      globalFlag: true
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'

  - name: subutai tunnel del 10.10.0.30:8080
    subutai_tunnel:
      command: delete
      ipaddr: 10.10.0.30:8080
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'

  - name: subutai tunnel del 10.10.0.20:8080
    subutai_tunnel:
      command: delete
      ipaddr: 10.10.0.20:22
    become: true
    register: testout

  - name: dump test output
    debug:
      msg: '{{ testout }}'

```


---
Created by OptDyn, LLC
