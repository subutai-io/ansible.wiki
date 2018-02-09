---

### Requirements

* requests



## subutai_registerrh
subutai register RH from Peer module

  * Synopsis
  * Options
  * Examples

#### Synopsis
 Peers with management installed can have Resource Hosts (RH) join the peer by being register.


#### Options

| Parameter     | required    | default  | choices    | comments |
| ------------- |-------------| ---------|----------- |--------- |
| command  |   yes  |  | |  options are approve, remove  |
| id  |   no  |  | |  ID is the UUID (PGP fingerprint) of the RH  |
| console  |   no  |  | |  The URL of subutai console to be registered  |
| username  |   no  |  | |  Console username  |
| password  |   no  |  | |  Console password  |




#### Examples

```

# register rh module
    - name: register rh instance 
      subutai_registerrh:
        command: approve
        id: 9DBBA0ADFF947AF883ECBD93149F221EEE54C7YD
        console: https://192.168.0.100:9999
        username: admin
        password: secret

      become: true
      register: testout
    - name: dump test output
      debug:
        msg: '{{ testout }}'

    - name: register rh instance 
      subutai_registerrh:
        command: remove
        id: 9DBBA0ADFF947AF883ECBD93149F221EEE54C7YD
        console: https://192.168.0.100:9999
        username: admin
        password: secret

      become: true
      register: testout
    - name: dump test output
      debug:
        msg: '{{ testout }}'


```


---
Created by OptDyn, LLC
