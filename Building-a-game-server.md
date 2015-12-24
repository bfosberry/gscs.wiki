Creating a new GSCS game server involves creating a metadata json file, as well as a number of docker containers for the various components of the stack. This document will go through the process using Teamspeak as an example.

### Prep

First we need to answer several questions:

1) Do we need to write any configuration files for the server?

If we need to write any configuration, we'll need to provide the mechanism to do so via configuration container. The role of this container is to write the configuration to a volume, shared with the game server before the game server launches. This allows the container running the game server to be truly single purpose, and not care about translating any information about it's configuration. The written configuration should consist of configuration files and startup scripts containing the required parameters. 

In this example we will need to write the server config. For the completed container, see the [teamspeak_configurer(not yet complete)](https://github.com/bfosberry/teamspeak_configurer).

2) Do we need to extract any information from the running container?

If we don't need to extract information, we don't need a watcher container. It's important to differentiate between information available with standard client admin tools, and information that needs to be directly extracted from the filesystem or served from within the game server. For example, generated teamspeak credentials need to be extracted via a watcher, however player stats on a source engine server can be extracted via rcon or the query port. You can also intentionally restrict access, like rcon, and abstract that behind watcher attributes in order to simplify the user interface.

In this example we will need to extract any information from the container. For the completed container, see the [teamspeak_watcher](https://github.com/bfosberry/teamspeak_watcher).

3) Do we need to execute any actions against the container?

If we don't need to execute any actions, we don't need a controller. Again, it's important to differentiate between actions performable via the standard set of exposed ports, and those needing to be done within the closed system. For example, changing the map via rcon can be done through the client using the standard exposed ports, however running GC on files, or using an embedded cli may need a controller to proxy the command. Once again there may be a case where the desire is to abstract the complexities of a command system like a set of rcon commands, using container actions. 

In this example we will need to execute actions against the container.  For the completed container, see the [teamspeak_controller](https://github.com/bfosberry/teamspeak_controller).

4) What mods do we want to support?

Many mods are downloadable using host collections via the workshop, and we will be using this as the primary method, however external game content is still something we need to attach to the server. In these cases, the content exists as an additional image we mount via volumes. For teamspeak, we don't need to attach any modes, but for an example, take a look at [the CSS Content Mod for Garrys Mod](https://github.com/bfosberry/css_content).

### Metadata

Now we can start building our metadata. 

#### Info

Most of the info fields are fairly self explanatory. The repo names can be filled in later. We'll be configuring with etcd, this is the only supported method at present. 

For shares, the simplest way to determine the shares values is to measure the resting memory and cpu usage of the container, and compare to values at a known number of users. Be aware that the resting resource usage of a fresh game server may be considerably less than one that has no active users but has been running for a while. One memory share is 1Mb of memory, and 1 cpu share is a relative allotment of the available CPU cycles, which maxes out at 0.1% of a cpu core, and varies based on the speed of the cpu core. For example running a container with 500 shares by itself would give it 100% of the CPU. If another container is started with 100 shares, the initial container would get 500/(500+100)*100 % of the CPU. If the total shares get above 1000 for a single host, then it should be considered overloaded. 

Keep in mind that shares are a guide, and are not strictly tied to the target max users for the game server. Underallocating memory may cause errors, but cpu shares are allocated based on a ratio of arbritrary shares. The base level of 0.1% of a cpu provides a common allocation point. 

For our example, this should work:

```
{
	"name": "teamspeak",
	"version": "0.1",
	"schema_version": "0.1.1",
	"docker_repo": "bfosberry/teamspeak",
	"shares": {
	    "cpu_share": 200,
	    "mem_share": 300,
	    "cpu_shares_per_slot": 50,
	    "mem_shares_per_slot": 20
	}
}
```

We don't define storage, watcher or controller repos, since we don't need to persist data, extract information, or trigger actions.

#### Provides

Most of the fields are self explanatory here, the default value is the assumed value when the the data field is not set, and visibility can be used to obscure some values from the end user.

In our example, we don't have a watcher container, so no data is provided, however we expose an error field for troubleshooting or exposing errors during server startup:

```
"provides": [
    {
        "name": "Error",
        "data_type": "string",
        "key": "error",
        "default_value": "",
        "visible": false,
        "description": "If the container is in error"
    }
]
```

#### Responds To

Any actions defined for the controller are defined in `responds_to`. `name` and `key` should reflect the action, with `name` being a human readable form, and `key` and automation friendly form. The args list describes any further flags to be passed to the command. The final form executed in the controller container should be of the form

```
key --arg1.name=arg1.value --arg2.name=arg2.value
```

In our example we have no controller, and therefore no actions.

