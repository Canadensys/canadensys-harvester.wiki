This page assume you already read [SourceSetup](https://github.com/Canadensys/canadensys-harvester/wiki/SourceSetup) page.
# Database Setup
The Harvester uses a [Postgresql](http://www.postgresql.org/) 9 database with [PostGIS](http://postgis.net/) 2.0. You also need to active the `hstore` extension. This is done by running `CREATE EXTENSION hstore;` into your database.

Database scripts are available in the [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access/tree/master/src/main/resources/script/occurrence) project.

**Occurrence tables**

Occurrence tables are organized into 2 schema: the 'public' schema and the 'buffer' schema. The 'public' schema contains all publicly visible data. Tables in the 'buffer' schema are used while preparing, processing and validating data; their contents are migrated to tables in the 'public' schema at the completion of a successful routine. In case of processing or validation failures, only the 'buffer' schema will be affected leaving the 'public' schema untouched.

**Management tables**

To manage the different resources, the harvester's default implementation uses 2 tables. The `resource_management` table contains known resources. This table ensures uniqueness of the `sourcefileid` field, which is used as a unique key. The `import_log` table is used for information purposes but could eventually be used with the IPT RSS feed to trigger harvest events.
Management table creation [script](https://raw.github.com/Canadensys/canadensys-harvester/master/script/create_management_tables.sql).

# Configuration file
The configuration file reside inside the `config` folder of the `canadensys-harvester-ui` module. The file must be named `harvester-config.properties`. You may want to simply copy and adjust `harvester-config.properties.example` file.

# Enable logging
An example is available in the `src/main/resources` folder. The file must be named `log4j.xml` and you may want to change the location of the generated log file.

# Distributed Setup
## ActiveMQ
An [ActiveMQ](http://activemq.apache.org/) broker is required to run the canadensys-harvester in a distributed setup. You also need to start ActiveMQ `activemq start`. If you need to access and manage the ActiveMQ queue, you can connect to it through a browser on the host machine at `http://localhost:8161/admin/queues.jsp`.

## Nodes
You can start a canadensys-harvester node on any computer where Java (>1.6) is installed. The computer must have access to the ActiveMQ broker and the targeted database. You can start a node (previously [built](https://github.com/Canadensys/canadensys-harvester/wiki/SourceSetup#wiki-build-the-application)) with the following command: `java -jar canadensys-harvester-node-0.3.jar -brokerip 127.0.0.1`. 

## Manager UI
The user interface is required to start jobs. You can start the UI (previously [built](https://github.com/Canadensys/canadensys-harvester/wiki/SourceSetup#wiki-build-the-application)) with the following command: `java -jar canadensys-harvester-ui-0.3.jar`