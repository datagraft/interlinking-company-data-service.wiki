# Server Application

## Overview

![](https://github.com/datagraft/interlinking-company-data-service/blob/master/documentation_files/backbone_app_diagram.png)

The server application is composed of 4 files:
* **api.py**: this file represents the API of the server
* **backbone.py**: this file contains the Backbone class that is used for almost all the back end functionality
* **utilities.py**: this file is a Python module, where a lot of 'helper' functions are defined; these functions are used both by the _Backbone_ class and, some, by the _API_
* **dedupe_interlinking_data.ipynb**: this Jupyter notebook file contains the Dedupe matching algorithm

## Input files needed by the algorithm


## API

The API exposes several HTTP endpoints, all of them being GET or POST requests.

### `/upload`

This is both a POST and a GET method:
* if it is used as a POST method, the user can upload one or more files at a time, and the files are stored in the server
* this request can be used as a GET method only if it is accessed from the browser; this is because when the URL is accessed from the browser, the method will return HTML code that enables the user to search for a file in the file system and upload it to the server 

### `/files/<filename>`

This URL is a GET request. The user can download a file from the server if he/she accesses this URL and replacing  `<filename>` with the actual name of the file he/she wants to retrieve.

### `/search/company/thoroughfare/<thoroughfare>`

**thoroughfare** represents the street address in the euBusinessGraph ontology (more info can be found [here](http://eubusinessgraph.eu/wp-content/uploads/2018/04/D2.1_v1.1.pdf))

This URL is a GET request that will return all the companies, stored in the database, whose street address (thoroughfare) is the one specified instead of `<thoroughfare>` in the URL

### `/search/company/legal_name/<legal_name>`

**legal_name** represents the name of the company (more info can be found [here](http://eubusinessgraph.eu/wp-content/uploads/2018/04/D2.1_v1.1.pdf))

This URL is a GET request that will return all the companies, stored in the database, whose name (legal_name) is the one specified instead of `<legal_name>` in the URL

### `/create_uncertain_pairs_file`

This URL is a POST request that will create a binary file, on the server, called **uncertain_pairs_file**, and will contain a list of 200 pairs of companies, that the Dedupe matching algorithm is unsure about. These pairs are used by the users (in the client application) to create a training file for the matching algorithm. The users will have to label the examples, i.e., will say which pair of companies is a match (if the two companies refer to the same company) and which pair of companies is not a match (if the two companies refer to different companies).

### `/run_algorithm`

This URL is a POST request, which will start running the main algorithm (matching companies + inserting them in the database). It assumes all the necessary files were uploaded beforehand.

The execution flow is the next one:
1. Creates Backbone object (which will create the configuration file for Dedupe)
2. If the user has not provided the 2nd input data set, then a temporary file (data set), which will contain companies extracted by _'jurisdiction'_ from the database, will be created using the Backbone object
3. Execute the Jupyter notebook (run all its cells)
4. If a data set with companies from the database was created, and the matching algorithm created links between the new companies and the ones from the database, then, the algorithm will update the _cluster_ids_ of the new companies that matched with the existing companies. The matching algorithm assigns _cluster_ids_ (to the new clusters) that are not in the _backbone_index_ table. This is why, in case old companies are in the same cluster with new companies, we need to update that _cluster_id_ to be the one that the company that was already in the database has.
5. Insert the new _cluster_ids_ into the _backbone_index_ table
6. Create table(s) in the database and insert the data set(s) resulted from the Dedupe matching algorithm.
7. Remove all the files that were used in the process, except for the configuration file provided by the user. We do not remove this file, because if the user would like to see some results, that are stored in the database, it will need 
to provide again the configuration file (since the system needs the database configuration data). So, we leave it there for convenience. 

## Backbone class

The Backbone class incorporates the main logic of the server application and it can do the following things:
* create a data set with companies from the database extracted by _jurisdiction_
* extract the maximum _idx_ (_cluster_id_) from the _backbone_index_ table
* create the configuration file for the Dedupe matching algorithm
* execute cells from the Jupyter notebook where the Dedupe matching algorithm is
* search the database for a value in a certain field; e.g. it can search in the database for all the companies whose names are _SINTEF_ or have in their names _SINTEF_

Note: the Backbone class has some hard coded file names:
* **configuration_file_bs.json**: this is how the configuration file, that the user uploads to the server before running the algorithm, must be named
* **configuration_file_dedupe.json**: this is how the Dedupe matching algorithm's configuration file will be named when a Backbone object creates it
* **tmp_input_file_2.csv**: in case the user uploads only 1 input data set and the algorithm will have to extract companies by _jurisdiction_ from the database, to create the second input file for the matching algorithm, this is how the data set will be named
* **dedupe_interlinking_data.ipynb**: this is how the Jupyter notebook containing the Dedupe matching algorithm must be named
* **training_file.json**: if the user wants to create a training file in the client application, that file will be automatically uploaded to the server with the name _training_file.json_; so, when the Backbone object creates the configuration file for the Dedupe matching algorithm, and the _create_training_file_by_client_ field in the _configuration_file_bs.json_ is set to true, the Backbone object will write this name in the matching algorithm's configuration file

## utilities module

The _utilities_ module contains a lot of functions that are used by the API and Backbone class. Every function is commented, so, for more information about each individual function, you can access the _utilities.py_ file [here](https://github.com/datagraft/interlinking-company-data-service/blob/master/server_app/utilities.py)