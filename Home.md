# Welcome to the DeepLearnigCaroloCup wiki!

> The first purpose of this repository is to archive the work form the 2016 CaroloCup. The goal is to now share the learning on machine learning tasks for future CaroloCup teams. 

## Dependencies:
* Tensorflow version 1.3
* Python 2.7 or 3.5.4

## General Steps
* Clone Repo
* Download dataset:
https://github.com/udacity/self-driving-car/tree/master/annotations
Download Data Set 1.

Once you have a tensorflow helloworld! example running, cloned the repo and downloaded the dataset, you can run the project follows.

## Preparing the dataset before training steps:
* Run **createRecord.py** - creates a new .tfrecord file in dir TFRecord. A TFRecord is a binary file with a set structure.

## Training steps:
* Run **train.py** - will read the tfrecord in batches and pass that a 4-D tensor into the model. 


 


 