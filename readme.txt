# AI Assignment: Path Planning using Search Algorithms

## 📌 Overview

This assignment consists of three Python programs implementing search algorithms for pathfinding problems:

1. `dijkstras.py` – Shortest path using Dijkstra’s Algorithm
2. `ugv_static.py` – UGV navigation in a static obstacle environment using A*
3. `ugv_dynamic.py` – UGV navigation in a dynamic obstacle environment using replanning

---

## ✅ 1. Dijkstra’s Algorithm (`dijkstras.py`)

### Description

This program implements Dijkstra’s Algorithm (Uniform Cost Search) to compute the shortest path between cities in a graph where:

* Nodes represent cities
* Edges represent road distances

### Input

* Predefined graph of cities
* Start city
* Goal city

### Output

* Shortest distance from start to goal
* Optimal path between cities

---

## ✅ 2. UGV Navigation with Static Obstacles (`ugv_static.py`)

### Description

This program simulates a grid-based environment where:

* A UGV must navigate from a start position to a goal position
* Obstacles are fixed (static) and known beforehand

### Features

* Grid generation with adjustable obstacle density
* A* search algorithm using Manhattan distance heuristic

### Input

* Grid size
* Obstacle density
* Start and goal coordinates

### Output

* Path from start to goal
* Total cost
* Path length

### Measures of Effectiveness (MoE)

* Path length
* Total cost
* Success rate

---

## ✅ 3. UGV Navigation with Dynamic Obstacles (`ugv_dynamic.py`)

### Description

This program extends the static case by introducing dynamic obstacles:

* Obstacles may appear randomly during execution
* The UGV replans its path when an obstacle blocks its current route

### Features

* Dynamic obstacle simulation
* Replanning using A* algorithm
* Adaptive navigation strategy

### Input

* Grid
* Start and goal positions

### Output

* Final path taken
* Number of steps
* Replanning events during navigation

---

## ⚙️ Requirements

* Python 3.x
* Standard libraries only (`heapq`, `random`)

---

## ▶️ How to Run

Run each file separately in the terminal:

```
python dijkstras.py
python ugv_static.py
python ugv_dynamic.py
```

---

## 📊 Summary

| File Name      | Algorithm Used | Environment    | Key Functionality         |
| -------------- | -------------- | -------------- | ------------------------- |
| dijkstras.py   | Dijkstra (UCS) | Graph (Cities) | Shortest path computation |
| ugv_static.py  | A*             | Static Grid    | Efficient pathfinding     |
| ugv_dynamic.py | A* (Replan)    | Dynamic Grid   | Adaptive navigation       |

---

## 📌 Conclusion

This assignment demonstrates:

* Graph-based search (Dijkstra’s Algorithm)
* Heuristic-based search (A*)
* Real-world path planning with dynamic obstacles

---