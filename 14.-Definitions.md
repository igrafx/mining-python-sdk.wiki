## Workgroups

Workgroups are the first and essential step to accessing your Logpickr data. They are instanciated with a valid workgroup ID and Secret key (which can be found in your Workgroup settings in Process Explorer 360). Workgroups allow you to access the projects created within the workgroup and the associated datasources.

## Projects

A Project object contains the the information about a Logpickr project. You can create a column mapping and send file. For that you need to provide a [ColumnMapping](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#columnmapping) and [FileStructure](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#filestructure) Each project allows you to get the various [graphs](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/graph.html) it contains, and access its [Datasources](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#datasources).

## Column Mapping

ColumnMapping must be provided before sending a file. ColumnMapping contains [CaseIdOrActivityMapping](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#caseidoractivitymapping) for CaseIdMapping or ActivityMapping , list of [TimeMapping](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#timemapping) , list of [DimensionMapping](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#dimensionmapping) and list of [MetricMapping](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#metricmapping).

## FileStructure

FileStructure that must be provided to create_column_mapping.

## Datasources

Datasources allow you to perform custom SQL requests to the Druid databases containing the data for your projects. Datasources are always obtained through the [Workgroups](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#workgroups) or the [Projects](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#projects), so you shouldn’t need to instanciate one on your own.

## Graphs and Graph Instances

Each [project](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#Projects) has a single model graph, which is sometimes referred to as the model. This graph represents the whole of the organization whose processes you’re analyzing. Each node is an event, and every edge represents a possible transition between two events.

![Model Graph](https://github.com/igrafx/mining-python-sdk/blob/dev/imgs/modelgraph.svg)

The model graph represents all of the ways a bank loan application can be handled.

This model graph can be acessed in two formats: either in a basic format where the only vertices are tasks, or in a BMPN-like structure with AND and XOR gateways to better illustrate the process flow. This second model can be accessed by passing a gateways=True parameter to the graph function.

![Basic Model Graph](https://github.com/igrafx/mining-python-sdk/blob/dev/imgs/regular.svg)

The model graph in its basic format.

![BPMN Model Graph](https://github.com/igrafx/mining-python-sdk/blob/dev/imgs/bpmn.svg)

The model graph in its BPMN-like format.

Each GraphInstance, in turn, represents the path through the [model](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/Graphs) taken by a single process. Each [project](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#Projects) has a list of processes, and for every proccess there exists a graph instance. Similarly to the model graphs, the edges represent the path taken by the process through the possible events. This GraphInstance could be obtained detailed with gateways by passing a detailed=True parameter to the graphInstance function.

[A process graph](https://github.com/igrafx/mining-python-sdk/blob/dev/imgs/processgraph.svg)
The process graph represents how one specific process (one client here) went through the loan application process