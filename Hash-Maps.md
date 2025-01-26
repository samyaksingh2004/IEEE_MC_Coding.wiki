# HashMaps and Hashing Algorithms

## HashMaps (Hash Tables)

### Introduction
A **HashMap** is a data structure that stores key-value pairs using a hash function to map keys to indices in an array. It provides average **O(1)** time complexity for insertion, deletion, and lookup operations.

**Key Terms**:
- **Key-Value Pair**: Data stored as `(key, value)`
- **Hash Function**: Converts keys to array indices
- **Bucket**: Array slot storing multiple entries (handles collisions)
- **Collision**: When two keys map to the same bucket
- **Load Factor**: Ratio of entries to buckets (triggers resizing)

---

## How Hashing Works

### Working Mechanism
1. **Insertion**:
   - Key is hashed to an index using a hash function
   - Value is stored at the computed index
   - Collisions resolved using chosen strategy

2. **Retrieval**:
   - Key is hashed to find the bucket
   - Bucket is searched for the key (if collisions exist)

### Collision Handling
1. **Separate Chaining**:
   - Each bucket contains a linked list/array of entries
   - Colliding keys are appended to the list

2. **Open Addressing**:
   - Probing techniques (linear, quadratic, double hashing)
   - Find next available slot in the array

### Time Complexity
| Operation | Average Case | Worst Case* |
|-----------|--------------|-------------|
| Insert    | O(1)         | O(n)        |
| Delete    | O(1)         | O(n)        |
| Search    | O(1)         | O(n)        |
_*With poor hash function or excessive collisions_

---

## Hashing Algorithms

### Properties of Good Hash Functions
1. **Deterministic**: Same key → same hash value
2. **Uniform Distribution**: Keys spread evenly across buckets
3. **Fixed Output Size**: Maps arbitrary-sized keys to fixed-size indices
4. **Avalanche Effect**: Small key changes → drastic hash changes
5. **Efficiency**: Computationally inexpensive

### Common Algorithms
1. **MD5** (Message-Digest Algorithm): Cryptographic hash (128-bit)
2. **SHA-1/256** (Secure Hash Algorithm): Cryptographic, larger digests
3. **CRC32** (Cyclic Redundancy Check): Error-detection in networks
4. **DJB2**: Non-cryptographic, simple implementation
5. **MurmurHash**: Fast, uniform distribution

---

## HashMaps vs. Maps in C++

### `std::unordered_map` (HashMap)
- **Implementation**: Hash table
- **Ordering**: No inherent order
- **Performance**: Average O(1), Worst O(n)
- **Collision Handling**: Separate chaining
- **Requirements**: Hash function for key type
- **Use Case**: Fast lookups when order doesn't matter

### `std::map` (Ordered Map)
- **Implementation**: Red-Black Tree (balanced BST)
- **Ordering**: Sorted by keys (ascending)
- **Performance**: Guaranteed O(log n)
- **Collision Handling**: Not required (unique keys)
- **Requirements**: Comparison operator (`<`)
- **Use Case**: Ordered traversal or range queries

### Key Differences
| Feature          | `std::unordered_map` | `std::map`       |
|------------------|-----------------------|------------------|
| Underlying Structure | Hash table       | Balanced BST     |
| Ordering         | Unordered             | Sorted           |
| Time Complexity  | Avg O(1), Worst O(n)  | O(log n)         |
| Collision Handling | Required           | Not applicable   |
| Memory Overhead  | Higher (buckets)      | Lower            |
| Iteration Speed  | Slower (non-local)    | Faster (ordered) |

---

## Applications of HashMaps
1. **Databases**: Indexing records
2. **Caching**: LRU cache implementation
3. **Frequency Counting**: Word/character counters
4. **Graph Algorithms**: Adjacency list representation
5. **Compiler Design**: Symbol tables
6. **Cryptography**: Password storage (hashed values)

---

## Choosing Between HashMap and Map
- Use **`std::unordered_map`** when:
  - Order doesn't matter
  - Maximum speed is critical
  - Hash function is available

- Use **`std::map`** when:
  - Ordered iteration is required
  - Predictable performance (avoid worst-case O(n))
  - Need floor/ceiling operations (e.g., `lower_bound()`)

---

## Summary
- **HashMaps** trade ordering for speed via hashing
- **Hashing algorithms** determine distribution and collision rates
- C++ offers both unordered (hash-based) and ordered (tree-based) map implementations