For clients to be able to reach a server through DNS they
should have this in `/etc/nsswitch.conf`:
```text

hosts: files dns mymachines resolve myhostname
```
