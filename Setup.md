# Database Setup
Postgresql 9.1 database with PostGIS 2.0

**Occurrence tables**

https://github.com/Canadensys/canadensys-data-access/blob/master/script/occurrence/occurrence_database_create_tables.sql

**Geospatial columns**

**Management tables**

To manage the different resources, the harvester default implementation uses 2 tables. The `resource_management` table contains the known resources. This table ensure uniqueness of the `sourcefileid` field, which is used as unique key for resources. The `import_log` table is used for informative purpose but could eventually be used with the IPT RSS feed to trigger a harvest.

# Distributed Setup
## ActiveMQ
To run the canadensys-harvester in a distributed setup an [ActiveMQ](http://activemq.apache.org/) broker is required. You would also need to start ActiveMQ `activemq start`. If you need to access and manage the ActiveMQ queue, you can connect to it through a browser on the host machine at `http://localhost:8161/admin/queues.jsp`.


## Nodes
You can start a canadensys-harvester node on any computer where Java (>1.6) is installed. The computer must have access to the ActiveMQ broker and the targeted database. You can start a node with the following command: `java -jar canadensys-harvester -node -brokerip 127.0.0.1`

## Initiator
The initiator is used to launch jobs and the current implementation is controlled by a GUI (Java Swing). You can start the initiator with the following command: `java -jar canadensys-harvester`