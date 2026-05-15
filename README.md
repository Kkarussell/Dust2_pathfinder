# 🗺️ Dust2 Pathfinder

An interactive shortest-path visualizer built on the iconic CS2/CS:GO map **de_dust2**, implementing **Dijkstra's Algorithm** to find the optimal route between any two locations on the map.

> **Course Project** — Algorithm Design & Analysis  
> Demonstrates graph traversal and shortest-path algorithms in a real-world game context.

---

## 🎮 Demo

Open `dust2_pathfinder.html` directly in any modern browser — no installation required.

---

## 📖 About

De_dust2 is one of the most recognizable maps in competitive gaming. This project models it as a **weighted graph**, where key locations (bombsites, corridors, doorways) are nodes and the paths between them are weighted edges. Users can select a source and destination, and the program computes and visualizes the shortest path in real time.

### Why Dust2?
- Well-known layout makes it intuitive to understand the graph structure
- Real strategic value: shortest-path routing mirrors actual in-game decision making
- Bounded, finite graph — perfect for demonstrating algorithm correctness

---

## 🧠 Algorithm: Dijkstra's Shortest Path

### How it works

Dijkstra's algorithm finds the shortest path from a single source node to all other nodes in a weighted graph with non-negative edge weights.

**Steps:**
1. Initialize distances to all nodes as `∞`, except the source node which is `0`
2. Use a priority queue (min-heap) to always process the node with the smallest known distance
3. For each neighbor of the current node, compute the tentative distance through the current node
4. If the tentative distance is shorter than the known distance, update it
5. Repeat until the destination node is reached or all nodes are visited
6. Trace back the path using a `previous` pointer map

**Time Complexity:** `O((V + E) log V)` with a priority queue  
**Space Complexity:** `O(V)`

### Graph Representation

| Component | Description |
|-----------|-------------|
| **Nodes** | Key map locations (T-Spawn, CT-Spawn, A-Site, B-Site, Mid, Long A, Short A, etc.) |
| **Edges** | Corridors and paths connecting locations |
| **Weights** | Relative traversal cost (distance/time to walk) |

---

## 🚀 Features

- 🗺️ **Visual map overlay** — graph drawn on top of the Dust2 layout
- 📍 **Interactive node selection** — click any two locations to set start and end
- ⚡ **Real-time pathfinding** — Dijkstra runs instantly on selection
- 🔴 **Path highlighting** — optimal route is highlighted on the map
- 📊 **Cost display** — shows total path cost/distance

---

## 🛠️ Tech Stack

| Technology | Role |
|------------|------|
| HTML5 | Structure & canvas rendering |
| CSS3 | Styling and layout |
| Vanilla JavaScript | Dijkstra's algorithm + interactivity |

No frameworks, no dependencies — runs entirely in the browser.

---

## 📁 Project Structure

```
Dust2_pathfinder/
│
├── dust2_pathfinder.html   # Main application (all-in-one)
└── README.md               # Project documentation
```

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Kkarussell/Dust2_pathfinder.git
   ```
2. Open `dust2_pathfinder.html` in your browser (Chrome/Firefox/Edge recommended)
3. Click a **start node** on the map
4. Click a **destination node**
5. The shortest path will be highlighted automatically

---

## 📐 Graph Design

The Dust2 map is modeled with the following key locations as nodes:

| Node | Location |
|------|----------|
| T | T-Spawn |
| CT | CT-Spawn |
| A | A-Bombsite |
| B | B-Bombsite |
| MID | Mid / Catwalk |
| LONGA | Long A / Long Doors |
| SHORTA | Short A / Ramp |
| TUNNEL | B Tunnels |
| UPPER | Upper / Cat |

Edges are weighted based on approximate in-game walking distance between locations.

---

## 📊 Evaluation

| Test Case | Start → End | Expected | Result |
|-----------|-------------|----------|--------|
| Direct path | T-Spawn → B-Site | T → Tunnel → B | ✅ Correct |
| Long route | Lower Tunnel → Pit | Lower Tunnel → A-Site → Long A → Pit | ✅ Correct |
| Multi-hop | T-Spawn → Short A | T → Mid → Short | ✅ Correct |

The algorithm consistently finds the globally optimal path regardless of which nodes are selected.

---

## 🔍 Algorithm Correctness

Dijkstra's algorithm guarantees the **globally optimal** (shortest) path given:
- All edge weights are **non-negative** ✅
- The graph is **finite** ✅
- The graph is **connected** ✅

All three conditions are satisfied in this implementation.

---

## 💡 Conclusion

This project demonstrates how classic graph algorithms apply directly to real-world (and game-world) problems. Dijkstra's algorithm, while conceived for road networks, maps naturally to any weighted navigation problem — including tactical FPS maps. Future extensions could include A* heuristic search for even faster pathfinding, or dynamic weight updates based on simulated in-game conditions (smoke grenades, enemy positions).