```
"responds_to": []
```

#### Requires

Any configuration parameters required by the game server are defined under `requires`. Etcd supports multiline strings as values, so it is possible to push entire config files as single configuration paramters. Similarly in situations where all possible/relevant configuration fields are known, confd can be used to write complex config files from etcd.

In our example, we cannot predict all config fields if we use steam host collections, and so it is better to provide the end user with the ability to paste in server configs.

`name` represents a human readable config parameter name, while `key` holds the config file/command line field name. The default value can be used to provide the user with suggestions, and should the user not provide a value for a required parameter, the default value can be automatically used. `customizable` indicates whether a field should primarily be used for automation.

In our example we will pass in an entire config file, along with a number of command line parameters. The api key and collection id are optional, and are only applied if present. They allow custom mods to be downloaded at runtime.

```
"requires": [
    {
        "name": "Rcon Password",
        "key": "rcon_password",
        "data_type": "string",
        "default_value": "password123",
        "required": true,
        "customizable": true,
        "description": "The server admin password, change this immediately"
    },
    {
        "name": "Map list",
        "key": "maplist",
        "data_type": "string",
        "default_value": "gm_construct\ngm_flatgrass",
        "required": true,
        "customizable": true,
        "description": "List of maps available to the server, one map per line"
    },
    {
        "name": "Map cycle",
        "key": "mapcycle",
        "data_type": "string",
        "default_value": "gm_construct\ngm_flatgrass",
        "required": true,
        "customizable": true,
        "description": "List of maps to be automatically cycled by the server, one map per line"
    },
    {
        "name": "API Key",
        "key": "apikey",
        "data_type": "string",
        "default_value": "",
        "required": false,
        "customizable": true,
        "description": "Your steam api key, used to download collections"
    },
    {
        "name": "Collection ID",
        "key": "collection_id",
        "data_type": "string",
        "default_value": "",
        "required": false,
        "customizable": true,
        "description": "Id of the steam collection to install on this server, requires an api key"
    },
    {
        "name": "Server Config",
        "key": "server_config",
        "data_type": "string",
        "default_value": "hostname \"My Garrys Mod Server\"",
        "required": true,
        "customizable": true,
        "description": "Custom server.cfg contents"
    },
    {
        "name": "Starting Map",
        "key": "map",
        "data_type": "string",
        "default_value": "gm_construct",
        "required": true,
        "customizable": true,
        "description": "Map the server should start up on"
    },
    {
        "name": "Max Players",
        "key": "max_players",
        "data_type": "integer",
        "default_value": 16,
        "required": true,
        "customizable": true,
        "description": "Maximum number of players allowed to connect to the server at a time"
    }
]
```

#### Maps

The map object is simple, with an optional image url for building interfaces on top of the specification.

