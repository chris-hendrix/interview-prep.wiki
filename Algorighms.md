# Search
## Binary Search (Sorted Arrays)
- **Binary search** works by repeatedly dividing the search interval in half. It takes smaller and smaller "jumps" in the array until the value is found.
- The array **must be sorted** for binary search to work.
- Time Complexity: O(log n) (due to halving the search space in each step)
```python
def binary_search(x, arr):
    low, high = 0, len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] < x:
            low = mid + 1
        elif arr[mid] > x:
            high = mid - 1
        else:
            return mid
    return -1
```

## BFS (Trees, Graphs)
- **Breadth-First Search (BFS)** is used for finding the **shortest path** in unweighted graphs or trees.
- It **visits nodes level by level** (i.e., it explores all neighbors before moving on to the next level).
- BFS uses a **queue** to manage the nodes that need to be explored.
- It typically uses **more memory** than Depth-First Search (DFS) due to the need to store the queue of nodes.

**Time Complexity**
- **Trees (Traversal)**: 
  - `O(n)` (where `n` is the number of nodes, for a general tree or when exploring all nodes).
  - For balanced trees, the complexity could be reduced to `O(sqrt(n))` or `O(log n)` in special cases (e.g., searching for a target in a balanced binary tree).
  
- **Graphs**: 
  - `O(V + E)` where `V` is the number of vertices and `E` is the number of edges. BFS explores each vertex and edge once.

```python
def bfs(node):
    adj = {}
    q = deque([node])
    while len(q) > 0:
        curr = q.popleft()
        adj[curr.val] = []
        for child in curr.children:
            adj[curr.val].append(child.val)
            if not child.val in adj:  # not visited
                q.append(child)
    return adj
```

## DFS (Trees, Graphs)
- **Depth-First Search (DFS)** is used to visit every node in a tree or graph, exploring as far as possible along each branch before backtracking.
- DFS typically uses **recursion** (or a stack) to explore nodes deeply before exploring neighbors.
- It is more suitable for **deep trees** or graphs, where exploring deeper levels first is beneficial.

**Time Complexity**
- **Trees (Traversal)**: 
  - `O(n)` where `n` is the number of nodes (in the worst case, DFS will visit every node).
  - For balanced trees, the complexity could be `O(sqrt(n))` or `O(log n)` in certain cases (e.g., searching for a target in a balanced binary tree).
  
- **Graphs**: 
  - `O(V + E)` where `V` is the number of vertices and `E` is the number of edges. DFS explores every vertex and edge once.

```python
def dfs(node, adj={}):
    if not node:
        return
    adj[node.val] = []
    for child in node.children:
        adj[node.val].append(child.val)
        if not child.val in adj:   # not visited
            dfs(child, adj)
    return adj
```

# Sorting

| Algorithm           | Worst           | Average         | Best            | Memory         |
| ------------------- | --------------- | --------------- | --------------- | -------------- |
| **Bubble Sort**      | `O(n^2)`        | `O(n^2)`        | `O(n)`          | `O(1)`         |
| **Selection Sort**   | `O(n^2)`        | `O(n^2)`        | `O(n^2)`        | `O(1)`         |
| **Merge Sort**       | `O(n log n)`    | `O(n log n)`    | `O(n log n)`    | `O(n)`         |
| **Quick Sort**       | `O(n^2)`        | `O(n log n)`    | `O(n log n)`    | `O(log n)`     |

1. **Bubble Sort**: The best case is `O(n)` when the array is already sorted (optimized versions of Bubble Sort can detect this).
2. **Selection Sort**: The time complexity is always `O(n^2)` because it always performs a full pass through the array to find the minimum element.
3. **Merge Sort**: The time complexity is `O(n log n)` in all cases because it divides the array into smaller subarrays, regardless of whether the array is sorted or not.
4. **Quick Sort**: In the worst case, Quick Sort has `O(n^2)` complexity, which occurs when the pivot is poorly chosen (e.g., if the array is already sorted). However, the average case is `O(n log n)` when the pivot divides the array more evenly.

## Bubble Sort
- **Bubble Sort** takes `n` passes through the array, swapping adjacent elements if they are in the wrong order, until the array is sorted.
- The largest element "bubbles up" to the end of the array in each pass, ensuring the largest elements are placed correctly.

