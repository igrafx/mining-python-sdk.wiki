## Graphs

The model graph is accessed through the `.graph()` function:
```python
my_project = wg.project_from_id("<Your Project ID>")
g = my_project.graph()
```
The Graph class inherits from the [NetworkX library](https://networkx.org/documentation/stable/index.html#).
This means that it is possible to create a display method according to your liking in the Graph class:
````python
import matplotlib.pyplot as plt

"""Displays the graph using NetworkX library"""
# Using the kamada kawai layout algorithm
pos = nx.kamada_kawai_layout(g)
# Set the START node to green and the END node to red
color_mapper = {"START": "green", "END": "red"}
labels = {n: g.nodes[n]["name"] for n in g.nodes} # Use name as label
colors = [color_mapper.get(g.nodes[n]["name"], 'blue') for n in g.nodes] # Set nodes colors (default to blue)

# Draw and show the graph
nx.draw(g, pos=pos, labels=labels, node_color=colors, node_size=1000, connectionstyle='arc3,rad=0.2')
plt.show()
````

It will give us a graph similar to the subsequent one:
![NetworkX Graph](https://github.com/igrafx/mining-python-sdk/blob/dev/imgs/Graph_for_howto.png)

The graph can then be saved as GEXF:
```python
nx.write_gexf(g, 'graph_name.gexf')
```
It can also be saved as GML:
```python
nx.write_gml(g, 'graph_name.gml')
```

## Graph Instances


The graph instances can be accessed as a list with:
```python
my_project = wg.project_from_id("<Your Project ID>")
graph_instance_list = my_project.get_graph_instances()
```

It is possible to set a ``limit`` to ```get_graph_instances()```. 
This allows us to only load a given number of graph instances.
```python
graph_instance_list = my_project.get_graph_instances(limit=3)
```

It is also possible to set a ``shuffle`` option to ```get_graph_instances()```.
If set to ``True``, the list of graph instances returned is shuffled. 
If set to ``False``, the list of graph instances returned is not shuffled.
```python
graph_instance_list = my_project.get_graph_instances(limit=5, shuffle=True)
```

The process keys can also be accessed as a list with:
```python
my_project = wg.project_from_id("<Your Project ID>")
process_key_list = my_project.process_keys
```

A graph instance can directly be requested by using one of the project's process keys:
```python
pk = process_key_list[0]
gi = my_project.graph_instance_from_key(pk)
```
