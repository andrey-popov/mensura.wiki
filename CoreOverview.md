# Overview of the core of the framework

This page provides an overview of the core of the framework at a high level of abstraction. At the time of writing, the document is used as guidelines to redesign the framework.


## Input data

The framework is designed to process data organized into a collection of elements of the same structure called _events_. A collection of events forms a _dataset_. Different events are fully independent, and their order in a dataset is of no importance. Some metadata can be attached to a dataset to describe it as a whole.

Different datasets can be processed in parallel. Depending on details of implementation, a dataset might or might not be splitable, which means that the collection of events in the dataset can be split into multiple collection, each forming a new dataset with metadata identical or mostly identical to the parent dataset. Splitting of datasets can be utilized to allow a further parallelization.