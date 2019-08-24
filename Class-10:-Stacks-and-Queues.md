[stacks and queues](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/stacks_and_queues.html)

* stacks - data structures that consist of nodes. Each node references the next node in the stack but does not reference its previous.
  * common terminology for stacks:
    * push - nodes or items put into a stack
    * pop - nodes or items removed from the stack
    * top - the top of the stack
    * peek - when you peek, you view the top node or item in the stack - if it's empty and you don't peek, you receive a NullReferenceException when you attempt to pop an item from the stack
  * stacks follow FILO and LIFO comcepts - first in, last out and last in first out
![stack diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/stack1.PNG)

***

* Push O(1) - pushing a node onto a stack is an O(1) operation. This is because it takes the same amount of time no matter how many nodes you have in the stack.
  * when you add a node, you push it into the stack and then reassign the top to the newly added node
  * steps:
     1. have node you want to add
     2. assign the next property of the new node to reference the node on top
     3. reassign reference type "top" to the newly added node

* Pop O(1) - removes a node from the top - top node is reassigned to the node below and the top is returned to the user
  * steps:
     1. create a reference named temp that points to the same ndoe that top points to
     2. re-assign top to the value that the next property is referencing
     3. clear out the next property in the temp node and then remove the whole node
     4. return the temp node

* Peek O(1) - viewing the top node of the stack - always do this before conducting a pop


***

* queues - common terminology:
  * enqueue - nodes or items added
  * dequeue - nodes or items removed
  * front - first node (this is like the front of the line)
  * rear - last node (this is the last in line)
  * peek - view the top node

* follow FIFO and LILO - first in first out, and last in last out
![queues](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/Queue.PNG)

* enqueue O(1) - add a node to a queue, steps:
  1. change next property of the current rear to point to the node we are adding - you get access to it through rear - so rear.next is set to the newly added node
  2. reassign rear reference to point to the new node

* dequeue O(1) - remove an item from a queue, steps:
  1. create a temp reference and point it to the same node that front is pointing to
  2. re-assign front to the next value that the node front is referencing
  3. re-assign the next property on the temp node to null

* peek O(1) - viewing the front node of the stack

n.b. include a requirement for both stacks and queues classes to ensure you have at least one node starting out