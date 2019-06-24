## Starting

In order to start working with OrientDB you first need to connect to it. For this purpose OrientDB Connection node is used. You specify the following:
* Connection pool size
* Database URL
* Port
* Login
* Password
* Credentials. There are two type of credentials: basic - login/password pair, and KNIME credentials, which can be created for the workflow.
## Make a connection 
URL, port and type of connection are provided in one field «Database URL» in the following way:

IMAGE HERE!

Database URL has **type_of_connection:host:port** template. 

There are 3 types of connections – 
1. remote
1. plocal 
1. memory 

Description of these modes is located at https://orientdb.com/docs/last/Console-Command-Connect.html.
