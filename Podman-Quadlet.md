## Podman Quadlet    

1. We automatically run the sever at container start with this command ```/openttd/openttd -D -c /openttd_data/openttd.cfg -x -g```  
1.1 - You should mount an existing config directory to ```/openttd_data```  
1.2 - If you don't mount anything data will not be saved on container restart.  
1.3 - If the mounted folder is empty the general folder structure will be filled but you will need to manually create the openttd.cfg, add the graphics set, and also should manually create any required extra configs such as  private.cfg, secrets.cfg, etc   
1.4 - If you want to load a saved map add ```Exec=<savename.sav>``` see example below.  
1.5 - Server configuration isn't covered. See official docs [Server](https://wiki.openttd.org/en/Manual/Server), [Dedicated Server](https://wiki.openttd.org/en/Manual/Dedicated%20server), [openttd.cfg](https://wiki.openttd.org/en/Archive/Manual/Settings/Openttd.cfg)

2. I've only test this on a RPI CM4. It required increasing the ShmSize. Default of 100m was very laggy. 256m should be fine, but I set it to 512m and it was smooth.  

3. Networking   
3.1 - Example below is using pasta to automatically map ports. It could be run as host instead.   
For more Podman networking options see [here](https://docs.podman.io/en/stable/markdown/podman-build.1.html#network-mode-net)

### Example: /etc/containers/systemd/users/1001/openttd.container
```
[Unit]
Description=OpenTTD Server
After=local-fs.target

[Container]
Image=docker.io/gittrekt/jgrpp-dedicated:latest
AutoUpdate=registry
ContainerName=openttd
NoNewPrivileges=true
RunInit=yes
ShmSize=512m

# User
UserNS=keep-id:uid=1001,gid=1001
User=1001
Group=1001

# storage and host resources
Mount=type=bind,source=/media/openttd,target=/openttd_data,relabel=shared,U=true
Network=pasta:--map-gw
Timezone=local

# configuration - exec will load save name
Exec=Multiplayer.sav

[Service]
Restart=always
TimeoutStartSec=900

[Install]
WantedBy=default.target
```