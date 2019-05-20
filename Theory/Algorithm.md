# ALGORITHM

## Introduction
In mathematic functions' growth can be compared using `Big-Oh`, `omega`,
`theta`, `little-oh`.
Thus `T(N) = O(f(n))` means it exist positive constants c and n_0 such that:
`T(N) ≤ cf(N)` when `N ≥ n_0`.

The theoretical study is based on a classic computer where instruction are
executed sequentially. In this configuration, must be taken in consideration:

    - the algorithm used
    - the input size to the algorithm (N).

The running time functions is the average one, T_avg(N), and the worst-case one,
T_worst(N).

## Running-time calculations
> Running-time here will be noted RT.
In a FOR loop, the RT is the RT of the statements inside the loop times the
number of iterations.

The RT of consecutive statements is the addition of each statements RT.

In an IF/ELSE statement, RT is never more than condition's RT plus each inside
statement's RT.

It seems hard to write an algorithm with a RT inferior to O(N) since the input
must be read at least once.
Algorithms with a O(log(N)) RT usually presume that the input is preread.  
Here are three examples:

    - binary search: find if X is present in a sorted array by looking at the middle
        of it, then recursively on the left or the right.
    - euclide's algorithm for computing the greatest common divisor: works by
        continually computing remainders until 0 is reached. The last nonzero
        remainder is the answer.
    - exponentiation: recursively compute X^N:
        - if N == 0:    return 1
        - if N == 1:    return X
        - if N is even: return X^(N/2) * X^(N/2)
        - if N is odd:  return X^((N-1)/2) * X^((N-1)/2) * X

## List, Stack and Queue (Abstract Data Types)

![alt text](img/data_structure_complexity.png "Data structure complexity")

### List
List can be implemented using a simple array but **vector** allows the list to
grow in size.  
Pros: getKth RT is constant.  
Cons: insertion, deletion and search RT are O(n) except at the end of the
array/vector.  
> the STL defined it as std::vector<type>

**Simple Linked List** is a series of node, not necessarily adjacent in memery,
containing the element and a link to the successor node. Last next link points
to nullptr.  
Pros: insertion and deletion RT are O(1)  
Cons: getKth and search RT are O(n) except at the front of the list.  
Removing the last item is tricky since we need to edit the next-to-last node.
**Doubly linked list** is an answer to this.  
> the STL defined the doubly linked list as std::list<type>

**Iterator** is common to both implementation. It provides a notion of position
required by insertion and deletion operations.  
It is accessed referencing the beginning or the end of the list:  
`std::vector<int>::iterator itr = v.begin()`  
Its methods are:

    - itr++ and ++itr: move to the next location.
    - *itr: returns a reference to the object stored at iterator's location.
    - itr1==itr2 and itr1!=itr2: compare the two locations

A constant version of iterators exist in order to ensure the manipulation of the
list through this item wont apply any change:
```cpp
const std::vector<string> v;
std::vector<string>::const_iterator itr = v.begin()
```
> a C++11 feature allows one to write code that works even if the Container type
> does not have begin and end member functions.
> Writing generic code using std::begin(c) instead of c.begin() is encouraged.
> std::begin(c) and std::end(c) are called free function

### Stack
A stack is a list with restrictions that insertion and deletion operations can
only be performed at the end of the list: the **top**.
These operations are named **push** and **pop**. The **top** operation returns
the last inserted element.  
The stack can be implemented based on the `std::vector` using the operations
`back`, `push_back` and `pop_back`.  
It can also be implemented based on the `std::list` using the top of it for
constant operations.

### Queue
A queue is a list where insertion is done at one end and deletion is done at the
other end. The operations are **enqueue** and **dequeue**. Like for stacks,
queues can be implemented using both `vector` and `list` with a constant RT for
every operation.

Queues can be implemented using an array with a defined capacity. In order to
take advantage of the whole capacity after several enqueue/dequeue operations,
the **circular array** implementation is useful but can be tricky.

## Tree

### General
A tree is a collection of nodes which can be defined recursively as a specific
**root node** connected by **edges** to zero or multiple subtrees. The root node
of each subtree is a **child** of the original root node (which is the unique
**parent** of them).  
Nodes with no children are **leaves**. Nodes with the same parent are
**siblings**.  
A **path** from n_1 to n_k is the sequence of nodes between them. Its **length**
is `k - 1`. The **depth** is the length of the unique path between the root and
n_i. The **height** of n_i is the length of the longest path from n_i to a leaf.

