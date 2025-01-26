## Introduction
Binary Search is an efficient algorithm for finding an item in a **sorted array**. It works by repeatedly dividing the search interval in half, leveraging the sorted property of the array to eliminate half of the remaining elements at each step. This makes it significantly faster than linear search for large datasets.

**Time Complexity**: O(log n)  
**Space Complexity**: O(1) for iterative implementations

---

## How It Works
### Algorithm Steps
1. **Initialize**: Set two pointers (`low` and `high`) at the start and end of the array.
2. **Loop**: While `low ≤ high`:
   - Calculate the middle index: `mid = (low + high) // 2`
   - Compare the middle element with the target value:
     - If equal, return the index.
     - If smaller, discard the left half by updating `low = mid + 1`.
     - If larger, discard the right half by updating `high = mid - 1`.
3. **Terminate**: If the loop ends without finding the target, return `-1`.

---

## Key Characteristics
- **Requirement**: Input array **must be sorted** (ascending or descending).
- **Efficiency**: Eliminates half the remaining elements in every iteration.
- **Optimal Use Case**: Ideal for static or rarely modified datasets.
- **Limitations**:
  - Not efficient for unsorted data.
  - Less effective for small datasets due to setup overhead.

---

## Applications
1. **Search Operations**: Fast lookups in databases, libraries, or sorted lists.
2. **Numerical Analysis**: Finding roots of equations or monotonic functions.
3. **Game Development**: Decision-making in AI (e.g., pathfinding, behavior trees).
4. **Software Tools**:
   - Debugging via Git bisect.
   - Memory management in low-level systems.
5. **Mathematics**: Identifying boundaries in sequences (e.g., first/last occurrence of a value).

---

## Advantages Over Linear Search
| Feature               | Binary Search | Linear Search |
|-----------------------|---------------|---------------|
| Time Complexity       | O(log n)      | O(n)          |
| Best Case              | O(1)          | O(1)          |
| Works on Linked Lists? | No            | Yes           |
| Requires Sorted Data?  | Yes           | No            |

---

## Common Variations
1. **First/Last Occurrence**: Modify the algorithm to find boundary positions.
2. **Rotated Arrays**: Handle partially sorted arrays (e.g., [4,5,6,1,2,3]).
3. **Approximate Matches**: Find closest values or insertion points.

---

## Further Reading
- For practicing problems refer the strivers sheet
- [Binary Search Algorithm (GeeksforGeeks)](https://www.geeksforgeeks.org/binary-search/)
- [Binary Search Visualization (VisuAlgo)](https://visualgo.net/en/bst)
- [LeetCode Binary Search Problems](https://leetcode.com/tag/binary-search/)