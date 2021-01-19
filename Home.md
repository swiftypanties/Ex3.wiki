Welcome to the Ex3 wiki! 

  
## table of contents:
- brief about the project
- algorithms
- graph comparison 
- how to clone the project 
- how to install the libraries



## Project purpose -  
The purpose of this project was to take our Java programming skills and graphs knowledge  
and translate them into a Python program.  
Initially the Python program represents a directed weighted graph that supports various kind of algorithms.  
(more info about the kind of algorithms and functions in the ReadMe file)  
Eventually the main goal of the project was to create a time complexity comparison between our  
Java graph representation, the new Python graph representation and an existing Python library graph representation  
of [NetworkX](https://networkx.org/).   
  
# Algorithms
## Shortest path / Shortest path distance:  
in order to obtain the shortest path or shortest path distance in a directed weighted graph,  
we have implemented [Dikstra's Algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) 
to investigate every edge weight from source node to destination node with [breadth traversal](https://en.wikipedia.org/wiki/Breadth-first_search).  
  
## Strongly connected components:  
in order to obtain the [Strongly connected components](https://en.wikipedia.org/wiki/Strongly_connected_component) list/s in a directed weighted graph,  
we have implemented [Trajan's Algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm) recursively    
to investigate every edge's neighbor while tracking back edges by using [depth traversal](https://en.wikipedia.org/wiki/Depth-first_search).

## Plot graph:  
in order to visualize the graphs we have used [Matplotlib](https://matplotlib.org/index.html) tools  
 to locate the nodes in their initialized position,  in a 2D axis of (x, y).  
we created a method to initialize the node's location in case it wasn't.  
    
**in case all the nodes are position less** - we will randomize the location between 0 to max amount of nodes multiplied,  
and save the location data in a dictionary, so that we don't repeat the same position again, while verification takes O(1) complexity.  
  
**in case only few nodes are position less** - we will randomize the (x, y) values between the (max height, min height) position of previous nodes  
while saving the data to avoid repeating the same position again.  
  
  
## Plot examples -  
#### Example graph nodes with initialized position -
![](https://github.com/ShalevAsor/Ex3/blob/master/data/A5_plot_example.png)  
  
#### Example graph nodes with/without initialized position-
![](https://github.com/ShalevAsor/Ex3/blob/master/data/random_graph_example.png)

  
  
# Comparison tables  
quick understanding of how the comparison works-  
by exporting our java test results into a Json file, we could load it into Python and compare between the platforms.  
the tests shown below are preformed over a total of 5 different graphs, each contains a different amount of vertexes and edges.  
each table will provide time difference data in seconds comparing a single algorithm between the 3 platforms.  
the tests were done on an intel i7gen8, with 8GB ram laptop.

##### Graph A5 -  48 Vertexes / 166 Edges
##### Graph G1k - 1000 Vertexes / 8000 Edges
##### Graph G20k - 20,000 Vertexes / 160,000Edges
##### Graph G30k - 30,000 Vertexes / 240,000 Edges  
  
- ![#f03c15](https://via.placeholder.com/15/EC953E/000000?text=+) `Python`
- ![#c5f015](https://via.placeholder.com/15/1AC536/000000?text=+) `Java`
- ![#1589F0](https://via.placeholder.com/15/5286DC/000000?text=+) `NetworkX`

## table A - (Dijkstra's algorithm)  
### Shortest path(0)  
![](https://github.com/ShalevAsor/Ex3/blob/master/data/shortest_path.png)  
### Shortest path(1)  
![](https://github.com/ShalevAsor/Ex3/blob/master/data/shortest%20path(1).png)  
  
## table B - (Trajan's algorithm)  
### Connected component(0)  
![](https://github.com/ShalevAsor/Ex3/blob/master/data/connected%20component(0).png)    
### Connected component(1)  
![](https://github.com/ShalevAsor/Ex3/blob/master/data/connected%20componen(1).png)
  
## table C - (Trajan's algorithm)  
### Connected components(0)
![](https://github.com/ShalevAsor/Ex3/blob/master/data/connected%20components(0).png)  
### Connected components(1)
![](https://github.com/ShalevAsor/Ex3/blob/master/data/connected%20components%20(1).png)


  
## how to clone the project  
from  the cmd/terminal use git clone : <br>

```sh
git clone https://github.com/ShalevAsor/Ex3.git
```


*Note* If you have not yet initialized git you should use this command first :

git init
 
or you can download the zip file : <br>
![](https://github.com/ShalevAsor/Ex3/blob/master/data/downzip.png) <be>

## how to install the libraries
The only library in our project that requires individual installation is mathplotlib <br>
from the terminal/cmd  : <br>
```sh
Install numpy
``` 
second step : <br>
```sh
Install matplotlib
``` 
Note: you should verify that your numpy version is : 1.19.3  






  



  


 