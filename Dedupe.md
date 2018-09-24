This page describes how the **Dedupe library** was integrated in this project.

## Input files
The algorithm requires the following input files:
* two datasets (files)
* configuration file 
* training file
* settings file 

### Datasets
These datasets should be in the CSV format.

The names of their columns should be lowercase. If their names are composed by two or many words then the underscore convention should be used to separate them and not camel case convention.

### Configuration file
This file should be in the JSON format and his name always should be "configuration_file_dedupe.json".

It contains information about different parameters which the algorithm uses. These parameters are:
* **input_file_1** and **input_file_2** (type: string) -> the path of the two input datasets
* **training** (containing the parameters used in the training part)
  * **nr_of_examples_for_training** (type: integer) -> this parameter is used in the [sample](https://docs.dedupe.io/en/latest/API-documentation.html#RecordLink.sample) method of dedupe.
  * **field_definitions** (type: dictionary) -> it represents a list of dictionaries where each dictionary has as keys : "field" and "type" where you can specify the name of the column used for matching different entities and its type.
  * **create_training_file_by_client** (type: boolean) -> it represents a boolean value which specify if the user has created or not a training file using the interface provided in the application.
  * **training_file** (type: string) -> it represents the name of an existing training file which was created previous by dedupe or created manually by the user. If it is values is null then the dedupe algorithm will begin automatically to create a training file by giving to the user some examples to label.
  * **settings_file** (type: string) -> if it is value is null then a new settings file it will be created.
* **threshold** (type: float between 0 and 1) -> this is a parameter of the [match](https://docs.dedupe.io/en/latest/API-documentation.html#RecordLink.match) method of dedupe. This method is called in the clustering part. If the threshold value is null and compute_threshold value is null then the default value of the method is used.
* **compute_threshold** -> if the threshold value is different from null then this parameter is not take into consideration. If this parameter is specified and threshold value is null then you can use the following parameters for computing the threshold using the [threshold](https://docs.dedupe.io/en/latest/API-documentation.html#RecordLink.threshold) method of dedupe.
  * **recall_weight** (type: float) -> it is a parameter of dedupe's method threshold.
  * **nr_of_sample_data_for_threshold** (type: integer) -> it is a variable used for sample a part of the total number of examples which it will be used for computing the threshold. The examples which are sampled represents the first parameters of dedupe's method threshold.
* **database_config** -> this object is used for configuring the database used in the evaluation part. The configuration parameters required for the database are: 
  * **database_name** (type: string) 
  * **username** (type: string) 
  * **password** (type: string) 
  * **host** (type: object) 
  * **port** (type: integer).
* **evaluation** -> if the value of this object is null then the evaluation part won't be executed. If this value is different from null then in the **label_column_name** (type: string) the user should specify the column which represents the [ground truth](https://en.wikipedia.org/wiki/Ground_truth). In our case the ground truth was the id column, which represents the official ids of companies.
* **last_cluster_id** (type: integer) -> this value represents the number from where the algorithm will start to create clusters.

The type of the fields should respect the JSON format [convention](https://simplejson.readthedocs.io/en/latest/#simplejson.JSONDecoder).

An example of configuration file can be found [here](https://github.com/datagraft/interlinking-company-data-service/blob/master/examples_input_files/configuration_file_dedupe.json).




### Training file
This file is in the JSON format. It contains two categories, **"match"** - here you can put examples which you want that the library to consider them to be the same entity - and **"distinct"** - here you can put examples which you want that the library to consider them to be different entities.

An example of training file you can find [here](https://github.com/datagraft/interlinking-company-data-service/blob/master/examples_input_files/training_file.json).

You can create one manually, but you should use a specific template. Also, the library creates automatically one
for you. In the training part the library gives you some examples to label because the library is uncertain about them.

### Settings file
This is a binary file which contains information about the model. This model is the result of training part.

## The algorithm overview
![The Algorithm Overview](https://github.com/datagraft/interlinking-company-data-service/blob/master/documentation_files/algorithm_overview.png)

## The algorithm steps
![The Algorithm steps](https://github.com/datagraft/interlinking-company-data-service/blob/master/documentation_files/algorithm_steps.png)
More details about the algorithm steps can be found in the [jupyter notebook](https://github.com/datagraft/interlinking-company-data-service/blob/master/server_app/dedupe_interlinking_data.ipynb) file.





