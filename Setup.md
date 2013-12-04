# Database Setup
Postgresql database
Occurrence tables:
https://github.com/Canadensys/canadensys-data-access/blob/master/script/occurrence/occurrence_database_create_tables.sql

# Distributed Setup
Management tables
## ActiveMQ
To run the canadensys-harvester in a distributed setup an [ActiveMQ](http://activemq.apache.org/) broker is required. You would also need to start ActiveMQ `activemq start`. If you need to access and manage the ActiveMQ queue, you can connect to it through a browser on the host machine at `http://localhost:8161/admin/queues.jsp`.


## Nodes
You can start a canadensys-harvester node on any computer where Java (>1.6) is installed. The computer must have access to the ActiveMQ broker and the targeted database. You can start a node with the following command: `java -jar canadensys-harvester -node -brokerip 127.0.0.1`

## Initiator
The initiator is used to launch jobs and the current implementation is controlled by a GUI (Java Swing). You can start the initiator with the following command: `java -jar canadensys-harvester`