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
an_awsome_algorithm.py
```
*File content*
```python
class An_awsome_algorithm:
    # Algorithm...
```