The most popular application of trees is the directory structure in UNIX and DOS
operating systems.
In a **preorder traversal**, work at a node is performed before (pre) its
children are processed, in opposition with the **postorder traversal**.

Because the number of children is variable, implementation of a node cannot keep
a direct link to each. Instead it keeps a direct link to one of them and a link
to one of its sibling.

### Binary tree
It is a tree in which each node cannot have more than two children.
The average depth of a binary tree is `O(square_root(N))`.  
The average depth of a binary search tree is `O(log(N))`.  

Since a binary tree has at most two children, it keeps a direct link to them:
**left** and **right** nodes.  
A new traversal strategy is the **inorder traversal** which goes through the
combination: left subtree - node - right subtree.

### Binary search tree (ADT)
The property that makes a binary tree into a binary search tree is that for
every node, X, in the tree:

    - the values of all the items in its left subtree are smaller than the item
        in X,
    - the values of all the items in its right subtree are larger than the item
        in X.

In order to design a binary search tree, the relationship `<` must be defined
for the element type stored.

All the operations on a binary search tree (find, insert, remove) have a RT of
`O(log(N))` which represent the average depth of all nodes in the tree.

### AVL tree
An **Adelson-Velskii and Landis** tree is a binary search tree with a balance
condition. This condition ensures the depth of the tree is `O(log(N))`.  
The balance condition is: for every node in the tree, the height of the left and
right subtrees can differ by at most 1.  
It require `S(h) = S(h - 1) + S(h - 2) + 1` nodes to produce an AVS tree of
height `h`. We notice the function is closely related to the Fibonacci numbers.  
All operations RT is `O(log(N))` except deletion and insertion which can be
processed through a **rotation**. This rotation/rebalancing operation can be
simple or double according to the item to be inserted/removed.

### Splay tree
It guarantee that M consecutive tree operations starting from an empty tree take
at most `O(M*log(N))` time.
The basic idea of the splay tree is that after a node is accessed, it is pushed
to the root by a series of AVL tree rotations.
More than upgrading the accessed node to the root of the tree, it roughly halves
the depth of most nodes on the access path (some shallow nodes are pushed down
at most two levels).

### B-tree
An M-ary search tree allows M-way branching. As branching increases, the depth
decreases. Whereas a complete binary tree has height that is roughly `log_2(N)`,
a complete M-ary tree has height that is roughly `log_M(N)`.
In a binary search tree, we need one key to decide which of two branches to
take. In an M-ary search tree, we need M − 1 keys to decide which branch to
take.

A **B-tree of order M** is an M-ary tree with the following properties:

    1. The data items are stored at leaves.
    2. The nonleaf nodes store up to M − 1 keys to guide the searching; key i
        represents the smallest key in subtree i + 1.
    3. The root is either a leaf or has between two and M children.
    4. All nonleaf nodes (except the root) have between ceil(M/2) and M children.
    5. All leaves are at the same depth and have between ceil(L/2) and L data items,
        for some L (the determination of L is described shortly).

### Set and map
The STL provide these two structures for a logarithmic cost in insertion,
deletion and search operations.

#### Set
The set is an ordered container that does not allow duplicates. It has in common
with list and vector: (const) iterator, begin, end, size and empty.  
The `insert` method returns a `pair<iterator, bool>`:
the iterator is for the position of where the object was inserted or the
location of the existing same item. In this later case, the insertion failure is
indicated in the second field of the pair.
It is useful in case we need to remove it later, there is no need to search for
the item later. A second version of the insertion method exist with a constant
RT by providing the iterator where the item should be inserted:
`pair<iterator,bool> insert( iterator hint, const Object & x );`

In the same way as insert, erase and find also take as arguments and/or return
iterator to be more efficient.

#### Map
A map is used to store a collection of ordered entries that consists of keys and
their values. Keys must be unique, but several keys can map to the same values.
The keys in the map are maintained in logically sorted order.

The map behaves like a set instantiated with a pair, whose comparison function
refers only to the key. This time the iterator represents a
`pair<KeyType, ValueType`>.

## Hashing
Hashing is a technique used for performing insertions, deletions, and finds in
constant average time.  
Each key is mapped into some number in the range 0 to TableSize − 1 and placed
in the appropriate cell. The mapping is called a hash function, it should:

    - be simple to compute.
    - ensure that any two distinct keys get different cells: **collision**
    - map as many item of the table as possible.

