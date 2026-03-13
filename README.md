# Metro Map Navigator using Dijkstra's Algorithm

## Introduction

This project demonstrates a practical implementation of **Dijkstra's algorithm** to find the shortest path between metro stations in a transportation network.

The project models a metro system where each station is represented as a **node** and the connection between stations is represented as an **edge**. The algorithm computes the shortest route from a selected source station to all other stations in the network.

For demonstration purposes, the metro network is inspired by the structure of the **Hyderabad Metro Rail**, which consists of multiple interconnected stations across different lines. This makes it an ideal example for applying graph algorithms in real-world navigation systems.

The program allows users to enter a source station and automatically computes the optimal routes to every other station along with the distance and travel path.

---

## Project Features

* Implementation of Dijkstra’s shortest path algorithm
* Representation of metro stations as graph nodes
* Connections between stations modeled as weighted edges
* Route path reconstruction using parent tracking
* Displays complete route between stations
* Shows distance (number of stations) between stops

---

## Graph Representation

The metro network is represented using an **adjacency list**.

* Total Stations: **56**
* Each station is connected to neighboring stations through edges
* Each edge has a weight of **1**, representing one station hop

Example representation:

Station A → Station B (weight = 1)

---

## Algorithm Steps

### 1. Initialization

* Create a `distance[]` array to store the shortest distance from the source to each station.
* Initialize all distances as **infinity (INT_MAX)**.
* Set the distance of the **source station to 0**.
* Maintain a `visited[]` array to track processed stations.
* Use a `parent[]` array to reconstruct the shortest path.

---

### 2. Selecting the Minimum Distance Station

* Repeatedly select the unvisited station with the **minimum distance value**.
* Mark this station as **visited**.

---

### 3. Relaxation Step

For each neighboring station:

1. Calculate potential distance

   ```
   distance[u] + weight(u,v)
   ```

2. If this value is smaller than the current distance of the neighbor:

   * Update the distance
   * Store the parent station for path reconstruction

---

### 4. Path Reconstruction

After computing shortest distances, the algorithm traces the route from the destination back to the source using the **parent array**, then reverses it to display the correct travel route.

Example Output:

```
Shortest Distance from Station6 to Station10 :
Station6 -> Station7 -> Station8 -> Station9 -> Station10 | Distance: 4
```

---

## Program Workflow

1. Build the metro graph using station connections.
2. Ask the user to enter a **source station number**.
3. Run **Dijkstra’s Algorithm** to compute shortest paths.
4. Reconstruct and print routes to every station.
5. Display the route along with distance.

---

## Example Output

```
Metro Navigation System
Enter the source station (1 - 56): 6

Shortest Distance from Station6 to Station7 :
Station6 -> Station7 | Distance: 1

Shortest Distance from Station6 to Station8 :
Station6 -> Station7 -> Station8 | Distance: 2
```

---

## Time Complexity

```
O(V²)
```

Where:

* **V** = number of stations (vertices)

The implementation uses a simple minimum selection loop instead of a priority queue.

---

## Space Complexity

```
O(V + E)
```

Where:

* **V** = number of stations
* **E** = number of connections between stations

---

## Technologies Used

* **C++**
* Graph data structures
* Shortest path algorithms

---

## Future Improvements

* Use a **priority queue** to improve efficiency
* Add real station names from the Hyderabad Metro network
* Implement graphical metro map visualization
* Add multiple route suggestions (fastest / least stops)
* Integrate crowd prediction for smart route selection

---

## Conclusion

This project demonstrates how **graph algorithms** can be applied to real-world navigation problems. By modeling a metro network as a graph and applying **Dijkstra's algorithm**, commuters can quickly determine the shortest route between stations.

The approach used in this project forms the foundation of route planning systems used in modern navigation platforms and smart transportation systems.
