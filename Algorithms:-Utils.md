# Algorithm Utils
This module suppose to contain all the tools and utils the algorithm should use.

## dbscan_clustering
This method use DBSCAN algorithm from [sklearn module](https://scikit-learn.org/stable/).
It used by algorithms to divide the vertexes to clusters by the position in the world.

### args
+ `visit_points` (`list`) - list of all visit points in the world.
+ `max_distance` (`int`) - maximal distance - DBSCAN prop.
+ `min_points` (`int`) - minimum points - DBSCAN prop.

### return
`clusters` (`list`) - list of clusters, each cluster is a list with the indexes of vertexes it contains.
