# Algorithms
The algorithms are the hurt of our project. They decide where the robot goes and have direct influence on the robot's performance.

To make life easier we created an interface that every algorithm should follow to be supported in the project.

## Naming and Location
First, Every algorithm you want to support you should put in the [model/algs](https://github.com/Nimr0diz/simulatorMVC/tree/master/model/algs) directory.

Next, filename and class-name should follow these rules:
+ Only underscores `_`, English alphabetical letters and digits are allowed - **NO SPACES**
+ First character has to be an alphabetical letter.
+ Filename and class-name should be *exactly* the same except first letter.
+ Class-name must be Capitalized (Uppercase letter)

### Example
Let's see an example:  

*Filename*
```
an_awesome_algorithm.py
```
*File content*
```python
class An_awesome_algorithm:
    # Algorithm...    
```

## Structure
to make the algorithm works perfectly with the dispatcher, you have to implement **all** the methods below.

If one or more of the methods are useless for your algorithm just use the default implementation.

### Constructor
The constructor need to be used for initializing.  
Only variables initializing should be there, every other more complex methodology should be in the start method.
#### args
+ `world` (`dict`) - the world static data we preform the algorithm on.
+ `distance_matrix` (`matrix`) - pre-calculated matrix for distances from every vertex to any vertex.
+ `alg_args` (`dict`) - extra args you want to receive from user before running
#### default
```python
def __init__(self,world,distance_matrix,alg_args):
    self.world = world
    self.distance_matrix = distance_matrix
    self.args = alg_args
```

### start
All the pre-calculation need to be done before algorithm running (e.g: clustering)
#### default
```python
def start(self):
    pass
```

### next_step
The hurt of the algorithm. Every time the robot will arrive his current destination, The dispatcher will trigger this method so the robot will get the next destination.

**NOTE:** If you need to decide multiple next-destination in advance I recommend using some kind of queue.
#### args
+ `current_vertex_ind` (`int`) - the index of the current vertex the robot is in.
+ `vertexes` (`list`) - list of the vertexes, use for calculations according to last-visit, current-starvation-time and etc.
+ `current_time` (`int`) - the current global time
#### return
`next_v` (`int`) - the next destination index
#### default
```python
def next_step(self, current_vertex_ind, vertexes,current_time):
    return current_vertex_ind
```

### output
This method use for debugging, statistic or GUI-extensions.  
It should return a *dict* with extra custom details for further usage.
#### return
`output` (`dict`) - dictionary with details.
#### default
```python
def output(self):
    return {}
```
