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
This file should be in the JSON format.

It contains information about different parameters which the algorithm uses. These parameters are:
* *input_file_1* and *input_file_2* -> the path of the two input datasets
* *training* contains the parameters used in the training part
  * *nr_of_examples_for_training* -> this parameter is used in the [sample](https://docs.dedupe.io/en/latest/API-documentation.html#Dedupe.sample) method of dedupe.
  * *field_definitions* -> it represents a list of dictionaries where each dictionary has as keys : "field" and "type" where you specify the name of the column used for matching different entities and its type.
  * *create_training_file_by_client* ->
  * *training_file* ->
  * *settings_file* ->
* *threshold*
* *compute_threshold*
  * *recall_weight* ->
  * *nr_of_sample_data_for_threshold* ->
* *database_config* ->
* *evaluation* ->
* *last_cluster_id* ->




### Training file
This file is in the JSON format. It contains two categories, "match" - here you can put examples which you want that the library to consider them to be the same entity - and "distinct" - here you can put examples which you want that the library to consider them to be different entities.

An example of training file you can find on GitHub.

You can create one manually, but you should use a specific template. Also, the library creates automatically one
for you. In the training part the library gives you some examples to label because the library is uncertain about them.

### Settings file
This is a binary file which contains information about the model. This model is the result of training part.

## The algorithm overview

### Training

### Clustering

#### Threshold

### Output

## Evaluation







