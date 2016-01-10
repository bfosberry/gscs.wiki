The GSCS Metadata defines how a specific game server stack is deployed, configured, controlled, and monitored. A central schema defines the overall structure, which of these components are required, and what data types the various elements of the json should be. This document will guide creating and editing metadata files. 

### Structure

The structure of the metadata file is validated by the [central schema](https://github.com/bfosberry/gscs/blob/master/schemata/metadata.json). To verify your metadata file is valid, you can implement json validation in your infrastructure, or use simple online tools like this one: http://json-schema-validator.herokuapp.com/. To reference a specific metadata version, be sure to pull the metadata.json file from the relevant tag for your version, e.g. https://raw.githubusercontent.com/bfosberry/gscs/0.1.0/schemata/metadata.json.

#### Info

The Info section allows for configuration of general definitions, such as name, version, docker repos, resources usage, as well as how the game server stack should be configured.

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The repo name|
|version|required|The version of this repo|
|schema_version|required|Which schema version this repo adheres to|
|docker_repo|required|The docker repo for the primary game server container image|
|watcher_repo|optional|The docker repo for the watcher container image|
|controller_repo|optional|The docker repo for the controller container image|
|configure_repo|optional|The docker repo for the configuration container image|
|shares|required|The resource shares required for the container, see the documentation on [Shares](#shares)|
|configure_with|required|What method the game server should be configured with, currently only `etcd` is supported (deprecated)|

#### Shares

Shares define what resources the container needs to run, based on scale. Shares should not be used as an absolute prediction of resource usage. The accuracy of this scaled metric depends on how accurate the original metric was, and how linearly this value scales at for that game server. One memory share is one Mb or memory, and one cpu share is 0.1% of one cpu.

|Field|Required|Description|
|----------|------------|-----------|
|cpu_shares|required|How many base cpu shares should be allocated|
|mem_shares|required|How much base memory should be allocated|
|cpu_shares_per_slot|required|How many base cpu shares should be allocated per server slot|
|mem_shares_per_slot|required|How much base memory should be allocated| per server slot|

### Provides

Any information extracted from the game server container is listed here. This data will be available in via whatever mechanism is used by the watcher container.

By default it is assumed that an error message may be returned via this mechanism.

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The readable name of the provided data|
|data_type|required|The data type of the provided data (string/integer/boolean)|
|key|required|The key of the provided data, indicating where it can be accessed, should be similar to name, but not explicitly human readable|
|default_value|required|What value should be assumed should the key not be set|
|visible|required|Whether the provided data should be visible or hidden, hidden values could be used internally|
|description|optional|A description of the provided data|

### Responds To 

Any non-standard actions that can be performed against the game server, such as GC and other automated actions, are listed here. These actions are performed as single execution of an ephemeral controller container, providing the action name and any other parameters via the command line. 

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The readable name of the action|
|key|required|The key of the action, used to execute it on the controller, should be similar to name, but not explicitly human readable|
|description|optional|A readable description of the responded data|
|args|required|list of arguments the action requires to execute, see the secion on [Args](#args)|
        

#### Args

Actions can specify lists of arguments needed to execute on the controller

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The readable name of the argument|
|key|required|The key of the argument, used to execute it on the controller, should be similar to name, but not explicitly human readable|
|data_type|required|The data type of the argument (string/integer/boolean)|
|description|optional|A readable description of the argument|

### Requires 

All values needed to configure the game server are listed here. When a game server is deployed, any variables listed here must be passed as env vars in the configuration container specified in the info section. Scripting inside the container should catch when required values are not present, and handle that contingency with defaults or appropriate error messages, and write any necessary config files for the main game server container. If there are any required values, a configure container MUST be used.

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The readable name of the required value|
|data_type|required|The data type of the required value (string/integer/boolean)|
|key|required|The key of the required value, indicating where it can be accessed, should be similar to name, but not explicitly human readable|
|default_value|required|What the required value should be initialized as|
|visible|required|Whether the required field should be visible or hidden from the end user|
|description|optional|A description of the required value|

### Maps

A list of maps provided by the game server is listed here, this can be used to dynamically populate server lists and scripts, however it is possible that other maps can be added manually, or via steam host collections, which cannot be accounted for in configuration due to their dynamic nature. As such this map list should not be relied on in cases where it is possible to add other maps behind the scenes. This map list can be established to provide starting values, and seed initial rotation lists.

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The name of the map|
|description|optional|A description of the map|
|image_url|required|A url to an image of the map|

### Mods

A list of compatible, and containerized mods is listed here. Each entry should have an affiliated docker image, with the appropriate mod made available via a volume mount. When starting a game server container with mods, the mod storage container should be started first, with the primary container started after, mounting the volumes from the mod storage container. During startup,  the primary game server container should run scripts to copy/link the content to the required folders in the structure of the game server, if this needs to be initialized at all.

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The name of the mod|
|key|required|The key of the mod, indicating where it can be accessed, should be similar to name, but not explicitly human readable|
|description|optional|A description of the mod|
|docker_repo|required|The docker repo of the mod container|
|mod_type|required|The type/category of the mod|
|versions|required|A list of string versions supported by the mod|
|maps|required|A list of game maps added by this mod mod, see [Maps](#maps)|
|shares|required|The resource shared required by this mod, see [Shares](#shares)|

### Ports

Each inbound port required for the game server is listed here. Any paired ports, i.e. a port where there is both a tcp and udp bind, should be bound to the same external port. Depending on the game server, it may be necessary to statically configure ports and maintain that binding when the game server is re-created/migrated, so that bookmarked game servers are still accessible. Servers can require static port mappings, with matching inner and outer ports for routing purposes can sometimes use dynamic port allocation. This is achieved by binding the application to the same port inside the container as traffic is being routed to, and routing traffic from the standard internal port to the bound dynamic port.

|Field|Required|Description|
|----------|------------|-----------|
|name|required|The name of the port|
|description|optional|A description of the port|
|port|required|The port number|
|protocol|required|The protocol of the port, (tcp/udp/both)|
|dynamic|required|Whether the inner port needs to equal the outer port, dynamic means they don't need to match and can be dynamically assigned|