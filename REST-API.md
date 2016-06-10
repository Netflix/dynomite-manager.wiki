# REST API

The default prefix used in Dynomite Manager is as follows 

`http://localhost:8080/REST/v1/admin`

The following operations are currently implemented in [DynomiteAdmin](https://github.com/Netflix/dynomite-manager/blob/dev/dynomitemanager/src/main/java/com/netflix/dynomitemanager/resources/DynomiteAdmin.java), which is the central location for the REST calls

* `/start`: starts Dynomite
* `/stop`: stops Dynomite
* `/startstorageprocess`: starts storage process
* `/stopstorageprocess`: stops storage process
* `/get_seeds`: responds with the hostnames and tokens
* `/cluster_describe`: responds with a JSON file of the cluster level information
* `/s3backup`: forces an S3 backups
* `/s3restore`:  forces an S3 restore
* `/takesnapshot`: persist the storage data (if Redis) to the drive (based on configuration properties, this can be RDB or AOF)

# Example

`curl http://localhost:8080/REST/v1/admin/cluster_describe`