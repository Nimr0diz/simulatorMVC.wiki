# Global Utils
This module suppose to contain all the global utils.

## time_function
This method calculate the "actual" meaningful time.
As we defined, the actual time function is T^B, when T is the time passed from last visit and B is Beta, which is "how much we want to 'punish' the robot for not visiting a specific vertex".  
### args
+ `t` (`int`) - time, usually in frames
### return
`time` (`int`) - time^beta, minimal value is 0.

## price
This method calculates the price the robot gains for specific vertex.
By default, it is `time_function * vertex probability`
### args
+ `t` (`int`) - time, usually in frames
+ `p` (`float`) - probability, between 0 to 1
### return
`price` (`float`) - absolute price.
