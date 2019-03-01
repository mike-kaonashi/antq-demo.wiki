Welcome to the antq-demo wiki!

# Introduction

To determine the shortest path are one of the most addressed problems in the
field of computer science. Many algorithms are currently available to solve the
problems. However, since this problem is categorized as NP-hard, considering
between performance and accuracy of algorithms to optimize the results in
specific situations is also the dilemma which need to be solved.
Since exact algorithms are too resources-consuming, improving heuristic
solutions to obtain as closest as possible the optimal result yet keeping
performance to be within the acceptable threshold is currently the better
approach to solve the problems. To address further, the current heuristic
algorithms for shortest path problems are good only for stable environments, of
which variables and states are intolerant to changes over times. Our thesis mainly
focuses on how using machine learning and to be more specific, reinforcement
learning would improve the accuracy of heuristic approach as well as to compare
with other exact and heuristic algorithms. Furthermore, to observe how machine
will “learn” to adjust itself in the inconsistent environment is also another façade
of the problem we will address. The algorithm in the branch of reinforcement
learning to be studied in this thesis is Ant-Q (multi-agents). To prove that the
algorithm will outperform other reinforcement learning methods in terms of
efficiency in time and resource usage, the collections and conclusion about the
optimum of selected algorithms will be performed in this document.

# Current Situation

Choosing algorithms to solve a problem is always a difficult choice. We can not
guarantee which algorithms are good or bad for research purposes. By studying
previously available materials and reading some of the scientific papers on this
topic, we may be able to make easier choices, but here the data is still
experimental, so the error is inescapable, the collection and comparison of data
from different algorithms and data sets will not normally be as expected.
Furthermore, in order to fit the situation where many delivery men would be
involved in one delivery session as well as to improve the algorithm performance-
wise, clustering and to be specific, K-means++ will be used to divide and conquer
big delivery problems.

# Problem Definition

The current delivery problem solving algorithms always have disadvantages:
* With exact algorithms, work is reasonably fast only for small size problems.
* With heuristic algorithms, i.e., algorithms that deliver either seemingly or probably good solutions, but which could not be proved to be optimal.
* Each algorithm requires that the environment must be determined and fixed (Every changes on environment will lead to the whole algorithm to be re-run).
* Using a combination of algorithms is choosing an algorithm depending on the environment that is appropriate with that algorithm. But the method to choose the algorithm is not optimized, and there are many special cases and environments that have not optimized algorithm.

# Proposed Solution

To overcome the disadvantages of existing algorithms , we propose to use the
Reinforcement Learning method, in which the Q-learning algorithm is the most
efficient algorithm for solving the delivery problem.
***
Advantages:
* No fixed environment is required.
* Solving many special cases and environments.
* Avoid failures encountered before.
* Any changes on environments will not affect the learning process as previous learning processes are updated after each episode.
***
Disadvantages:
* It is necessary to have a simulated environment and a certain time to “learn” before producing optimal solution.