## Selection Sort
- **Selection Sort** works by repeatedly finding the minimum element from the unsorted portion of the array and swapping it with the first unsorted element.
- This process continues until the entire array is sorted.

## Merge Sort
- **Merge Sort** splits the array into two halves, **recursively** sorts each half, and then merges the two sorted halves.
- Merge Sort requires two functions:
  - A **merge function** to combine two sorted subarrays.
  - A **sort function** to recursively split the array and call the merge function.

```python
def merge_sort(arr):
    if len(arr) < 2:
        return
    mid = len(arr) // 2
    left, right = arr[0:mid], arr[mid:]
    merge_sort(left)
    merge_sort(right)
    merge(left, right, arr)
```

## Quicksort
- **Quicksort** is a divide-and-conquer algorithm that works by selecting a **pivot** element and partitioning the array such that all elements less than the pivot are moved before it, and all elements greater than the pivot are moved after it.
- This process is done **recursively** for the subarrays on either side of the pivot.
- The **partition function** rearranges the elements around the pivot and returns the index of the pivot, which is now in its correct sorted position.

```python
def quicksort(arr, start=None, end=None):
    start = 0 if start is None else start 
    end = len(arr) - 1 if end is None else end
    if start >= end: 
        return
    p = partition(arr, start, end)
    quicksort(arr, start, p-1)
    quicksort(arr, p+1, end)
```

# Other
## Dynamic programming
- Fibonacci creates runs in `O(2^n)` (two branches per node), DP improves it to `O(n)`
```
def fib_dp(n, memo={}):
    if n < 2:
        return n
    if not n in memo:
        memo[n] = fib_dp(n - 1) + fib_dp(n - 2)
    return memo[n]
```
## Bellman-Ford (Weighted Graphs)
- **Bellman-Ford** algorithm finds the **shortest path** to all nodes from a starting node in a weighted graph.
- It can handle **negative edge weights**, but it **cannot handle negative cycles** (i.e., cycles where the total weight is negative).
- The algorithm works by **relaxing** the edges repeatedly, ensuring that the shortest paths are found even with negative weights.

**Time Complexity**
- **`O(V * E)`** where `V` is the number of vertices and `E` is the number of edges. This reflects the number of times the algorithm iterates through all edges to relax them.

```python
def bellman_ford(source, vertices, edges):
    distances = {v: float('inf') for v in vertices}
    distances[source] = 0

    for _ in range(len(vertices) - 1):
        for start, end, weight in edges:
            distances[end] = min(distances[end], distances[start] + weight)
   return distances
```

## Bit manipulation
- **Operations**
    | Operation | Python | Notes
    | --------------- | -----   | ------------------------------------------------- |
    | **AND**         | `a & b` | Both are 1, then 1, otherwise 0                   |
    | **OR**          | `a | b` | One is 1, then 1, otherwise 0                     |
    | **XOR**         | `a ^ b` | Sum is 1 then 0, otherwise 1                      |
    | **NOT**         | `~a `   | All are opposite                                  |
    | **Left Shift**  | `a << n`| Arith shift left n spaces, fill with zeros (\*2n) |
    | **Right Shift** | `a >> n`| Arith shift right n spaces, remove smaller (/2n)  |

- **Two's complement**: leading zero represents positive/negative, to convert to negative: flip bits and add 1, then add switch leading bit to 1
    | 4-bit | Unsigned | Signed |
    | --- | --- | --- |
    | `00` | `0` | `0` |
    | `01` | `1` | `1` |
    | `10` | `2` | `-1` |
    | `11` | `3` | `0` |
- **Hexadecimal**: base 16 (0-F, 0-F), 1 byte (8 bits), `0xFF = 16*16 = 1111111`
- **Common functions**
```python
                                # i = 2
def get_ith_bit(x, i):          # x = 1011 (7)
    m = 1 << i                  # m = 0100 AND
    return = x & m != 0         # r = 0000 != 0  (= false = 0)

def set_ith_bit_to_one(x, i)    # x = 1011 (7)
    m = 1 << i                  # m = 0100 OR
    return x | m                # r = 1111

def set_ith_bit_to_zero(x, i)   # x = 1111 (15)
    m = 1 << i                  # m = 0100 NOT
    m = ~m                      # m = 1011 AND
    return m & m                # r = 1011
```