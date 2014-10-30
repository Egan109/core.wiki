#Interprocess Communication (IPC)

##RMI
Key use of RMI is for communicating data between the core prediction system and the web servers. The data is serialized in order to be transmitted. RMI is used because it is a standard part of Java and the communication fast. It works for both when the processes are on the same server or when they are on different machines.

##JMS
JMS allows data to be queued. Key use of JMS is for handling AVL feeds such that the data can be received on a web server and then forwarded via a queue to the core prediction system. Also, JMS enables multiple systems to use the same feed, which is useful if want to setup multiple test systems running off of a single AVL feed.

