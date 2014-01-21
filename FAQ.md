## Why replace all records of a resource?
When updating a resource, the Harvester will dump and replace all records. Why not just replace records that have changed?
The main reason is that our community does not produce globally unique identifiers for records. As a result, relying on identifiers local to a resource is risky; there may be duplicates or identifiers themselves may have been updated, leading to erroneous data.
Another reason for not updating records is that, in most cases, it's more computationally expensive to discover which data have changed from one harvest to the next than it is to simply dump and replace all its records.

## Why use a 'buffer' schema?
When updating a resource, the Harvester will insert all new records in a 'buffer' database schema and transfer all of them into a 'public' schema once all the records are successfully inserted . Why not just use the 'public' schema with transactions?
It is true that use a transaction with 'commit' if successful or 'rollback' if something went wrong is a possibility. But, the distributed nature of the Harvester adds a complexity to manage the 'rollback' and 'commit' among all nodes. Added to the fact that a node could process data from different resources and also that it may be put offline at any moment, we felt a 'buffer' schema allows to keep things clean and simple.

