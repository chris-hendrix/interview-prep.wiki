# Big O
|                | Index       | Search      | Insert      | Append      | Sort         |
| -------------- | ----------- | ----------- | ----------- | ----------- | ------------ |
| Array          | `O(1)`      | `O(n)`      | `O(n)`      | `O(1)`      | `O(n*logn)`  |
| Dynamic Array  | `O(1)`      | `O(n)`      | `O(n)`      | `O(1)`      | `O(n*logn)`  |
| Linked List    | `O(n)`      | `O(n)`      | `O(1)`\*    | `O(1)`      | `O(n*logn)`  |
| Hash Table     | n/a         | `O(1)`\*\*  | `O(1)`      | n/a         | n/a          |
| Binary Tree    | n/a         | `O(logn)`   | `O(logn)`   | n/a         | `O(n)`       |
| Min Heap       | n/a         | `O(n)`      | `O(logn)`   | n/a         | `O(n*logn)`  |

\* Insertion into a linked list at the head or tail is `O(1)`. Arbitrary position insertions require traversal, making it `O(n)`.

\*\* Average-case time complexity for search in a hash table is `O(1)`, but worst-case complexity can be `O(n)` due to collisions.

# Arrays
## Overview
- Optimal for **indexing**; less efficient for **searching, inserting, and deleting** (except at the end for dynamic arrays).
- **Dynamic array**: Doubles in size when the capacity is exceeded, requiring copying of all elements. This resizing operation is \( O(n) \), but appending is \( O(1) \) on average due to amortized analysis.
## Time complexity
- **Indexing**: Static and dynamic arrays: `O(1)`  
- **Search**: Static and dynamic arrays: `O(n)` (linear search in unsorted arrays)  
- **Insertion**:  
  - At the end (append): Dynamic array: `O(1)` (amortized)  
  - At arbitrary positions: Dynamic array: `O(n)` (due to shifting elements)  
- **Deletion**: `O(n)` (requires shifting elements)  

# Stack, Queue
## Overview
- **Stack**: Follows **LIFO (Last In, First Out)** order. Can be implemented using a linked list that inserts at the head and removes from the head.
- **Queue**: Follows **FIFO (First In, First Out)** order. Can be implemented using a linked list that adds to the tail and removes from the head.

## Time Complexity
- **Indexing**: `O(n)` (requires traversal)
- **Search**: `O(n)` (requires traversal)
- **Optimized Search**: `O(n)` (no optimization, linear search)
- **Append (tail)**: `O(1)` (adding at the tail is \( O(1) \) if you maintain a tail pointer)
- **Prepend (head)**: `O(1)` (adding at the head is \( O(1) \))
- **Insertion**: `O(n)` (inserting at arbitrary positions requires traversal)

## Python Code Example
```python
from collections import deque

# Stack example using deque (LIFO)
stack = deque([1, 2, 3])
stack.appendleft(5)  # Adds to head (LIFO)
stack.popleft()  # Removes from head (LIFO)
# stack: deque([2, 3])

# Queue example using deque (FIFO)
queue = deque([1, 2, 3])
queue.append(5)  # Adds to end (FIFO)
queue.popleft()  # Removes from head (FIFO)
# queue: deque([2, 3, 5])
```

# Linked List
## Overview
- Linked lists are **optimal for insertion and deletion** (especially at the head or tail), but **slow at indexing and searching** due to the need to traverse the list.
  
## Time Complexity
- **Indexing**: `O(n)` (requires traversal)
- **Search**: `O(n)` (requires traversal)
- **Optimized Search**: `O(n)` (no optimization, linear search)
- **Append (tail)**: `O(1)` (adding at the tail is \( O(1) \) if you maintain a tail pointer)
- **Prepend (head)**: `O(1)` (adding at the head is \( O(1) \))
- **Insertion**: `O(n)` (inserting at arbitrary positions requires traversal)

# Hash Table
## Overview
- A **hash table** is a data structure that stores **key-value pairs**.
- It handles **collisions** using techniques like **chaining** (linked lists at each bucket) or **open addressing**.

## Time Complexity
- **Indexing**: Hash Tables: `O(1)` (on average, constant time for accessing a value using a key)
- **Search**: Hash Tables: `O(1)` (on average, constant time for searching for a value using a key)
- **Insertion**: Hash Tables: `O(1)` (on average, constant time for inserting a key-value pair)
- **Collision Handling**: In worst-case scenarios, due to collisions (if many items hash to the same bucket), the time complexity can degrade to `O(n)` for search, insert, or delete operations.

# Trees
## Overview
- A **tree** is a hierarchical data structure consisting of nodes, where each node has a **left** and **right** child.
- Trees are designed for **searching** and **sorting** efficiently.
- The **maximum number of nodes** in a **perfect binary tree** is `2^depth` (where `depth` is the number of levels in the tree).

## Types of Trees
- **Binary Search Tree (BST)**: For each node, `left <= parent < right`, with no duplicate nodes.
- **Balanced Tree**: A tree where the heights of the left and right subtrees of any node differ by no more than one, ensuring `O(log n)` traversal.
- **Complete Tree**: A tree where all levels are fully filled except possibly for the last level, which is filled from left to right. 
- **Full Tree**: A tree where each node has either 0 or 2 children.
- **Perfect Tree**: A tree that is both **full** and **complete**, with all leaves at the same level.

## Tree Traversal
|              | In-order       | Pre-order      | Post-order    |
| ------------ | -------------- | -------------- | ------------- |
| **Recursive Order** | `left, curr, right` | `curr, left, right` | `left, right, curr` |
| **Order**     | BST: Smallest to largest | Root is always first | Root is always last |

## Complexity
- **Indexing**: Binary Search Tree (BST): `O(log n)` (for balanced trees)
- **Search**: Binary Search Tree (BST): `O(log n)` (for balanced trees)
- **Insertion**: Binary Search Tree (BST): `O(log n)` (for balanced trees)

# Heaps (Trees)
## Overview
- A **heap** is a **complete binary tree** where the **root is the minimum** (for a min heap) or the **root is the maximum** (for a max heap). It is an **unordered tree**, meaning there is no specific order among siblings.
- Heaps guarantee `O(log n)` insertion and deletion time, but they do **not guarantee fast search** like a binary search tree (BST) does.
- You can use Python’s `heapq` module to implement a **min heap**.
    - To use `heapq` as a **max heap**, multiply values by `-1` (or store the negative values).
- Heaps are represented using an **array**:
  - **Current node**: `arr[i]`
  - **Parent node**: `arr[(i - 1) // 2]`
  - **Left child**: `arr[2 * i + 1]`
  - **Right child**: `arr[2 * i + 2]`

## Example Implementation of `heapq`
```python
import heapq
import math
from typing import List

def kClosest(self, points: List[List[int]], k: int) -> List[List[int]]:
    heap = []
    for x, y in points:
        d = math.sqrt(x**2 + y**2)  # Calculate Euclidean distance
        heapq.heappush(heap, (d, [x, y]))  # Push the distance and point into the heap
    result = [heapq.heappop(heap)[1] for _ in range(k)]  # Pop the k closest points
    return result
```

## Time Complexity
- **Indexing**: Min Heap: `O(log n)` (used during insertion and deletion to maintain heap properties)
- **Search**: Min Heap: `O(n)` (searching for a specific element requires scanning the entire heap)
- **Insertion**: Min Heap: `O(log n)` (inserting a new element while maintaining the heap property)
- **Heapify**: Min Heap: `O(n)` (building a heap from an unsorted array)
- **Sort**: Min Heap: `O(n * log n)` (sorting a heap using heap sort)