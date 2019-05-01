## Disconnected by Node

The initial graph is a simple two branch graph.
```
MATCH (d)
RETURN d
```

![](https://raw.githubusercontent.com/arazmj/gdbnms/master/img/connected.png)

Let's assume that we have disconnected a node named 'Gateway 2', the query for the resulting graph can be written as 
```
MATCH (d)
WHERE d.name <> 'Gateway 2'
RETURN d
```

![](https://raw.githubusercontent.com/arazmj/gdbnms/master/img/disconnected.png)


UnionFind algorithm can be used to find out about each partition with unique id assigned to it using the following query.

> In order to use algo.unionFind you need to install neo4j-graph-algorithms plugin https://github.com/neo4j-contrib
```
CALL algo.unionFind.stream(
"MATCH (p) WHERE p.name <> 'Gateway 2' RETURN id(p) as id",
'MATCH (p1)-[f]->(p2) RETURN id(p1) as source, id(p2) as target', {graph:'cypher'})
YIELD nodeId,setId
RETURN algo.asNode(nodeId).name AS node, setId AS partitionId
```
The result is a table of of node information and the unique partition id after the node, 'Gateway 2' is disconnected.

|node|partition id|
|--|--|
|Port 1|5.0|
|Port 2|5.0|
|Port 3|5.0|
|Port 4|5.0|
|Client 3|5.0|
|Client 4|5.0|
|Port 2|13.0|
|Port 3|13.0|
|Port 4|13.0|
|Client 1|13.0|
|Client 2|13.0|
|Access Point 1|13.0|
|Mobile Client 1|13.0|
|Gateway 1|13.0|
|MPLS 1|13.0|
|INET 1|13.0|
|LTE 1|13.0|
|Data Center 1|13.0|
|AWS|13.0|
|Switch 1|13.0|
|Port 1|13.0|
|Access Point 2|5.0|
|Mobile Client 2|5.0|
|Port 1|13.0|
|Port 2|13.0|
|Port 3|13.0|
|Branch 2|5.0|
|Port 1|13.0|
|Port 2|13.0|
|Port 3|13.0|
|Branch 1|13.0|
|Switch 2|5.0|