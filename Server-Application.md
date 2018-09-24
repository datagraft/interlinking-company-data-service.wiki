# Server Application

## Overview

![](https://github.com/datagraft/interlinking-company-data-service/blob/master/documentation_files/backbone_app_diagram.png)

The server application is composed of 4 files:
* **api.py**: this file represents the API of the server
* **backbone.py**: this file contains a class that is used for almost all the back end functionality
* **utilities.py**: this file is a Python module, where a lot of 'helper' functions are defined; these functions are used both by the _Backbone_ class and, some, by the _API_
* **dedupe_interlinking_data.ipynb**: this Jupyter notebook file contains the Dedupe matching algorithm

## API

The API exposes several HTTP endpoints, where all are GET or POST requests.

### /upload

here bla bla bla


