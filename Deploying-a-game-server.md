To deploy a GSCS compatible game server, take a look at the metadata.json file. It should list any docker containers needed, any configuration parameters, ports, etc. Lets throw up all components in order, feel free to ignore any undefined components, such as watcher and controller, and keep in mind mods are optional.

Instructions will be laid out using basic docker commands to launch the stack, with assumed naming and examples of how to pull metadata values using the jq tool.

### Setup

We'll be using a configure container to write config files, and pass a `SERVER_ID` with an unique id for this game server into each container.

### Config

Before we start any containers, we need to set up our configuration.

```
$ jq .requires ./metadata
....
  {
    "description": "Maximum number of players allowed to connect to the server at a time",
    "customizable": true,
    "required": true,
    "default_value": 16,
    "type": "integer",
    "key": "max_players",
    "name": "Max Players"
  }

```

We'll start by writing an env file with the configuration we require.

```
$ echo "MAX_PLAYERS=12" > config.env 
```

### Ports

We'll need to provide port information to the inner container, so it knows what port to bind to.

```
$ jq .ports ./metadata
...
  {
    "dynamic": false,
    "description": "Steam VAC port",
    "name": "VAC",
    "protocol": "udp",
    "port": "26901"
  }
```

For dynamic ports, you can allow a random port to be assigned by docker, however for non-dynamic ports, you need to pick a port ahead of time, assign it as both the inner and outer ports, and provide the port information to the container via etcd.

Here is an example of setting up port 26901 UDP for non-dynamic mapping via selected port 34350, but allowing 27000 to be dynamically mapped, by reverse mapping the selected dynamic port.

```
$ etcdctl --peers=$ETCD_SERVER set /_$SERVER_ID/ports/26901_UDP 34350
$ etcdctl --peers=$ETCD_SERVER set /_$SERVER_ID/ports/27000_UDP 27000
```

This must be done for each value, and, as with any of these steps, can be done programatically. This information is only used by the game server within the container to correctly bind, the actual port mapping is done later.

### Storage

The first component we need is storage, this is defined under /info/storage_repo, which is optional. If this is the case, you can assume there is no storage requirement, and skip this step, omitting --volumes_from $STORAGE in later steps. If storage is separate it allows us to stop and delete the game server container itself, and still expect the etcd and persisted files to remain in the storage container. When the game server container is next started and run, the data, such as config and maps, will still be available.

```
$ STORAGE_REPO=`jq .info.storage_repo. ./metadata.json`
$ docker run -d --name "$SERVER_ID-storage" $STORAGE_REPO
```

If persistence beyond the life of the storage container is necessary, be sure to mount required volumes to the host also. By using a S3 container as a storage_repo, for example, your data can be persisted beyond even the volume.

```
$ mkdir -p /opt/data/$SERVER_ID
$ docker run -d --name "$SERVER_ID-storage" -v /opt/data/$SERVER_ID/:/data $STORAGE_REPO
```

The storage container should exit with code 0 after being run and remain stopped. 

### Mods

For any mods you are running on this game server, you'll need to start up mod storage containers in the same way

```
$ jq .mods. ./metadata.json
...
 {
    "shares": {
      "mem_shares_per_slot": 0,
      "cpu_shares_per_slot": 0,
      "mem_share": 50,
      "cpu_share": 5
    },
    "maps": [],
    "versions": [
      "latest"
    ],
    "type": "content",
    "docker_repo": "bfosberry/css_content",
    "description": "Mounted content from CounterStrike:Source",
    "name": "CounterStrike:Source Content",
    "key": "css-content"
  }

$ docker run -d --name "css-content" bfosberry/css_content
```

Mod volumes can be shared between various game servers on the same host or volume network, so one mod volume can be shared between many game servers.

The mod storage container should exit and remain stopped.

### Game Server Container

The main game server container is the most complicated container to run. You'll need to mount volumes from storage and from any mod containers, as well as providing it with SERVER_ID and ETCD_SERVER so it can pull its configuration.

The basic command to start the container is as follows:

```
GAME_SERVER_IMAGE=`jq .info.docker_repo ./metadata.json`
$ docker run -d --name=$SERVER_ID $GAME_SERVER_IMAGE
```

We will also need to mount volumes from the storage and mod containers:

```
--volumes_from $SERVER_ID-storage --volumes-from css-content
```

In order for the game server to configure itself it needs access to the etcd store, as well as it's ID. We provide this data through standard env variables, and allow scripts inside the container to handle configuration.

```
-e ETCD_SERVER=$ETCD_SERVER -e SERVER_ID:$SERVER_ID
```

Part of this will be mapping ports between the container and the host machine. Required ports are listed in the metadata, and should have been established via etcd previously:

```
$ jq .ports. ./metadata.json
...
  {
    "dynamic": false,
    "description": "Steam VAC port",
    "name": "VAC",
    "protocol": "udp",
    "port": "26901"
  }
```

This required the addition of some `-p` flags to specify ports:

```
-p 26901/udp  #dynamic
```

```
-p 34350:27000/udp #static
```

At this point, with all the required arguments present, your game server should start

### Watcher

Starting a watcher is a little simpler, check the metadata for the the watcher repo, if a value is set you'll need to start it

```
WATCHER_IMAGE=`jq .info.watcher_repo ./metadata.json`
$ docker run -d --name=$SERVER_ID-watcher $GAME_SERVER_IMAGE
```

Add to this command the main container volumes:

```
--volumes-from $SERVER_ID
```

And also the same env variables as the main container:

```
-e ETCD_SERVER=$ETCD_SERVER -e SERVER_ID:$SERVER_ID
```

The watcher should not need any ports. Once you start the watcher container it should run in the background and report any information (provides) it can pull from the game server container via etcd:

```
$ jq .provides. ./metadata.json
...
	{
	    "name": "Error",
	    "data_type": "string",
	    "key": "error",
	    "default_value": "",
	    "visible": false,
	    "description": "If the container is in error"
	}
```

This data will be available in etcd at `/_$SERVER_ID/info/error`

### Controller

The controller should only be run when an action (responds_to) is to be performed against the game server. When an action is executed, a controller container is started just for this action, and is deleted after the action is complete.

```
$ jq .responds_to. ./metadata.json
...
    { 
      "name": "Decom",
      "key": "decom",
      "args": [ 
                {
                    "name": "force",
                    "data_type": "boolean"
                }
	  ]
    }
```

We can run the controller with --rm to delete it once it has completed execution and add the required arguments:

```
CONTROLLER_IMAGE=`jq .info.controller_repo ./metadata.json`
$ docker run -t --rm --name=$SERVER_ID-controller $GAME_SERVER_IMAGE decom --force true
```

As before we'd need to make sure we provide the same env and volumes:

```
--volumes-from $SERVER_ID
-e ETCD_SERVER=$ETCD_SERVER -e SERVER_ID:$SERVER_ID
```

### Monitoring

If your game server container stops, be aware it may be a regular game server crash, you may want to set it to auto-restart, or wrap your game server in sighup. Your watcher should constantly run, but sleep an appropriate ammount of time between checks. 
### Shutting down

Due to the volume sharing you need to stop and remove containers in the opposite order they were started in: Watcher -> Game Server -> Storage. If a mod container is being used by another server, you may get an error when trying to remove it. 

