# Shortest Paths in Weighted Graphs (C) — Bellman-Ford & Bellman–Kalaba

A console application written in **C** that reads a **weighted directed graph** and computes shortest-path costs using:
- **Bellman-Ford (Ford algorithm)**: shortest paths **from a source node** to all other nodes (supports **negative weights**, as long as there are **no negative cycles**).
- **Bellman–Kalaba**: shortest-path costs **to a destination node** from all other nodes (computed using the adjacency matrix).

---

## Features

- ✅ Input graph: number of nodes and edges + edge list `(u v weight)`
- ✅ Builds:
  - **Edge list** (used by Bellman-Ford)
  - **Adjacency matrix** (used by Bellman–Kalaba)
- ✅ Bellman-Ford:
  - outputs **distance** from `start` to every node
  - prints the **path** using the `prev[]` parent array
- ✅ Bellman–Kalaba:
  - outputs **minimum cost** from every node to `end`
- ✅ Works with **floating-point weights** (`double`)

---

## Algorithms included

### 1) Bellman-Ford (Ford)
Finds shortest paths from `start` to all nodes by relaxing edges `n-1` times:
- Handles **negative weights**
- Typically also checks for **negative cycles** (this project does not include the final cycle check)

### 2) Bellman–Kalaba
Computes minimum cost to reach a final node `end` from each node:
- Uses adjacency matrix `M`
- Iteratively improves costs until no changes occur (or after max `n` iterations)

---

## Project Structure

Single-file C program (example name):
- `main.c`

Key components:
- `Edge edges[]` – edge list
- `double M[][]` – adjacency matrix
- `ford_algorithm()` – Bellman-Ford
- `bellman_calaba()` – Bellman–Kalaba
- `afisare_drum()` – recursive path print

---

[Lab3.docx](https://github.com/user-attachments/files/25747878/Lab3.docx)

