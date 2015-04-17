A GSCS repository is defined as a stack of related components, often pluggable, and a metadata json, defining how these components interact.

### Components

A GSCS stack consists of a storage image, game server image and optional controller and watcher images. 

#### Storage

The storage container offloads the persistent storage of the game server container. This is achieved through volume mounts. Typically a game server container is run after the relevant storage container has been started, and is run using a blanket --volumes-from argument. A storage image is non-functional, and can be one of the smaller, barebones images available, however it SHOULD have the same base as the main game server container.

#### Game server

This container is where the relevant game server is downloaded, configured and executed. Ideally downloading is done during the build stage. Configuration can be done via etc, consul, or environment, and from here must be written to whatever configuration file format the game server understands. The game server is run in the foreground of the container, and so can be stopped using standard container signals.

#### Controller

Any changes other than standard start/stop/restart/logs actions should be triggered against an ephemeral container. This container should exist only as long as it takes to complete the action. This container can mount volumes exposed by the primary container, and can interact with exposed ports of the container, however will not be running on the same filesystem since it will be in a different container. It CAN run using the same image, to gain access to any CLI tooling, however sockets local to the main container will need to be proxied by exposed ports. 

#### Watcher
Typical GSCS requirements look like this
* metadata.json
* Storage image
* Game server docker image
* Controller docker image
* Watcher dockerimage
