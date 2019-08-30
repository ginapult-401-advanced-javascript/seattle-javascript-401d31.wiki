[Trees](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html)
* two types: binary, search
* Terminology: 
  * Node - individual item
  * Root - first/top node
  * Left child - node to the left of root
  * Right child - node to the right of root
  * Edge - link between two nodes
  * Leaf - node without left or right child
  * Height - depends on # of edges from root to bottom node
![tree](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree1.PNG)

* traversals - two types: depth first, breadth-first
  * depth-first - traverses the height
    * preorder - root, left, right
    * inorder - left, root, right
    * postorder - left, right, root
  * most common way to traverse through tree is recursion - we rely on the stack to navigate back up the tree when we reach the end