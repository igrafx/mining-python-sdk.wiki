To be able to add data, you must create a 
[file structure](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#filestructure) and add a 
[column mapping](https://igrafx.gitlab.io/logpickr/logpickr-sdk/moduledocs/workgroup.html#columnmapping).
A column mapping is a list of columns describing a document(.CSV, .XLSX, .XLS).

To add a column mapping, you must first define the file structure.

## FileStructure

````python
filestructure = FileStructure(
    file_type=FileType.xlsx,
    charset="UTF-8",
    delimiter=",",
    quote_char='"',
    escape_char='\\',
    eol_char="\\r\\n",
    comment_char="#",
    header=True,
    sheet_name="Sheet1"
)
````
It is important to note that aside from the ```file_type```(which can be set to CSV, XLSX or XLS) and 
the ```sheet_name```(which is optional), the attributes above are set by default.
That means that unless the value of your attribute is different, you do not need to set it.

## Column Mapping

Now, a column mapping can be created:
```` python
column_list = [
            Column('<Column name>', <Column index>, <Column Type>),
            Column('<Column name>', <Column index>, <Column Type>),
            Column('<Column name>', <Column index>, <Column Type>, time_format='<Your time format>')
        ]
        column_mapping = ColumnMapping(column_list)
````
- ``Column name`` is the name of the column.
- ``Column index`` is the index of the column of your file. Note that the **column index** starts at **0**.
- ``Colulmn Type`` is the type of the column. It can be ``CASE_ID``, ``TASK_NAME``, ``TIME``, ``METRIC``
(a numeric value) or ``DIMENSION``(can be a string).

It is also possible to check whether a column mapping exists or not:
```python
my_project.column_mapping_exists
```

Afterwards, the column mapping can be added:
```` python
my_project.add_column_mapping(filestructure, column_mapping)
````

## Add Files

Finally, you can add CSV, XLSX or XLS files:
```` python
wg = Workgroup(w_id, w_key, api_url, auth_url)
p = Project("<Your Project ID>", wg.api_connector)

filestructure = FileStructure(
    file_type=FileType.xlsx,
    sheet_name="Sheet1"
)
column_list = [
    Column('Case ID', 0, ColumnType.CASE_ID),
    Column('Start Timestamp', 1, ColumnType.TIME, time_format='%Y/%m/%d %H:%M:%S.%f'),
    Column('Complete Timestamp', 2, ColumnType.TIME, time_format='%Y/%m/%d %H:%M:%S.%f'),
    Column('Activity', 3, ColumnType.TASK_NAME),
    Column('Ressource', 4, ColumnType.DIMENSION),
]
column_mapping = ColumnMapping(column_list)
p.add_column_mapping(filestructure, column_mapping)
p.add_file("ExcelExample.xlsx")
````

## Grouped Tasks

Furthermore, grouped tasks can also be declared if needed.
If a grouped task is created in a column, there must be grouped tasks declared in other columns as well as they cannot function individually:
```` python
column_list = [
    Column('case_id', 0, ColumnType.CASE_ID),
    Column('time', 1, ColumnType.TIME, time_format='%Y-%m-%dT%H:%M'),
    Column('task_name', 2, ColumnType.TASK_NAME, grouped_tasks_columns=[1, 3]),
    Column('country', 3, ColumnType.METRIC, grouped_tasks_aggregation=MetricAggregation.FIRST),
    Column('price', 4, ColumnType.DIMENSION, grouped_tasks_aggregation=GroupedTasksDimensionAggregation.FIRST)
]
column_mapping = ColumnMapping(column_list)
````
The `grouped_tasks_columns` represent the list of column indices that must be grouped.
If `grouped_tasks_columns` is declared, it has to at least have the index of a column of type `TASK_NAME`
and the index of a column of type `METRIC`, `DIMENSION` or `TIME`. It must not have the index of a column of type `CASE_ID`.

The `grouped_tasks_aggregation` represents the aggregation of the grouped tasks.

Moreover, if a grouped task aggregation's column type is `METRIC`, then the grouped task's type must be of `MetricAggregation` type.
Similarly, if a grouped task aggregation's column type is `DIMENSION`, then the grouped task's type must be of `GroupedTasksDimensionAggregation` type.
Finally, if `grouped_tasks_columns` is declared, the column's type must be `TASK_NAME`.

