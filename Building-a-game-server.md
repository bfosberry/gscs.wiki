Creating a new GSCS game server involves creating a metadata json file, as well as a number of docker containers for the various components of the stack. This document will go through the process using Garrys Mod as an example game server.


### Prep

First we need to answer several questions:

1) Do we need to extract any information from the running container?

If we don't need to extract information, we don't need a watcher container. It's important to differentiate between information available with standard client admin tools, and information that needs to be directly extracted from the filesystem or served from within the game server. For example, generated teamspeak credentials need to be extracted via a watcher, however player stats on a source engine server can be extracted via rcon or the query port. You can also intentionally restrict access, like rcon, and abstract that behind watcher attributes in order to simplify the user interface.

In this example we will not need to eztract any information from the container, and therefore will not need a watcher. For an example watcher see the [teamspeak_watcher](https://github.com/bfosberry/teamspeak_watcher)

2) Do we need to execute any actions against the container?

If we don't need to execute any actions, we don't need a controller. Again, it's important to differentiate between actions performable via the standard set of exposed ports, and those needing to be done within the system. For example, changing the map via rcon can be done through the client using the standard exposed ports, however running GC on files, or using an embedded cli may need a controller to proxy the command. Once again there may be a case where the desire is to abstract the complexities of a command system like rcon, using a set of container actions. 

In this example we will not need to execute any actions against the container, and therefore will not need a controller. For an example controller, see the [teamspeak_controller](https://github.com/bfosberry/teamspeak_controller)

3) What mods do we want to support?

Many mods are downloadable using host collections via the workshop, and we will be using this as the primary method, however external game content is still something we need to attach to the server. As such the mods we will support will be CSS and TF2 content.

### Metadata

Now we can start building our metadata. 

#### Info

Most of the info fields are fairly self explanatory. The repo names can be filled in later. We'll be configuring with etcd, this is the only supported method at present. 

For shares, the simplest way to determine the shares values is to measure the resting memory and cpu usage of the container, and compare to values at a known number of users. Be aware that the resting resource usage of a fresh game server may be considerably less than one that has no active users but has been running for a while. One memory share is 1Mb of memory, and 1 cpu share is 0.1% of a cpu, which varies based on the speed of the cpu core. 

Keep in mind that shares are a guide, and are not strictly tied to the target max users for the game server. Underallocating memory may cause errors, but cpu shares are allocated based on a ratio of arbritrary shares. The base level of 0.1% of a cpu provides a common allocation point. 

For our example, this should work:

```
{
	"name": "gmod",
	"version": "0.1",
	"schema_version": "0.1",
	"docker_repo": "bfosberry/gmod-server",
	"shares": {
	    "cpu_share": 200,
	    "mem_share": 300,
	    "cpu_shares_per_slot": 50,
	    "mem_shares_per_slot": 20
	},
	"configure_with": "etcd"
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

#### Storage Image

#### Mod Images

#### Game Server Image

#### Watcher Image

#### Controller Image