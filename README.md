# 🧭 Comparative Analysis of Shortest Path Algorithms Across Hardware Platforms

**Author:** Jacob Valenzuela  
**Date:** September 2025  

---

## 📖 Overview
This research investigates the real-world performance of classic shortest-path algorithms — **Bellman-Ford**, **Dijkstra**, **A\***, and **BFS** — across different hardware environments.  
We measured **execution time**, **memory usage**, and **path optimality** on both **synthetic random graphs** and **real-world road networks** (via OpenStreetMap).

---

## ⚙️ Methods

### Graph Types
- Synthetic random graphs (Erdős–Rényi model).  
- Real-world road networks (OpenStreetMap).  
- Dynamic weighted graphs with variable edge costs.  

### Hardware Platforms
- 🖥 **Ryzen 7 3700X Desktop**, 32 GB RAM  
- ☁️ **Google Colab**, 2 vCPUs, 12 GB RAM  

### Software Environment
- Python 3.13  
- Libraries: `networkx`, `matplotlib`, `tracemalloc`, `osmnx`  
- All experiments were run in **single-threaded mode** to maintain fairness across platforms.  

---

## 📊 Results Summary

| Algorithm | Speed | Accuracy | Memory | Ideal Use Case |
|------------|--------|-----------|---------|----------------|
| **BFS** | ⭐ Fastest | ❌ Poor on weighted graphs | ✅ Low | Unweighted social graphs or connectivity tests |
| **Dijkstra** | ⚡ Excellent | ✅ Accurate | ✅ Moderate | Real-world navigation and routing |
| **A\*** | ⚡ Excellent | ✅ Optimal | ✅ Moderate | Large sparse networks (slightly faster than Dijkstra) |
| **Bellman-Ford** | 🐢 Slow | ✅ Accurate | ❌ High | Graphs with negative edge weights |

---

## 💻 Hardware Comparison

| Platform | Speed | Memory | Notes |
|-----------|--------|--------|-------|
| **Ryzen 7 Desktop** | 🏎️ Fastest overall | More efficient on large graphs | Higher RAM & CPU clock speed |
| **Google Colab** | ⚙️ Slower | Limited by 12 GB memory | Cloud-based, easy to scale |

---

## 📈 Example Graphs

| Figure | Description |
|---------|-------------|
| **Figure 1. Execution Time vs. Graph Size** | BFS is fastest on unweighted graphs; Dijkstra and A\* scale better; Bellman-Ford grows exponentially. |
| **Figure 2. Peak Memory Usage** | BFS and Dijkstra are most memory-efficient; Bellman-Ford consumes the most. |
| **Figure 3. Path Accuracy** | Dijkstra and A\* return optimal paths; BFS can be 30–40% longer in weighted graphs. |
| **Figure 4. Hardware Comparison** | Ryzen 7 outperforms Colab on large graphs, but both perform similarly on small ones. |

*(Add your graph images under a `/figures/` folder and embed them below)*  

Example:
```markdown
![Execution Time Graph](figures/time_vs_nodes.png)
![Memory Usage Graph](figures/memory_usage.png)
