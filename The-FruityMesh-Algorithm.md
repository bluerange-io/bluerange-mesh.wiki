## FruityMesh Algorithm
### Intro
A mesh should be able to build and manage all connections without user interaction. There is one big restriction when it comes to BLE connections. With the S130 SoftDevice from Nordic, it is possible to manage three connections as Central and one connection as Peripheral. This will lead to problems where two nodes cannot connect to each other because their one connection as a Peripheral is already taken.
![impossible](https://cloud.githubusercontent.com/assets/5893428/8719553/d6cf2854-2bac-11e5-9809-3645867c7d2e.png)

There is no way to know the size - or the participating nodes - of our mesh in advance. Distributing the presence of a node over long distances would be a bad idea because of the time it takes and the energy it costs. This means that every node can only see its surroundig nodes.

### Simulator
There is a **[[Simulator]]** available that will show you how the algorithm works. Just have a look at the `fruitymesh/sim` folder and open it in the your browser of choice.

### Node
Each node saves a few variables like network id, cluster id, cluster size and its own id. Additionally it keeps some information for each of its connections.
![saved values](https://cloud.githubusercontent.com/assets/5893428/8719749/69b0429c-2bae-11e5-8d6d-5b1706d3f23c.png)
During discovery, it broadcasts its nodeId, clusterSize and clusterId along with a few other measures in special advertising packets (**JOIN_ME** packets). It will also scan for some time to receive advertising packets of surrounding nodes. From these packets, it selects the best connection partner and connects to him.

### Clustering
Now, the real trick here is the clustering. Because every node knows the size of the cluster that it's part of, it uses this as a criteria when connecting to others. Big clusters can always decide to which nodes they want to connect and smaller clusters will have to obey. Any change in cluster size due to connection or disconnection is broadcasted through the exisiting connections.
![cluster forming](https://cloud.githubusercontent.com/assets/5893428/8719726/21f72bfa-2bae-11e5-9069-437b0999729f.png)
After a few JOIN_ME packets have been collected, these are processed in the ClusterScore function to determine the best connection partner. A node will never try to connect to a node with the same clusterId which does effectively prevent loops. 

### Handshake
After receiving the JOIN_ME packets, some time has passed and the other node might already be in another cluster or in a different state than before. This is why the two nodes will first do a handshake after connecting where they pass each other the latest information. Only one Handshake must happen at a time to prevent race conditions. Once they are satisfied with their partner, the connection can be used, otherwise it will be disconnected.

### States
The algorithm uses a state machine that switches between DISCOVERY (advertise and scan), BACK_OFF (do nothing), HANDSHAKE, and other states. This helps the node to reduce its energy usage.

### Self-Healing
Once a connection in the cluster breaks up, the smaller cluster distributes a new cluster id among its nodes. This will ultimately repair the missing connection through a similar way.
![self healing](https://cloud.githubusercontent.com/assets/5893428/8719794/bd1b0296-2bae-11e5-972d-97e5165a5d09.png)

After each connection loss, a node will increment its connection-loss-counter. This counter is used together with the nodeId to generate a clusterID, this is necessary because there might be cases where the founding node of a cluster can not join the cluster anymore if it generates the same clusterID again.

### More
Anybody interested in a much more detailed explanation of the Algorithm is welcome to take a look at [[the Algorithm in Detail]] page.