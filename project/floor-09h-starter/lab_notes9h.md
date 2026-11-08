1)
> selftest balance
  balanceFactor: empty==0, bushy==0, left-leaning==1: OK
  isBalanced: bushy {5,3,8,2,4,7,9} balanced (true): OK
  degenerate: sorted stick {1..6} is NOT balanced (height 5): OK
  rotate: rotateRootLeft on {1,2,3} -> root 2, height 1, order kept: OK
  balanceRoot: right- and left-heavy sticks both rebalance (order kept): OK
  all phases OK
> balance
  McCown's catalogue: 15 names, height 6, root balance factor -3 ΓÇö NOT balanced (lopsided).
> benchmark balance

-- Same sorted input: your plain BST vs std::set (1000 iterations per cell) --
  N=     10  plain BST: height=     9  find=    1.121 us    std::set: find=   1.110 us
  N=    100  plain BST: height=    99  find=    4.156 us    std::set: find=   0.588 us
  N=   1000  plain BST: height=   999  find=   41.108 us    std::set: find=   0.698 us

Same data, same order. Inserted in sorted order, your plain BST
degenerated into a stick of height N-1 ΓÇö lookup is back to O(n).
std::set saw the identical input and stayed shallow: it is a
balanced tree (a red-black tree) that rotates on every insert to
hold its height near log2 N. You do not hand-write that balancing ΓÇö
you reach for std::set / std::map. That is the next floor, the
Hall of Names.

> quit
McCown notes your departure. "You leave in order."

2) Root 1: -6
   Middle 4: -3

   Both trees have the same rules and things but find has to look through less because
   root 4 is balanced while root 1 is a stick

3)3                       5
   \                     / \
    5                   3   8
     \
      8

  The in-order traversal stays unchanged because the values remain in the same sorted order, so the tree still follows the BST rule that smaller values go left and larger values go right.

4)
Left: The left subtree is too tall, so a right rotation moves the left child up and brings the root down
Right: The right subtree is too tall, so a left rotation moves the right child up and brings the root down

More than one move: A real AVL tree would perform a double rotation (right rotation at 3, followed by a left rotation at 1) to produce a balanced tree

5)
> benchmark balance

-- Same sorted input: your plain BST vs std::set (1000 iterations per cell) --
  N=     10  plain BST: height=     9  find=    0.877 us    std::set: find=   0.699 us
  N=    100  plain BST: height=    99  find=    3.703 us    std::set: find=   0.481 us
  N=   1000  plain BST: height=   999  find=   38.655 us    std::set: find=   0.876 us

Same data, same order. Inserted in sorted order, your plain BST
degenerated into a stick of height N-1 ΓÇö lookup is back to O(n).
std::set saw the identical input and stayed shallow: it is a
balanced tree (a red-black tree) that rotates on every insert to
hold its height near log2 N. You do not hand-write that balancing ΓÇö
you reach for std::set / std::map. That is the next floor, the
Hall of Names.

The BST became a stick because the values were inserted in sorted order causing each new value to become the right child of the previous value while set stayed balanced and much shorter.

6) I think stopping one step short of a self-balancing tree was the right call because it helped me understand how a BST works before adding more complicated features. 
I would consider writing my own balancing system if I needed to understand how AVL trees work, wanted to customize how balancing happens, or was working on a project 
where implementing the structure myself was part of the goal. However, for most real projects, I would rather use std::set or std::map because they already handle balancing 
efficiently. After building five pointer structures, using a structure that someone else has already built gives me access to more reliable and optimized functionality 
without having to manage every pointer and operation myself