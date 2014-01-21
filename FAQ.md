## Why replace all records of a resource?
When updating a resource, the Harvester will dump and replace all records. The main reason for this decision is that our community does not produce globally unique identifiers for records. Relying on identifiers local to a resource is risky; there may be duplicates or identifiers may have changed. Updating rather than dumping and replacing would eventually lead to erroneous data. Another reason for dumping and replacing is because it is more computationally expensive to discover which data have changed from one harvest to the next.

## Why use a 'buffer' schema?
When updating a resource, the Harvester will first insert all new records into a 'buffer' database schema. Once all records are successfully inserted, the Harvester will transfer them into the 'public' schema. While it is true that transactions could be used, the distributed nature of the Harvester adds complexity to the management of 'rollback' and 'commit'. A node could process data from different resources, which could be offline at any moment. We felt that adding a 'buffer' schema to the workflow keeps things clean and simple.