If collision cannot be ensured, two strategy exists: separate chaining and open
addressing.

### Separate chaining
Keep a list of all elements that hash to the same value. We can use the Standard
Library list implementation.  
To perform a search, we use the hash function to determine which list to
traverse. We then search the appropriate list.  
To perform an insert, we check the appropriate list to see whether the element
is already in place (if duplicates are expected, an extra data member is usually
kept, and this data member would be incremented in the event of a match). If the
element turns out to be new, it can be inserted at the front of the list.

The hash tables work only for objects that provide a hash function and equality
operators ( operator== or operator!= , or possibly both).

Using linked list might slow the algorithm because of the time required to
allocate new cells.

### Open addressing (version 1)
An alternative to separate chaining is to try alternative cells until an empty
cell is found. More formally, cells h_0(x), h_1(x), h_2(x), . . . are tried
in succession, where `h_i(x) = (hash(x) + f(i)) mod TableSize`, with f(0) = 0.
The function, f, is the collision resolution strategy.

In **linear probing**, f is a linear function of i.
But finding an empty cell can be long, when blocks of occupied cells get formed
as an effect of **primary clustering**.

**Quadratic probing** eliminates the primary clustering issue but the table size
must be prime in order to make sure an empty cell can be found when the table is
half empty.

### Open addressing (version 2)
For double hashing, one popular choice is `f(i) = i * hash_2(x)`. This formula
says that we apply a second hash function to x and probe at a distance hash_2(x),
2 * hash_2(x),... , and so on.

### Rehashing
If the table gets too full, the running time for the operations will start
taking too long, and insertions might fail for open addressing hashing with
quadratic resolution. This can happen if there are too many removals intermixed
with insertions. A solution, then, is to build another table that is about twice
as big (with an associated new hash function) and scan down the entire original
hash table, computing the new hash value for each (nondeleted) element and
inserting it in the new table.

## Priority queue (heap)
A priority queue is a data structure that allows at least the following two
operations:

    - insert, which does the obvious thing, equivalent to enqueue.
    - deleteMin, which finds, returns, and removes the minimum element in the
        priority queue, equivalent to dequeue.

Priority queue can be implemented using a linked list. Insert is constant and
deleteMin is `O(N)` RT.
Priority queue can be implemented using a binary search tree which gives an
`O(log(N))` average RT for both operations. But it is overkill since many
operations of this data structure would not be used.
We will use a **binary heap**.

### Binary heap
A heap is a binary tree that is completely filled, with the possible exception
of the bottom level, which is filled from left to right.  
Such a tree is known as a **complete binary tree**. The regularity of this
structure makes it represented in an array: no links are necessary.  
For any element in array position i, the left child is in position 2*i, the
right child is in the cell after the left child (2*i + 1), and the parent is in
position i/2.

The heap data structure will, then, consist of an array (of Comparable objects)
and an integer representing the current heap size.
**Heap-order priority**: in a heap, for every node X, the key in the parent of X
is smaller than (or equal to) the key in X.

The root nood is the lowest priority element of the heap which makes the
operation findMin constant.

Insertion is managed by creating a new node in the last available place. If this
position violate the heap-order priority, the **percolate up** happens and
exchange the new key with its parent.

When deleteMin is performed, the last node is removed, its key is alone and the
root node becomes empty. **Percolate up** consist in replacing the root key with
its smallest child, test if the alone key can take its place, if not, operate
recursively in this subtree.

Both operation is `O(log(N))` RT.

## Sorting
Besides the assignment operator, the `<` and `>` are the only operations allowed
on the input data. Sorting under these conditions is known as **comparison-based
sorting**.  
In the STL, sorting is accomplished by use of the function template sort.
The parameters to sort represent the start and endmarker of a (range in a) 
container and an optional comparator:

    `void sort( Iterator begin, Iterator end );`
    `void sort( Iterator begin, Iterator end, Comparator cmp );`

The sorting algorithm used is generally quicksort.

![alt text](img/array_sorting_complexity.png "Sorting complexity")

### Insertion sort
It is one of the simplest sorting algorithm.  
Insertion sort ensures that the elements in positions 0 through p are in sorted
order. The element in position p is moved to tmp, and all larger elements (prior
to position p) are moved one spot to the right. Then tmp is moved to the correct
spot.
The average RT is `theta(N^2)`.

