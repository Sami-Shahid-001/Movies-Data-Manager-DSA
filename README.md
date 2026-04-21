# Movies Data Manager (Data Structures Project)

## Overview

Movies Data Manager is a C++ based system developed in **Fall 2025 (last semester)** as part of a Data Structures course. The project manages and analyzes movie data from the IMDb 5000 dataset using custom-built data structures without using the Standard Template Library (STL).

The system supports advanced operations such as searching, recommendations, and relationship discovery between movies using graph traversal algorithms.

---

## Tech Stack

* C++
* File Handling (CSV Parsing)
* Custom Data Structures (No STL)

---

## Data Structures Implemented

This project strictly avoids STL and implements all required structures manually:

* AVL Tree for storing and sorting movies
* Hash Table for fast lookup (actors, genres, directors)
* Linked List for managing relationships
* Graph for movie relationships and recommendations
* Dynamic Array (custom Vector implementation)

---

## Features

* Search movie by:

  * Title
  * Actor
  * Director
  * Genre
  * Year
  * Rating Range

* Movie recommendation system:

  * Uses BFS traversal on a graph
  * Recommends similar movies based on shared actors or genres

* Connection finder:

  * Finds shortest path between two movies

* Sorted movie listing using AVL Tree

* Dataset handling:

  * Parses IMDb dataset (~5000 movies)

---

## System Design

The system uses multiple data structures working together:

* Movies stored in AVL Tree for efficient sorting
* Hash Tables used for indexing actors, genres, and directors
* Graph connects movies based on shared attributes
* BFS used for recommendations and shortest path finding

---

## Project Structure

```
Movies-Data-Manager/
│
├── main.cpp
├── STLs.hpp
├── movie_metadata.csv
└── README.md
```

---

## How to Run

1. Compile:

```
g++ main.cpp -o movies
```

2. Run:

```
./movies
```

3. Ensure dataset file is present:

```
movie_metadata.csv
```

---

## Learning Outcomes

* Practical implementation of core data structures
* Graph traversal algorithms (BFS)
* File parsing and data handling
* Memory management without STL
* Modular and structured program design

---

## Project Timeline

Developed in Fall 2025 (last semester)

---

## Author

Samiullah Shahid
Muhammad Umar Nadeem

---

## Note

This project was developed under strict constraints of not using STL, ensuring all data structures were implemented from scratch.
