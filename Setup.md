# Database Setup
The Harvester is using a [Postgresql](http://www.postgresql.org/) 9 database with [PostGIS](http://postgis.net/) 2.0.

Database scripts are available in the [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access/tree/master/src/main/resources/script/occurrence) project.

**Occurrence tables**
Occurrence tables are organized into 2 schema: the 'public' schema and the 'buffer' schema. The 'public' schema contains all the data that are publicly visible. The 'buffer' schema contains the working data where we insert the data before we process them and validate them. In case of failure, only the 'buffer' schema will be affected leaving the 'public' schema in a consistent state.

**Management tables** To manage the different resources, the harvester default implementation uses 2 tables. The `resource_management` table contains the known resources. This table ensure uniqueness of the `sourcefileid` field, which is used as unique key for resources. The `import_log` table is used for informative purpose but could eventually be used with the IPT RSS feed to trigger a harvest.
Management tables creation [script](https://raw.github.com/Canadensys/canadensys-harvester/master/script/create_management_tables.sql).

# Distributed Setup
## ActiveMQ
To run the canadensys-harvester in a distributed setup an [ActiveMQ](http://activemq.apache.org/) broker is required. You would also need to start ActiveMQ `activemq start`. If you need to access and manage the ActiveMQ queue, you can connect to it through a browser on the host machine at `http://localhost:8161/admin/queues.jsp`.


## Nodes
You can start a canadensys-harvester node on any computer where Java (>1.6) is installed. The computer must have access to the ActiveMQ broker and the targeted database. You can start a node with the following command: `java -jar canadensys-harvester -node -brokerip 127.0.0.1`

## Initiator
The initiator is used to launch jobs and the current implementation is controlled by a GUI (Java Swing). You can start the initiator with the following command: `java -jar canadensys-harvester`