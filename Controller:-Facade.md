# Controller

This module is the connector between the [View](#) and the [Model](#).
To be clear - this module **Doesn't implement any logic!**
It was only made to connect the two components together.


## Constructor

The constructor simply initiate new Controller, you shouldn't create more than one for a single project.

It doesn't have any arguments it receives.


## check_for_model / check_for_view

Those two methods should be called in every controller method to make sure you succesfully connect the controller two the other components.
### Errors
+ when you forgot to connect model/view to controller
```python
 raise ValueError("Model/View hasn't assigned for the Controller.")
```

## load_world_from_file

```python
 def load_world_from_file(self,path):
```
Get filepath from View and ask Model to import it.
### args
+ `path` (`str`) - the filepath
### return
+ `success` (`bool`) - if the operation failed or not
+ `error_msg` (`str`) - error message. **Optional** 

## run_algorith_on_world
```python
def run_algorithm_on_world(self,algo,algo_args,tpd):
```
Get algorithm name and tpd from View and ask Model to run it.
### args
+ `algo` (`str`) - the name of the algorithm you want to execute. (See more in [Algorithms](#))
+ `algo_args` (`dict`) - additional parameters (according to the algorithm).
+ `tpd` (`int`) - number of frames the path should consist.
### return
+ `success` (`bool`) - if the operation failed or not
+ `error_msg` (`str`) - error message. **Optional**


## get_scenerio_for_gui

```python
def get_scenerio_for_gui(self):
```
Ask Model for last-calculated Scenerio (For GUI purpose)
### return
+ `scenerio` (`dict`) - the last scenerio


## get_scenerio_info
```python
def get_scenerio_info(self):
```
Ask Model for last calculated Scenerio (For CLI purpose)
### return
+ `scenerio` (`dict`) - the last scenerio


## set_const
```python
 def set_const(self,const_name,new_value):
```
Allow to user to change specific global const (See more in [Global Constants](#)
### args
+ `const_name` (`str`) - the name of the constant
+ `new_value` (Any) - the new value
### return
+ `success` (`bool`) - if the operation failed or not
+ `error_msg` (`str`) - error message. **Optional**