### Shellsort
The shellsort works by comparing elements that are distant; the distance between
comparisons decreases as the algorithm runs until the last phase, in which
adjacent elements are compared. It is why it is sometimes referred to as
**diminishing increment sort**.
Shellsort uses a sequence, h_1, h_2, ..., h_t , called the **increment
sequence**. After a phase, using some increment h_k, for every i, we have:
    `a[i] ≤ a[i + h k ]`

Shell's increments is:
    `h_t = floor(N/2)`
    `h_k = floor(h_(k+1)/2)`

The worst-case running time of Shellsort using Shell’s increments is
`theta(N^2)`.  
The worst-case running time of Shellsort using Hibbard’s increments is
`theta(N^3/2)`.

### Heapsort
Priority queues can be used to sort in `O(N*log(N))` time. The algorithm based
on this idea is known as heapsort and gives the best Big-Oh running time we have
seen so far.

The basic strategy is:

    1. build a binary heap of N elements: takes O(N) time.
    2. perform N deleteMin operations. The elements leave the heap smallest
        first, in sorted order.
    3. record these elements in a second array and then copying the array back.

Since each deleteMin takes `O(log(N))` time, the total running time is
`O(N*log(N))`.

### Mergesort
The fundamental operation in this algorithm is merging two sorted lists. Because
the lists are sorted, this can be done in one pass through the input, if the
output is put in a third list. RT is `O(N*log(N))` in worst case.

### Quicksort
Combined with heapsort, it provides a worst case RT of `O(N*log(N))`.

### TODO: some chapters need to be explored here

## Graph algorithms

### Topological sort
A topological sort is an ordering of vertices in a directed acyclic graph, such
that if there is a path from v_i to v_j , then v_j appears after v_i in the
ordering.
A simple algorithm to find a topological ordering is first to find any vertex
with no incoming edges. We can then print this vertex, and remove it, along with
its edges, from the graph. Then we apply this same strategy to the rest of the
graph.

### Shortest path algorithm
A strategy for searching an unweighted shortest path is **breadth-first search**.
It operates by processing vertices in layers: The vertices closest to the start
are evaluated first, and the most distant vertices are evaluated last. This is
much the same as a level-order traversal for trees.

A first answer to weighted graph shortest path problem is the greedy algorithm
of Dijkstra. From the source vertex, it explores the adjacent vertices, mark
their distance to the source as d_v = c_(s,v), mark their previous node as the
source and mark the source as known. It operates recursively with the smallest
distance of the unknown vertex.

### TODO: some chapters need to be explored here

## Algorithm design techniques

### Greedy algorithm
Greedy algorithms work in phases. In each phase, a local optimum is chosen.
When the algorithm terminates we hope that the local optimum is equal to the
global optimum. If the absolute best answer is not required, then simple greedy
algorithms are sometimes used to generate approximate answers.

Virtually all scheduling problems are either NP-complete (or of similar
difficult complexity) or are solvable by a greedy algorithm.

### Divide and conquer
Divide-and-conquer algorithms consist of two parts:

    - Divide: Smaller problems are solved recursively (except, of course, base
        cases).
    - Conquer: The solution to the original problem is then formed from the
        solutions to the subproblems.

As an example, we have seen that mergesort operates on two problems, each of
which is half the size of the original, and then uses O(N) additional work.  
The RT equation is `T(N) = 2T(N/2) + O(N)`. The solution to this equation is
`O(N*log(N))`.

### Dynamic programming
Any recursive mathematical formula could be directly translated to a recursive
algorithm, but the underlying reality is that often the compiler will not do
justice to the recursive algorithm, and an inefficient program results. In this
situation, the recursivity must be rewrite to systematically record the answers
of the subprogram in a table.

### Randomized algorithms
At least once during the algorithm, a random number is used to make a decision.
The running time of the algorithm depends not only on the particular input, but
also on the random numbers that occur.  
The worst-case running time of a randomized algorithm is often the same as the
worst-case running time of the nonrandomized algorithm. The important difference
is that a good randomized algorithm has no bad inputs but only bad random
numbers (relative to the particular input).

### Backtracking algorithms
First step is **pruning**: eliminate a large group of possibilities.
Then, among the resting possibilities, on is tried by a subset of operations.
If it does not satisfy the problem then last operation is remove. Recursively
we find a starting satisfactory point and iterate over it.
