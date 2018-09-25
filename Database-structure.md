The database contains:
* one table named **backbone_index**, which has only one column called _idx_
* all the other tables contain company data given by different providers, and all these table names start with **bi_** (bi stands for (b)ackbone (i)ndex)

## backbone_index table

The matching algorithm creates clusters of companies. The clusters can have two elements (if data about the same company is found in both input data sets), or the cluster can have only one element (if data about a company is only found in one data set, that company will be put in its own cluster). 

The **backbone_index** table stores all the _cluster_id_'s given by the matching algorithm. The matching algorithm will not give the same cluster_id's whenever it is run. It will give cluster_id's starting from the next one that is specified in the configuration file (in the configuration file the maximum _idx_ (cluster_id) is usually specified). So, when more data is inserted in the database, the **backbone_index** table will also grow. The _idx_'s column values, are basically the cluster_id's returned by the matching algorithm and are used to create a connection between two or more companies.

**Note**: even though the matching algorithm creates clusters of maximum two elements, in the database, after several runs of the algorithm, we could have _connections_ (clusters) of more than two elements; this could happen when a user gives only one data set as input and the other data set will have companies extracted from the database; these companies might already be in clusters of two elements, so when a company from the new data set will be put in the same cluster as a company that was already 'connected' to another company, then, in the database we will a have a 'connection' between all three companies (a cluster of 3 companies)

## The other tables 

All the other tables are basically the data sets that were given by the providers + two extra columns given by the matching algorithm (_cluster_id_ and _link_score_). The _cluster_id_ column is a Foreign Key in the table and it references the _idx_ column from the **backbone_index** table. This is how we store the links (connections) between companies that are in the same cluster.

## Database diagram

In the diagram below the database structure containing two tables with company data and the _backbone_index_ table can be seen. Since the _cluster_id_ column is a Foreign Key, which references the _idx_ column from the _backbone_index_ table, we have a 1-to-1 relationship between a company data table and the _backbone_index_ one.

Note: the _company_id_ column, in the tables that have company data, represents the Primary key in those tables

![database_diagram](https://github.com/datagraft/interlinking-company-data-service/blob/master/documentation_files/database_diagam.png)

The diagram below is how the logical structure of the database looks like and how the links/connections between companies are stored.

![database logic structure](https://github.com/datagraft/interlinking-company-data-service/blob/master/documentation_files/database_logic_structure.png)
