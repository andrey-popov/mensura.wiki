# Overview of the core of the framework

This page provides an overview of the core of the framework at a high level of abstraction. At the time of writing, the document is used as guidelines to redesign the framework.


## Input data

The framework is designed to process data organized into a collection of elements of the same structure called _events_. A collection of events forms a _dataset_. Different events are fully independent, and their order in a dataset is of no importance. Some metadata can be attached to a dataset to describe it as a whole.

Different datasets can be processed in parallel. Depending on details of implementation, a dataset might or might not be splitable, which means that the collection of events in the dataset can be split into multiple collection, each forming a new dataset with metadata identical or mostly identical to the parent dataset. Splitting of datasets can be utilized to allow a further parallelization.

The framework is agnostic about the specific format of input data except for what is described above.


## Plugin system

Input data are read and processed on the per-event basis with the help of a configurable set of _plugins_. Each plugin is given full information about the current dataset, and it is notified when the dataset is opened and closed and when a new event from the dataset should be processed. The minimal block of data that can be processed is a dataset (potentially produced by splitting of some original dataset).

The set of plugins that are run is owned and controlled by a _processor_. If the processing is run in parallel mode, several processors are created, each with an identical set of plugins. Plugins attached to a processor form a _path_ in the order specified by the user, and they are executed in that order. A plugin can access other plugins placed in the path before it, obtaining pointers to them. This way plugins can communicate by calling each other's methods through pointers provided by the processor.

After a plugin processes an event, it responses with a boolean decision, whose interpretation depends on the type of the plugin, a _reader_ or an _analysis plugin_. If a reader responses with a false, the framework assumes that there are no more events in the current dataset, and therefore the event loop is immediately terminated. Instead, the response of an analysis plugin is interpreted as a filter decision: if it returns a false, all subsequent plugins in the path are not executed for the current event; the event loop continues, however.

Technically, plugins are implemented by inheriting from base classes for readers and analysis plugins.


## Services

When a plugin accesses information from other plugins, it is usually updated for every event. Framework also allows to access information that is updated only once per dataset or even not updated at all. This is implemented with the help of _services_, which are also attached to a processor. Services are not notified by the framework when a new event should be processed, and in the event loop they are only called by plugins. Plugins access them by name and call their methods to read some information from them or delegate a part of processing.