Our example has two default maps. More are added by mods, which will be covered in the [mod](#mod) section, and by host collections, which cannot be predicted making the maps listing for this example incomplete.

```
"maps": [
    {
        "name": "gm_construct"
    },
    {
        "name": "gm_flatgrass"
    }
]
```

#### Mods

Mods have many of the same attributes as the top level info object. The `key` is used for directory mounting, and `type` can be used to conditionally handle certain mods differently. `versions` should list all mod versions available via standard docker repo tags, at a minimum this field should contain "latest". 

A mod can provide additional maps, which are listed here, much in the same way they are in the [maps](#maps) section. Some mods may cause additional load, so a mod can require further resource shares, additional to the standard shares.

For our example we will be adding CSS and TF2 content. Since maps are incomplete, they are omitted, however we add additional resources shares for servers with this content. Keep in mind mod shares should stack, so with values too high here, the server may over-request shares. There is no requirement for a mod to request additional shares at all.

```
"mods": [
        {
            "key": "tf2-content",
            "name": "Team Fortress 2 Content",
            "description": "Mounted content from Team Fortress 2",
            "docker_repo": "bfosberry/tf2_content",
            "type": "content",
            "versions": [
                "latest"
            ],
            "maps": [],
            "shares": {
                "cpu_share": 5,
                "mem_share": 50,
                "cpu_shares_per_slot": 0,
                "mem_shares_per_slot": 0
            }
        },
        {
            "key": "css-content",
            "name": "CounterStrike:Source Content",
            "description": "Mounted content from CounterStrike:Source",
            "docker_repo": "bfosberry/css_content",
            "type": "content",
            "versions": [
                "latest"
            ],
            "maps": [],
            "shares": {
                "cpu_share": 5,
                "mem_share": 50,
                "cpu_shares_per_slot": 0,
                "mem_shares_per_slot": 0
            }
        }
]
```

#### Ports

Finally, we need to list all inbound ports needing to be mapped. The port number listed should reflect the default port for the game server. There is no danger of port conflicts within the container since the container has complete inner port isolation.

The simplest way to discover what ports are needed is to start a game server inside a container, and run `netstat -al` to list active ports and protocols. Be aware that in some cases a single configuration entry to listen on one port, will listen to both tcp and udp traffic. Any time this happens, the safest way to deploy the server is to statically map both inner ports to the same outer port. 

In our example the ports we will be using are all standard source server ports. Because of how source servers announce and are polled, we cannot allow any dynamic ports.

```
"ports": [
    {
        "port": "27005",
        "protocol": "udp",
        "name": "Client",
        "description": "Game client port",
        "dynamic": false
    },
    {
        "port": "27015",
        "protocol": "udp",
        "name": "Host",
        "description": "Game Listen port",
        "dynamic": false
    },
    {
        "port": "27015",
        "protocol": "tcp",
        "name": "Rcon ",
        "description": "Remote console port for server admin",
        "dynamic": false
    },
    {
        "port": "27020",
        "protocol": "udp",
        "name": "SteamTv",
        "description": "Steam TV port",
        "dynamic": false
    },
    {
        "port": "26901",
        "protocol": "udp",
        "name": "VAC",
        "description": "Steam VAC port",
        "dynamic": false
    }
]
```

### Images

Now the metadata is built we can construct the various images we'll require to manage the stack.

#### Storage Image

For storage all we need is a simple container that will persist beyond a single instance of the game server container, to preserve certain files via volume mounts.

Here is a simple storage Dockerfile

```
FROM ubuntu
MAINTAINER bfosberry

VOLUME /opt/data
```

Make sure that the `FROM` repo is the same, or is from the same base as your other repos are. Also, ensure that the volumes exposed in the storage image, are suitable for your game server container. It is possible to define more specific volume mounts within the storage container, targeting specific folders on the primary container, however this makes the storage container less generic. After starting your primary container, you can symlink local folders to those within volumes which allows the use of a single storage image with multiple folder structures and different game server images.

#### Mod Images

Mod images work more or less the same way as storage images, however instead of storing and serving content, they serve read-only content.

As with the storage image, these images should share the same base, or ancestor as the main game server container.

A mod image must download the mod files as part of the Dockerfile steps during the build, or on startup, via an entrypoint script. Downloading files at startup provides a larger image, with shorter container start times.

Here is an example of serving TF2 Content for Garrys Mod directly into a /opt/mods folder on the game server container. `steam_base` is a base image with steamcmd and some dependencies installed. 

```
FROM bfosberry/steam_base
MAINTAINER bfosberry

# prep data folder
RUN mkdir -p /opt/mods/tf2-content
WORKDIR /opt/mods/tf2-content

RUN /opt/steam/steamcmd.sh +force_install_dir "/opt/mods/tf2-content/" +login anonymous  +app_update 232250 +quit
ENTRYPOINT /bin/bash
VOLUME /opt/mods/tf2-content
```

#### Game Server Image

The game server image is by far the most complex. It should:

* Install system dependencies
* Download game server files during docker build or startup
* Initialize any folders and files needed
* Set an entrypoint to a startup script
* On startup use etcd to write any config files needed
* Start the game server in the foreground
* Expose all inbound ports required
* Expose all volumes required for watchers and controllers

Dockerfile:

```
# Use a base with steamcmd and system dependencies already installed
FROM bfosberry/steam_base
MAINTAINER bfosberry

# Add a local scripts directory
ADD ./scripts /opt/server/scripts

# Use a mounted steamcmd script to install gmod
RUN $STEAMDIR/steamcmd.sh +runscript /opt/server/scripts/update_script

# Bugfix
RUN cp $SERVERDIR/bin/*.so $HOME/.steam/sdk32/; true

# Add confd templates for config files
ADD ./confd /opt/server/confd

# Set file ownership 
RUN sudo chown -R appuser:appuser /opt/

WORKDIR /opt/server

ENTRYPOINT /opt/server/scripts/start.sh

#define ports
EXPOSE 26901/udp
EXPOSE 27005/udp
EXPOSE 27015
EXPOSE 27015/udp
EXPOSE 27020/udp
```

The update_script is just a standard steam script:

```
@NoPromptForPassword 1
@ShutdownOnFailedCommand 1
login anonymous
force_install_dir /opt/server/
app_update 4020 validate
quit
```

At this point have a docker image which downloads Garrys Mod at build time. We will need to provide a set of confd templates, as well as a set of script which must include a `start.sh` script to trigger the confd run and start the game server. The start script should pass any signals on to the game server to allow docker to trigger a safe shutdown when the container is terminated.

Our `start.sh` script can simply run confd, and then start the game server. To start the game server we need to provide some config parameters like hostname, max players, ports etc. As such a script to start the game server itself will be written via confd as a script called `run`. 

```
confd -verbose -onetime -node "http://$ETCD_SERVER" -confdir /opt/server/confd/ -prefix "/_$SERVER_ID"
chmod +x /opt/server/scripts/run
run
```

In this case run simply invokes srcds_run with the correct arguments from etcd.

```
/opt/server/srcds_run -console -autoupdate -strictportbind -game garrysmod {{ if exists "/config/apikey" }} -authkey {{ getv "/config/apikey" }}{{ end }} {{ if exists "/config/collection_id" }} +host_workshop_collection {{ getv "/config/collection_id" }}{{ end }} +log on -maxplayers {{ getv "/config/max_players" }} +map {{ getv "/config/map" }} +sv_lan 0 +rcon_password "{{ getv "/config/rcon_password" }}" -strictportbind -ip 0.0.0.0 +port {{ getv "/ports/27015_UDP" }} +tv_port {{ getv "/ports/27020_UDP" }} +clientport {{ getv "/ports/27005_UDP" }} -steamport {{ getv "/ports/26901_UDP" }} 
```

For confd templates, aside from the run script, we also need a server config

```
{{ getv "/config/server_config" }}
```

Maplist

```
{{ getv "/config/maplist" }}
```

Mapcycle

```
{{ getv "/config/mapcycle" }}
```

And finally mount.cfg and mountdepots.txt to mount css/tf2 content

```
"gamedepotsystem"
{
	"tf"  {{ if exists "/mods/tf2-content/type" }} "1" {{ else }} "0" {{ end }}
	"cstrike"  {{ if exists "/mods/css-content/type" }} "1" {{ else }} "0" {{ end }}
}
```

```
"mountcfg"
{
	{{ if exists "/mods/tf2-content/type" }} "tf" "/opt/mods/tf2-content/tf" {{ end }}
	{{ if exists "/mods/css-content/type" }} "cs" "/opt/mods/css-content/cstrike" {{ end }}
}
```

All these templates have corresponding .toml confd definitions indicating which etcd keyspaces to query, and where the templates will be places in the game server directory.

The end result is a game server image that starts up, writes config dynamically based on etcd data and connected mods, and starts Garrys Mod.

Often behaviour can be abstracted into parent images to simplify the work involved in specific, yet similar game servers. The final version of the Garrys Mod image repo is more complicated and abstracted than this document suggests. View it [here](https://github.com/bfosberry/gmod_server}

#### Watcher Image

A good example of a server that requires a watcher is Teamspeak. Upon startup a set of login credentials are geneated and written to logs. The (teamspeak_watcher)[https://github.com/bfosberry/teamspeak_watcher] reads the logs and persists the credentials to etcd inside the _$SERVER_ID namespace.

The Dockerfile is based off of the same parent as the main game server, and installs some dependencies before adding the watcher script and setting an entrypoint.

The watcher script should take no arguments, run in a loop, and exit when a sigterm is sent to the process.

```
FROM bfosberry/gamekick_base
MAINTAINER bfosberry

# install etcdctl
RUN wget -O /tmp/etcd.tar.gz https://github.com/coreos/etcd/releases/download/v0.4.6/etcd-v0.4.6-linux-amd64.tar.gz
RUN tar -xzf /tmp/etcd.tar.gz -C /opt && mv /opt/etcd-v0.4.6-linux-amd64 /opt/etcd

VOLUME /opt/data

ADD watch.sh /opt/watch.sh
ENTRYPOINT ["/opt/watch.sh"]
```

All of the work is done within watch.sh, which simply sleeps, polls the logs, and updates when new information is found. View it [here](https://github.com/bfosberry/teamspeak_watcher/blob/master/watch.sh)

Garrys Mod has no need for a watcher and so none has been created.

#### Controller Image

Teamspeak also provides a good example of using a controller. Should credentials be lost, the sqlite db will essentially be locked to the admin, so recovery, or reset requires deleting the container, wiping the database, or running custom commands.

Much like the watcher, the controller is based off of the same base repo, installs some dependencies, adds the controller script, and sets it as an entrypoint.

The controller script should take arguments in the form `action --arg1=value --arg2=value`. It should execute the command requrired and then terminate with a 0 exit code.

```
FROM bfosberry/gamekick_base
MAINTAINER bfosberry

USER root
RUN apt-get update -y && apt-get install -y mysql-client

VOLUME /opt/data

ADD control.sh /opt/control.sh
ENTRYPOINT ["/opt/control.sh"]
```