## Titan01 as NIS server 

[manual for ubuntu16.04](https://www.server-world.info/en/note?os=Ubuntu_16.04&p=nis)


## Fix an issue
this will run with some error:
```
Running /var/yp/Makefile...
make[1]: Entering directory '/var/yp/seunglab'
Updating passwd.byname...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating passwd.byuid...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating group.byname...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating group.bygid...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating hosts.byname...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating hosts.byaddr...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating rpc.byname...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating rpc.bynumber...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating services.byname...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating services.byservicename...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating netid.byname...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating protocols.bynumber...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating protocols.byname...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating netgroup...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating netgroup.byhost...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating netgroup.byuser...
failed to send 'clear' to local ypserv: RPC: Port mapper failureUpdating shadow.byname... Ignored -> merged with passwd
make[1]: Leaving directory '/var/yp/seunglab'
```

restart some service fixed this:

    systemctl restart portmap ypserv

## Configure in slaves

[slave configuration](https://www.server-world.info/en/note?os=Ubuntu_16.04&p=nis&f=2)

seems that we still need old setting, not sure which one take effect.

[some useful other steps](https://help.ubuntu.com/community/SettingUpNISHowTo)


Edit /etc/yp.conf and add the line:

```
ypserver 123.45.67.89
ypserver 987.65.43.21
```

Where 123.45.67.89 and 987.65.43.21 are the NIS servers.


It is probably a good idea to then add a portmap line to /etc/hosts.allow for security reasons:

    portmap : <NIS server IP address>


restart both portmap and NIS

    sudo systemctl restart portmap nis