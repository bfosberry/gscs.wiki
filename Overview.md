A GSCS repository is defined as a stack of related components, often reusable, and a metadata json, defining how these components interact.

### Components

A GSCS stack consists of a storage image, game server image and optional configuration, controller and watcher  images. 

#### Storage

The storage container offloads the persistent storage of the game server container. This is achieved through volume mounts. Typically a game server container is run after the relevant storage container has been started, and is run using a blanket --volumes-from argument. A storage image is non-functional, and can be one of the smaller, barebones images available, however it SHOULD have the same base as the main game server container to reduce compatibility issues. i.e. use the same base Ubuntu/Debian etc container, rather than using the image with steamcmd or the game serer binary installed.

#### Game server

This container is where the relevant game server is downloaded and executed. Ideally downloading is done during the image build stage. The game server is run in the foreground of the container, and so can be stopped using standard container signals. This should be a barebones container, configured to offload access to any components running alongside the container, but to do nothing itself, other than run the game server.

#### Configurer (optional)

This component should take a standard configuration via environment variables, and convert that information into a format readable by the game server. This data should be written to a volume, and will therefore be readable by the game sever itself. The game server should wait for a signal from this container before consuming the configuration and starting.

#### Controller (optional)

Any changes other than standard start/stop/restart/get_logs actions should be triggered against an ephemeral container. This container should exist only as long as it takes to complete the action. This container can mount volumes exposed by the primary container, and can interact with exposed ports of the primary container, however will not be running on the same filesystem since it will be in a different container. It CAN run using the same image, to gain access to any CLI tooling, however sockets local to the primary container will need to be proxied by exposed via ports. 

#### Watcher (optional)

Any information needing to be extracted from the game server in an automated fashion, e.g. generated keys, stats, etc, should be done so using a separate monitor container. As with the controller component, the watcher can have access to any volumes and exposed ports it needs, and can use the same container image, however local sockets would need to be proxied to exposed ports. A typical implementation would be to run a watcher container to sleep for 5 seconds, and the read the logs for changes parsing for keywords, or querying the remote socket of the game server for a healthcheck.

### Metadata

The metadata json file adheres the the [schema defined in this repo](https://github.com/bfosberry/gscs/blob/master/schemata/metadata.json), and describes how the game server stack is deployed, configured, controlled and monitored. It also provides basic information like maps, available mods, cpu and memory shares, and ports. For more info on the metadata file, view the [metadata documentation](Metadata)
