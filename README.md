# 📚 DDYA (Data and Algorithm Design)
 
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-Editor-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
 
Academic repository for the course **Data and Algorithm Design (DDYA)** at Escuela Colombiana de Ingeniería. It collects the weekly practices, workshops, exercises and exams developed during the semester, focused on data structures, computational complexity and algorithmic problem solving (Introduction, Asymptotic analysis, Divide & Conquer, Dynamic Programming, Linear structures, Trees, Graphs, Binary heaps, Hash tables, Minimum spanning trees, Shortest paths).
 
---
 
## 📅 Course Content by Week
 
### 📁 [SEMANA_01](./SEMANA_01) — *Introduction and Basic Concepts*
* **Description:** Course introduction, technical test on Python programming fundamentals, preliminary analysis and first practical exercises.
* **Key points and activities:**
  * Development environment setup and diagnostic tests.
  * [`prueba_tecnica.py`](./SEMANA_01/prueba_tecnica.py): Solution to an introductory diagnostic exercise (basic handling of simple structures).
 
---
 
### 📁 [SEMANA_02](./SEMANA_02) — *Incremental strategy | Asymptotic analysis*
* **Description:** Project organization using _Insertion Sort_ to sort prices, plus pull request (PR) practice.
* **Key points and activities:**
  * Applying _Insertion Sort_ in an algorithm.
  * [`InsertionSort.ipynb`](./SEMANA_02/InsertionSort.ipynb): Solution to the exercise "Organizing prices in a store". The user enters the number of products (n), the price of each product and the desired sort order. The _Insertion Sort_ function sorts the prices in ascending or descending order.
 
---
 
### 📁 [SEMANA_03](./SEMANA_03) — *Divide and conquer | Master Theorem*
* **Description:** Sorting and searching product codes using _Merge Sort_ and _Binary Search_.
* **Key points and activities:**
  * Applying _Merge Sort_ and _Binary Search_ in an algorithm.
  * [`Laboratorio_Semana_3_.ipynb`](./SEMANA_03/search_mergesort.py): Solution to the exercise "Organizing and searching products in a store". The user enters the number of products ("count") and each product code; the program shows the codes sorted from lowest to highest and searches for a "target_code" in the list. _Merge Sort_ repeatedly splits the list in two down to single elements and then merges the parts in order. _Binary Search_ repeatedly halves the sorted list until the element is found.
  * [`presentación_semana03.pdf`](./SEMANA_03/presentación_semana03.pdf): Lab presentation (problem, requirements, user stories, flowchart, sequence and use case diagrams, complexity analysis).
 
---
 
### 📁 [SEMANA_04](./SEMANA_04) — *Dynamic programming*
* **Description:** Dynamic programming using _memoization_ to solve problems like the _Rod cutting problem_.
* **Key points and activities:**
  * Applying _Dynamic programming_ in an algorithm.
  * [`Laboratory_Dynamic_Porogramming.ipynb`](./SEMANA_04/Laboratory_Dynamic_Porogramming.ipynb): Solution to the exercise "Giving change with Colombian coins". The user enters the change amount ("change") and the program shows how many coins are needed and which ones, using the values in "colombian_coins" [50, 100, 200, 500, 1000]. The amount must be a multiple of 50, otherwise it is rounded to the nearest valid value. _Dynamic Programming_ finds the best combination of coins (the fewest coins, efficiently), and the result is listed in descending order [1000 + 1000 + 500 + 200...].
  * [`dynamic_programming.py`](./SEMANA_04/dynamic_programming.py) and [`week04_presentation.pdf`](./SEMANA_04/week04_presentation.pdf): Script version and presentation of the lab.
 
---
 
### 📁 [SEMANA_07](./SEMANA_07) — *Linear structures*
* **Description:** Store service system that combines three linear data structures: a queue, a stack and a doubly linked list.
* **Key points and activities:**
  * Implementing a _Queue_ (FIFO) for waiting customers, a _Stack_ (LIFO) for customers already served and a _Doubly linked list_ for the product catalog.
  * [`Lab_estructuras_lineales-graf.ipynb`](./SEMANA_07/Lab_estructuras_lineales-graf.ipynb): Solution to the exercise "Store service system". Customers are registered and served in arrival order; when a service is undone, the customer goes back to the front of the queue. The catalog allows adding, searching, deleting and traversing products in both directions. Includes requirements, user stories and complexity analysis.
  * [`Proyecto_Sistema_Atencion_Tienda.pptx`](./SEMANA_07/Proyecto_Sistema_Atencion_Tienda.pptx): Project presentation with problem description, data structures used, requirements, user stories, T(n) function, flowchart and use case diagram.
 
---
 
### 📁 [SEMANA_08](./SEMANA_08) — *Trees*
* **Description:** Comparison between a traditional Binary Search Tree (BST) and a self-balancing AVL tree built from a sequence of product codes.
* **Key points and activities:**
  * Implementing _BST_ and _AVL_ (balance factor, single and double rotations) and the _Preorder_, _Inorder_ and _Postorder_ traversals.
  * [`lab_trees_week08.ipynb`](./SEMANA_08/lab_trees_week08.ipynb): Solution to the product organization exercise using trees. Numeric codes are entered in arrival order, both trees are built, the three traversals are printed and each tree is plotted to show the difference between the unbalanced (BST) and balanced (AVL) structures.
 
---
 
