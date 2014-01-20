## Why replacing all records of a resource?
When updating a resource, the Haverster will replace all the records. Why not only replacing those who actually changed?
The main reason is the absence of community accepted global unique identifier for records. Relying on identifier local to a resource is a risky business. We might have duplicates or an update of the identifier itself leading to erroneous data.
Another simple reason is that, in most of the case, it's more expensive to discover which data changed than replacing all the records of the resource.