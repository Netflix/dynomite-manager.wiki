# REST API

Dynomite manager provides a REST endpoint to execute several administration commands. The default prefix used in Dynomite Manager is as follows 

`http://localhost:8080/REST/v1/admin`

The REST APIs tend to change based on the features. Below is a brief list but more accurate information can be retrieved from the [DynomiteAdmin](https://github.com/Netflix/dynomite-manager/blob/dev/dynomitemanager-core/src/main/java/com/netflix/dynomitemanager/resources/DynomiteAdmin.java).

The following operations are currently implemented in [DynomiteAdmin](https://github.com/Netflix/dynomite-manager/blob/dev/dynomitemanager-core/src/main/java/com/netflix/dynomitemanager/resources/DynomiteAdmin.java), which is the central location for the REST calls

* `/backup`: forces a [backup](https://github.com/Netflix/dynomite-manager/wiki/Backups-and-Restores)
* `/consistency`: Get information for read/write consistency
* `/cluster_describe`: responds with a JSON file of the cluster level information
* `/hashtag`: get the [hashtag](https://github.com/Netflix/dynomite/blob/dev/notes/recommendation.md#hash-tags)
* `/get_seeds`: responds with the hostnames and tokens
* `/restore`:  forces a [restore](https://github.com/Netflix/dynomite-manager/wiki/Backups-and-Restores)
* `/start`: starts Dynomite
* `/stop`: stops Dynomite
* `/startstorageprocess`: starts storage process
* `/status`: get overall information about the node
* `/stopstorageprocess`: stops storage process
* `/takesnapshot`: persist the storage data (if Redis) to the drive (based on configuration properties, this can be RDB or AOF)
* `/version`: provides Dynomite-manager's version (not fully implemented)

# Example

`curl http://localhost:8080/REST/v1/admin/status`
![screen shot 2016-07-19 at 11 42 29 am](https://cloud.githubusercontent.com/assets/4562887/16962323/eefd9390-4da5-11e6-83c3-74373e6aee87.png)

# Potential issues
By default Jetty uses the same name of the Web project as the context root - in this case, `dynomitemanager-web`. This creates a problem because end up publishing the wrong endpoint. Make sure you set the context root properly such that the URL is as above.
