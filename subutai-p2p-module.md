---


## subutai_p2p
subutai p2p module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 configure network p2p for containers in subutai


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| command  |   yes  |  | |  create, update, delete  |
| interface  |   no  |  | |  Interface name  |
| hash  |   no  |  | |  hash  |
| key  |   no  |  | |  key  |
| ttl  |   no  |  | |  ttl  |
| localPeepIPAddr  |   no  |  | |  localPeepIPAddr  |
| portrange  |   no  |  | |  portrange  |




#### Examples

```

# p2p module
    - name: create p2p instance 
      subutai_p2p:
        command: create
        interface: p2p-net1
        hash: swarm-12345678-abcd-1234-efgh-123456789012
        key: 0123456789qwertyu0123456789zxcvbn
        ttl: 1476870551
        localPeepIPAddr: 10.220.22.1
        portrange: 0-65535

      become: true
      register: testout
    - name: dump test output
      debug:
        msg: '{{ testout }}'

    - name: update p2p instance 
      subutai_p2p:
        command: update
        interface: p2p-net1
        hash: swarm-12345678-abcd-1234-efgh-123456789012
        key: 0123456789qwertyu0123456789zxcvbn
        ttl: 1476870551

      become: true
      register: testout
    - name: dump test output
      debug:
        msg: '{{ testout }}'

    - name: delete p2p instance 
      subutai_p2p:
        command: delete
        hash: swarm-12345678-abcd-1234-efgh-123456789012

      become: true
      register: testout
    - name: dump test output
      debug:
        msg: '{{ testout }}'


```


---
Created by OptDyn, LLC
