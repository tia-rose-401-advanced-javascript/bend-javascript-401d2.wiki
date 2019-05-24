# Linked Lists
* Linear data structures
   * a sequence and an order of how they are constructed
   * Similar to arrays
        * Main Differences
           * The use of memory in our machines
               * Arrays: needs memory in one contiguous block (next to each other; all together)
                 * Static: needs all its resources allocated when created
                    * If it were to grow or to shrink, it needs a given size and amount of memory
                    * If it didn't have enough memory, it would beed to be copied and recreated with more memory
              * Linked List: bytes can be in various places/scattered throughout memory
                    *Dynamic: can shrink and grow in memory
  * Parts of a linked list
    * A series of nodes (elements of the list)
      * Starting Point = first node = head
      * End Point = is not a node itself but rather it is a node that points to a null or empty value  
      * One node has two parts:
         1. Data = info that the node contains
         2. Reference = reference to the next node
             * For this reason it is why a linked list does not need contiguous block
* Structure
  * Singly linked list = simplest type
     * Go in one direction
  * Doubly linked list
     * A node that is referenced to its previous node      
     * A node that is referenced to its next node   
     * Handy to go back to the previous node without having to go all the way back to the beginning.
 * Circular linked list
     * Does not end with a node pointing to a null value
       * Has a tail node and the node after the tail is the head
          * Easy to add something to the end
     * The first element and the last element point to one another     