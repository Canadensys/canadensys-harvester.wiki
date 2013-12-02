# Distributed Setup
## ActiveMQ
To run the canadensys-harvester in a distributed setup an [ActiveMQ](http://activemq.apache.org/) broker is required. You would also need to start ActiveMQ `activemq start`. If you need to access and manage the ActiveMQ queue, you can connect to it through a browser on a the host machine at this address `http://localhost:8161/admin/queues.jsp`.


## Nodes
You can start a canadensys-harvester node on any computer where Java (>1.6) is installed. The computer must have access to the ActiveMQ broker and the targeted database. You can start a node with the following command: `java -jar canadensys-harvester -node -brokerip 127.0.0.1`

## Initiator
The initiator is the part of the harvester that is used to initiate a job. The current implementation is controlled by a GUI (Java Swing). You should not use more than one initiator even if it would work if they are all working on different resources. But, there is no mechanism to detect that the same resource is processed more than once at the same time. You can start the initiator with the following command: `java -jar canadensys-harvester`