### 📁 [SEMANA_09](./SEMANA_09) — *Graphs*
* **Description:** Network of distribution centers of a courier company, represented as an undirected graph with an adjacency list.
* **Key points and activities:**
  * Implementing an _adjacency list_, _BFS_ and _DFS_ traversals and a BFS-based search for a center.
  * [`grafos.mg.ipynb`](./SEMANA_09/grafos.mg.ipynb): Solution to the exercise "Distribution center network". Through a menu it shows the graph, traverses it with BFS and DFS, searches for a center and adds new centers and connections.
 
---
 
### 📁 [SEMANA_12](./SEMANA_12) — *Binary heaps | Priority queues*
* **Description:** Task management for a computing center using a priority queue implemented as an array-based _Max-Heap_.
* **Key points and activities:**
  * Implementing _MAX-HEAPIFY_, _BUILD-MAX-HEAP_, _MAXIMUM_, _EXTRACT-MAX_, task insertion and _HeapSort_, all manually (no `heapq`, `sort()` or `sorted()`).
  * [`Gestión_task.ipynb`](./SEMANA_12/Gestión_task.ipynb): Solution to the exercise "Task management by priority". Tasks are registered with code, name and priority, the heap is built, the highest-priority task is always processed first, new tasks are inserted and priorities are sorted with HeapSort.
 
---
 
### 📁 [SEMANA_13](./SEMANA_13) — *Hash tables | Disjoint sets*
* **Description:** Store product inventory using a Hash Table to search faster than scanning a list.
* **Key points and activities:**
  * Manual implementation of a _Hash Table_ with the function `h(code) = code % m` and collision resolution by _chaining_.
  * [`tablas_hash_fn.ipynb`](./SEMANA_13/tablas_hash_fn.ipynb): Solution to the exercise "Product inventory using a Hash Table". It registers products (code, name, price and quantity) without repeated codes, searches and deletes them, updates quantities and displays the full table showing collisions.
 
---
 
### 📁 [SEMANA_14](./SEMANA_14) — *Minimum spanning trees*
* **Description:** Connecting seven breadboard components with the least total wire length using a Minimum Spanning Tree (MST).
* **Key points and activities:**
  * Implementing _Kruskal's algorithm_ with _Union-Find_ to avoid cycles, using the Manhattan distance between components as edge weight.
  * [`lab_arboles_exp_min.ipynb`](./SEMANA_14/lab_arboles_exp_min.ipynb): Solution to the exercise "Connecting a breadboard with the least wire". The breadboard is plotted, the 21 possible connections are computed, the MST with six connections is obtained and recomputed after moving the Buzzer from H6 to J20 to compare the total length.
 
---
 
### 📁 [SEMANA_15](./SEMANA_15) — *Shortest paths*
* **Description:** Folder planned for the shortest paths topic; no files uploaded yet.
* **Key points and activities:**
  * Pending: add this week's files and complete its summary.
 
---
 
## 📝 Exams and Additional Practices
 
### 📁 [parcial-grafos-red-social](./parcial-grafos-red-social) — *Pre-exam | Graphs, BFS and DFS*
* **Description:** Analysis of a social network where each user is a vertex and each friendship is an undirected edge.
* **Key points and activities:**
  * [`Parcial_Grafos_Red_Social_GG.ipynb`](./parcial-grafos-red-social/Parcial_Grafos_Red_Social_GG.ipynb): Adjacency list representation, _BFS_ and _DFS_ traversals, shortest connection (fewest hops) between two people, and registration of a new user connected to at least two existing users.
 
---
 
### 📁 [parcial_prioridad_mst_PR.ipynb](./parcial_prioridad_mst_PR.ipynb) — *Exam | Priority queues and MST*
* **Description:** Managing six technical tasks by priority and connecting six devices with the least total wire length.
* **Key points and activities:**
  * Building a _Max-Heap_, using `EXTRACT-MAX` on the two highest-priority tasks and inserting a new task (T07, priority 12).
  * Manual implementation of _Kruskal_ with Euclidean distance to obtain an MST with five connections.
 
---
 
### 📁 [dev-pr-dynamic](./dev-pr-dynamic) — *Dynamic programming practice*
* **Description:** Month-by-month calculation of new plants produced in a nursery, using a Fibonacci-like recurrence.
* **Key points and activities:**
  * [`app-vivero.ipynb`](./dev-pr-dynamic/app-vivero.ipynb): _Memoized_ solution of T(n) = T(n-1) + T(n-2), with base cases T(0)=0 and T(1)=1 and validation of invalid inputs.
 
---
 
## 🛠️ Technologies Used
 
| Technology | Icon | Description and Use in the Course |
| :--- | :---: | :--- |
| **Python** | 🐍 | Main programming language used to model and implement algorithms and data structures. |
| **Visual Studio Code** | 💻 | Main integrated development environment (IDE) used to write, debug and run scripts. |
| **Git & GitHub** | 🐙 | Version control to track changes and publish work organized by week. |
| **Markdown** | 📝 | Lightweight markup language for the technical documentation of the solutions and for this `README.md`. |
| **Google Colab / Jupyter Notebooks** | 📓 | Cloud environment used to write and run the `.ipynb` notebooks of the labs and exams, which combine the problem description, requirements, code and results in a single file. |
| **Claude (AI assistant)** | 🤖 | AI assistant by Anthropic used as a support tool to understand concepts, review solutions and organize the documentation of the repository. |
| **LM Studio** | 🧠 | Desktop application to run AI language models locally and expose them through a local API, used to experiment with local AI in the notebooks without relying on cloud services. |
 
---
 
*Developed as an academic record for the course Data and Algorithm Design (DDYA).*
 
