# AI Algorithms and Agent Networks

Course projects for CUS 715 exploring foundational algorithms, text analysis, and graph-based communication networks.

## Projects

### Programming Assignment 1 — Foundational Algorithms

**Notebook:** `CUS715_PA1_Submission.ipynb`

Implements and analyzes algorithms for score statistics, duplicate removal, searching, sorting, and text-frequency analysis using `sample_text.txt`.

The notebook compares:

- Linear search with iterative and recursive binary search, using input sizes up to 100,000.
- Selection sort with insertion sort, using input sizes up to 2,000 and random, sorted, reverse-sorted, and duplicate-heavy data.

It also discusses time and space complexity for the implemented algorithms. List-based and set-based duplicate removal are compared by complexity, not by runtime benchmarks. The AI connection discusses how data structures and text preprocessing relate to retrieval tasks; this project does not implement a RAG system.

### Programming Assignment 2 — AI Agent Communication Network

**Notebook:** `PA2_Epingo_Junior_Final.ipynb`

Models a basketball scouting workflow as a directed graph with 10 nodes and 12 communication edges. The agents represent roles such as research, data validation, analysis, planning, review, security, and response.

The notebook visualizes the network, reports each agent’s in-degree and out-degree, checks whether the Coordinator can reach the Response Agent, and finds a shortest directed communication path. It also includes BFS and DFS demonstrations in the NetworkX warm-up section.

The Reviewer Agent checks whether evidence supports the suggestions. The Security Agent represents a check for sensitive player information before delivery. These are modeled workflow roles; the notebook does not implement autonomous agents or privacy controls.

## Files

- `CUS715_PA1_Submission.ipynb` — Programming Assignment 1
- `PA2_Epingo_Junior_Final.ipynb` — Programming Assignment 2
- `sample_text.txt` — Sample input for PA1 text analysis

## Tools

- Python 3
- NetworkX and Matplotlib for PA2 graph construction and visualization
- Python standard library modules for PA1 algorithms and timing