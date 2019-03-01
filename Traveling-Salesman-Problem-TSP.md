# Definition

The **travelling salesman problem (TSP)** asks the following question:
> &quot;Given a list
> of locations and the distances between each pair of locations, what is the shortest
> possible route that visits each location and returns to the origin location?&quot;

It is an NP-hard problem in combinatorial optimization, important in operations research
and theoretical computer science.

![](http://www.math.uwaterloo.ca/tsp/pubs/img/london.png)

# Solution

To solve this problem, we use Ant-Q algorithm. By applying Ant-Q, we can create
multi agents to find the best route. Given a set of n locations, and for each pair of
locations a distance d <sub>rs</sub> (distance from R to S), the TSP is stated as the problem of
finding a minimal length closed tour that visits each location once. An instance
of the TSP is given by a graph (N,E), where:
* N,|N| =n, is the set of locations
* E is the set of edges between locations (a fully connected graph in the Euclidean TSP).

In case d <sub>rs</sub> ≠d <sub>sr</sub> we have the more general asymmetric traveling salesman problem (ATSP). Ant-Q algorithms apply indifferently to both problems.
