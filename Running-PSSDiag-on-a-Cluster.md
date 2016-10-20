## **Running pssdiag on a cluster**

Running pssdiag needs extra steps

1. When creating the pssdiag package with DiagManager you will need to include connection info:
  - Specify the SQL Virtual Server name as Machine name
  - Specify the SQL Server instance name.  For default instance, enter "mssqlserver"
2. You need to run on the active node of the cluster.

[[/Images/cluster.png]]