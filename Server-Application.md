# Server Application

## Overview

![](https://github.com/datagraft/interlinking-company-data-service/blob/master/documentation_files/backbone_app_diagram.png)

The server application is composed of 4 files:
* **api.py**: this file represents the API of the server
* **backbone.py**: this file contains a class that is used for almost all the back end functionality
* **utilities.py**: this file is a Python module, where a lot of 'helper' functions are defined; these functions are used both by the _Backbone_ class and, some, by the _API_
* **dedupe_interlinking_data.ipynb**: this Jupyter notebook file contains the Dedupe matching algorithm

## API

The API exposes several HTTP endpoints, all of them being GET or POST requests.

### `/upload`

This is both a POST and a GET method:
* if it is used as a POST method, the user can upload one or more files at a time, and the files are stored in the server
* this request can be used as a GET method only if it is accessed from the browser; this is because when the URL is accessed from the browser, the method will return HTML code that enables the user to search for a file in the file system and upload it to the server 

### `/files/<filename>`

This URL is a GET request. The user can download a file from the server if he/she accesses this URL and replacing  `<filename>` with the actual name of the file he/she wants to retrieve.

### `/search/company/thoroughfare/<thoroughfare>`

### `/search/company/legal_name/<legal_name>`

### `/create_uncertain_pairs_file`

### `/run_algorithm`


