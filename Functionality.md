## Features
- Automeshing with the FruityMesh algorithm
- UART Terminal to execute commands with a list of arguments (see [[Usage]])
- Debug Logger with support for filtering log tags
- Buffered Packets, either reliable or unreliable (WRITE_CMD, WRITE_REQ)
- Modular structure with persistent module configurations
- AdvertisingModule for custom broadcast messages
- StatusReporterModule for monitoring the nodes
- ScanReporterModule to filter incoming messages


## FruityMesh Algorithm
### Intro
A mesh should be able to build and manage all connections without user interaction. There is one big restriction when it comes to BLE connections. With the S130 SoftDevice from Nordic, it is possible to manage three connections as Central and one connection as Peripheral. This will lead to problems where two nodes cannot connect to each other because their one connection as a Peripheral is already taken.
![impossible](https://cloud.githubusercontent.com/assets/5893428/8719553/d6cf2854-2bac-11e5-9809-3645867c7d2e.png)

There is no way to know the size - or the participating nodes - of our mesh in advance. Distributing the presence of a node over long distances would be a bad idea because of the time it takes and the energy it costs. This means that every node can only see its surroundig nodes.

### Node
Each node saves a few variables like network id, cluster id, cluster size and its own id. Additionally it keeps some information for each of its connections.
![saved values](https://cloud.githubusercontent.com/assets/5893428/8719749/69b0429c-2bae-11e5-8d6d-5b1706d3f23c.png)
During discovery, it broadcasts its nodeId, clusterSize and clusterId along with a few other measures in special advertising packets (**JOIN_ME** packets). It will also scan for some time to receive advertising packets of surrounding nodes. From these packets, it selects the best connection partner and connects to him.

### Clustering
Now, the real trick here is the clustering. Because every node knows the size of the cluster that it's part of, it uses this as a criteria when connecting to others. Big clusters can always decide to which nodes they want to connect and smaller clusters will have to obey. Any change in cluster size due to connection or disconnection is broadcasted through the exisiting connections.
![cluster forming](https://cloud.githubusercontent.com/assets/5893428/8719726/21f72bfa-2bae-11e5-9069-437b0999729f.png)
After a few JOIN_ME packets have been collected, these are processed in the clusterScore funtion to determine the best connection partner. A node will never try to connect to a node with the same clusterId which does effectively prevent loops. 

### Handshake
After receiving the JOIN_ME packets, some time has passed and the other node might already be in another cluster or in a different state than before. This is why the two nodes will first do a handshake after connecting where they pass each other the latest information. Only one Handshake must happen at a time to precent race conditions. Once they are satisfied with their partner, the connection can be used, otherwise it will be disconnected.

### States
The algorithm uses a state machine that switches between DISCOVERY (advertise and scan), BACK_OFF (do nothing), HANDSHAKE,.... 

### Self-Healing
Once a connection in the cluster breaks up, the smaller cluster distributes a new cluster id among its nodes. This will ultimately repair the missing connection through a similar way.
![self healing](https://cloud.githubusercontent.com/assets/5893428/8719794/bd1b0296-2bae-11e5-972d-97e5165a5d09.png)

### More
There are more aspects to the algorithm than described in this short summary. More information will be available.

## Battery Consumption
Take a look at [[Battery Consumption]] in order to get an idea of the achievable battery runtimes with Fruitymesh.