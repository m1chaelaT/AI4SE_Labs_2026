# dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault

Package `org.dragonrider.titanvault`: Couchbase connection handling and constants.

## Key files
- `TitanVaultConnection.java` - fluent builder: `addNode`, `nodes`, `userName`/`password`, `featureBucketName`, `propertyBucketName`, `auditBucketName`, bucket passwords, `auditView`, `titanvaultEnvironment(CouchbaseEnvironment)`. Lifecycle: `initCluster()`, `initFeatureBuckets()`, `initPropertyBucket()`, `initAuditBucket()`, `getCluster()`, `getFeaturesBucket()`, `getPropertiesBucket()`, `getAuditBucket()`, `closeBuckets()`, `disconnect()`.
- `TitanVaultConstants.java` - Couchbase ports (8091 admin, 8092 API, 11210/11207/11209/11214) and default bucket/view names.

## Relations
Used by `store/*`; wraps `com.couchbase.client.java.Cluster`/`Bucket`.

## Navigation
- [parent](../AGENTS.md)
- [mapper](mapper/AGENTS.md)
- [store](store/AGENTS.md)
