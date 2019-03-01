# Definition


# Parameters

we briefly go through the parameters
* **AQ(r,s)**: is a positive real value associated to arc (r,s) and is the AntQ algorithm counterpart of Q-learning Q-values. AQ(r,s)'s are changed at run time and are intended to indicate how useful it is to make move s (i.e., to go to location s) when in state r
* **HE(r,s)**: is a heuristic function which evaluates the goodness of move s when in location r. For example, in the ATSP HE(r,s) is the inverse of the distance between locations r and s.
* **δ and β**: weigh the relative importance of the learned AQ-values and the heuristic values
* **q**: is a value chosen randomly with uniform probability in [0, 1], and q<sub>0</sub> (0≤q<sub>0</sub>≤1) is a parameter: the smaller q<sub>0</sub> the higher the probability to make a random choice
* **S**: is a random variable selected according to the distribution which gives the probability with which an ant in location r chooses the location s to move to.

An agent k situated in location r moves to location s using the following rule, called action choice rule (or state transition rule):
* Pseudo-Random _(1)_

  ![](https://latex.codecogs.com/png.latex?s=\begin{cases}argmax_{u%20\in%20J_k\(r\)}\{[AQ(r,u)]^\delta%20\cdot%20[HE(r,u)]^{\beta}\}%20%26%20\quad%20\text{if%20}%20q%20\leq%20q_0\\\\%20S%20%26%20\quad%20\text{otherwise}\end{cases})

* Random-Proportional _(2)_

  ![](https://latex.codecogs.com/png.latex?p_k%20(r,s)=\begin{cases}%20\frac{[AQ(r,s)]^\delta%20\cdot%20[HE(r,s)]^\beta}{\displaystyle\sum_{u%20\in%20J_k(r)}%20[AQ(r,s)]^\delta%20\cdot%20[HE(r,s)]^\beta}%20\quad&\text{if%20}S%20\in%20J_k(r)%20\\\\%200%20\quad%20&%20\text{otherwise}\end{cases})

* Pseudo-Random-Proportional is a compromise between the pseudo-random state choice rule typically used in Q-learning and the random-proportional action choice rule typically used in Ant System.
