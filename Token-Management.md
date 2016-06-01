Dynomite occupies the whole token range on a per rack basis. Hence, it uses a unique token in each rack (differently from Cassandra that uses unique token throughout the cluster). Therefore, tokens can repeat across racks and in the same datacenter. 

Dynomite-manager calculates the token of every node by looking at the number of slots (nodes), by which the token range is divided in the rack, and the position of the node. The tokens are then stored in an external data store along with application id, availability zone, datacenter, instance id, hostname, and elastic IP.  Since nodes are by nature volatile in the cloud, if a node gets replaced, Dynomite-manager in the new node queries the data store to find if a token was pre-generated. At Netflix, we leverage a Cassandra cluster to store this information.

For Token management, an external structured persistent data store system has to be used. This can be done by implementing the interface [IAppsInstanceFactory](https://github.com/Netflix/dynomite-manager/blob/dev/dynomitemanager/src/main/java/com/netflix/dynomitemanager/identity/IAppsInstanceFactory.java).
If you plan to use Cassandra to handle the tokens the following KEYSPACE and TABLE definitions can be used:

    CREATE KEYSPACE dyno_bootstrap WITH replication = {'class': 'NetworkTopologyStrategy', 'eu-west': '3', 'us-east': '3', 'us-west': '3', 'us-west-2': '3'}  AND durable_writes = true;

    CREATE TABLE dyno_bootstrap.tokens (
        key text PRIMARY KEY,
        "Id" text,
        "appId" text,
        "availabilityZone" text,
        datacenter text,
         "elasticIP" text,
        hostname text,
        "instanceId" text,
        location text,
        "token" text,
        updatetime timeuuid
    )

The client code can be found in [CassandraInstranceFactory](https://github.com/Netflix/dynomite-manager/blob/dev/dynomitemanager/src/main/java/com/netflix/dynomitemanager/identity/CassandraInstanceFactory.java).