# Genetic Algorithm for Graph Partitioning

## 1. What is Graph Partitioning?

### 1.1 Problem Introduction

Given an undirected graph $G = (V, E)$, where $V$ is a set of $n$ vertices and $E$ is a set of edges connecting them, the task is to divide the graph into two vertex sets $V_1$ and $V_2$ of equal size such that the number of edges between the two sets is minimized.

![image](./images/graph_partitioning.PNG)

### 1.2 Purpose of Graph Partitioning

* Decompose a large-scale graph into smaller subproblems that can be solved independently and in parallel.
* Speed up processing.

## 2. Design Decisions

### 2.1 Parameters

The program has 6 parameters.

* **POP_SIZE**
    * Initial population size.
    * Type: INT
    * Range: [1, INF)
* **NUM_NODES**
    * Number of vertices in the randomly generated graph.
    * It must be an **even number**.
    * Type: INT
    * Range: [2, INF)
* **CONNECT_PROB**
    * Probability of connecting two vertices with an edge.
    * Type: FLOAT
    * Range: [0., 1.)
* **MUT_PROB**
    * Probability of mutation.
    * Type: FLOAT
    * Range: [0., 1.)
* **STOPPING_COUNT**
    * Stopping criterion.
    * If no improvement occurs within STOPPING_COUNT iterations, the program stops.
    * Type: INT
    * Range: (1, INF)
* **K_IND**
    * Number of individuals selected for tournament selection.
    * Type: INT
    * Range: [1, POP_SIZE]

### 2.2 Stopping Criteria

* By default, the program stops if no improvement occurs within 10 iterations.
* This number can be adjusted with the **STOPPING_COUNT** parameter.

### 2.3 Fitness Function

The fitness value of each individual is calculated using the following equation:

$$F_i = (C_w - C_i) + \frac{C_w - C_b}{3}$$

where:

* $C_w$: cut size of the worst solution in the population.
* $C_b$: cut size of the best solution in the population.
* $C_i$: cut size of solution $i$, i.e., the individual being evaluated.

The cut size is the number of edges between partitions; a smaller cut size indicates a better partition. The fitness function guides the algorithm toward better solutions. Individuals with higher fitness are more likely to be selected for crossover, while those with lower fitness are more likely to be eliminated. The ultimate goal is to find the individual with the highest fitness, representing the best graph partition.

### 2.4 Selection Operator

* **Tournament Selection**
    * Randomly select $k$ individuals from the population and choose the best among them.
    * The tournament size $k$ can be adjusted with the **K_IND** parameter.

![image](./images/tournament_selection.png)

### 2.5 Crossover Operator

* **Multi-point Crossover**
    * Two parent chromosomes are selected by tournament selection.
    * 5 cut points are randomly chosen.
    * The two offspring are created in different ways (as shown in the figure below).
    * Offspring with unequal partition sizes are discarded.

![image](./images/multi_crossover.PNG)

* **Single-point Crossover**
    * Two parent chromosomes are selected by tournament selection.
    * A random crossover point is chosen.
    * Offspring with unequal partition sizes are discarded.

![image](./images/single_crossover.png)

### 2.6 Mutation Operator

* A node randomly selected from partition 0 is swapped with a node randomly selected from partition 1.

![image](./images/mutation.png)

### 2.7 Generational Selection Strategy

* **Elitism**
    * Keep the top M individuals from the parent generation to maintain overall population quality.

![image](./images/elitism.PNG)

## 3. Program Execution

### Requirements

```
networkx
numpy
```

### Installation

```bash
pip3 install networkx numpy
```

### Run

```bash
cd src
python3 main.py
```

## 4. Adjusting Parameters

The parameters are defined as global variables in `main.py`. You can change their values there:

```python
POP_SIZE = 300
NUM_NODES = 100
CONNECT_PROB = 0.1
MUT_PROB = 0.3
STOPPING_COUNT = 10
K_IND = int(POP_SIZE * 0.1)
```

## 5. References

* Genetic Algorithm and Graph Partitioning: https://ieeexplore.ieee.org/abstract/document/508322
